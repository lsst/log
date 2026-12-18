.. py:currentmodule:: lsst.log

.. _lsst.log-mdc:

#########################
Mapped diagnostic context
#########################

User-specified metadata, in the form of key/value pairs, may be given to ``lsst.log`` with the ``LOG_MDC(key, value)`` macro in C++, or the ``MDC(key, value)`` function of ``lsst.log`` in Python.
These metadata can then be automatically included in any subsequent log messages by specifying the corresponding key in the formatting string of an appender, as in standard log4cxx.
These metadata are handled with the mapped diagnostic context (MDC) feature of log4cxx, which has thread-level scope.

For example, a session ID may be included with this formatting string:

.. code-block:: text

   %d [%t] %-5p %c{2} (%X{session}) %m%n

or, alternatively, with the ``%X`` format code without a key, to display the full MDC:

.. code-block:: text

   %d [%t] %-5p %c{2} %m%n MDC=%X

In C++, the following MDC macros are available:

``LOG_MDC(key, value)``
   Map the value ``value`` to the global key ``key``, such that it may be included in subsequent log messages by including the directive ``%X{key}`` in the formatting string of an associated appender.
``LOG_MDC_REMOVE(key)``
   Delete the existing value from the global map that is associated with ``key``.
``LOG_MDC_SCOPE(key, value)``
   Add a key/value pair to the MDC, and restore the previous value when execution leaves the scope.
   Typically used at the beginning of a function, to define an MDC key/value pair for the whole duration of the function.

In Python, the ``lsst.log`` module provides the following MDC functions:

``MDC(key, value)``
   Map the value ``value`` to the global key ``key``, such that it may be included in subsequent log messages by including the directive ``%X{key}`` in the formatting string of an associated appender.
   Note that ``value`` is converted to a string by Python before it's stored in the MDC.
``MDCRemove(key)``
   Delete the existing value from the global map that is associated with ``key``.

.. _lsst.log-mdc-pid:

Displaying the PID in the logs
==============================

The process ID (PID) can be displayed in the logs with this code.

In C++:

.. code-block:: cpp

   #include "lsst/log/Log.h"
   ...
   // Add a PID key in MDC
   LOG_MDC("PID", std::to_string(getpid()));
   // Then configure lsst/log
   ...

In Python:

.. code-block:: python

   import lsst.log as log
   ...
   # Add a PID key in MDC
   log.MDC("PID", os.getpid())
   # Then configure lsst/log
   ...

This has to be done after ``fork()``, and the corresponding formatting code needs to be added to the logger configuration:

.. code-block:: properties

   log4j.appender.FILE.layout.conversionPattern=%X{PID} - %m%n

.. _lsst.log-mdc-tid:

Displaying the thread ID
========================

The conversion pattern of log4cxx has a special conversion code (``%t``) to render the "thread ID".
The rendered value is a pointer to the ``thread_t`` object (on POSIX systems), rendered as a long string of hexadecimal digits that is difficult to read.
``lsst.log`` provides a more human-friendly way to print thread-identifying information.
The special function :cpp:func:`lsst::log::lwpID` returns the light-weight process ID (LWP) on the platforms that support this feature, and a small incremental integer on other platforms.
With this function, you can add the LWP to the MDC and configure the output format to include this special MDC key.

In C++:

.. code-block:: cpp

   #include "lsst/log/Log.h"
   ...
     // Add LWP key to MDC
     LOG_MDC("LWP", std::to_string(lsst::log::lwpID()));

In Python:

.. code-block:: python

   import lsst.log as log
   ...
   # Add LWP key to MDC
   log.MDC("LWP", log.lwpID())

.. _lsst.log-mdc-threads:

MDC and multi-threading
=======================

The MDC is a great tool to associate context information with the messages, but its use in multi-threaded applications can be complicated.
The MDC is a per-thread instance, and it's initialized as empty in every new thread.
If an application adds something to the MDC in the main thread, this information won't exist in other threads unless it's explicitly set in those other threads.
This may be an issue for applications that don't have complete control over the lifetime of threads.

This package provides a mechanism to initialize the MDC in all threads started by a process.
The special macro ``LOG_MDC_INIT(function)`` can be used to register a function to be called in every new thread (and in the current thread) before any logging message is sent to the logging system.
This function can do anything, but its main purpose is to initialize the MDC with useful values.

Here is an example:

.. code-block:: cpp

   #include "lsst/log/Log.h"
   ...
   void init_mdc() { LOG_MDC("PID", std::to_string(getpid())); }
   ...
   int main(int, char**) {
       LOG_MDC_INIT(init_mdc);
       ....
   }

or in Python:

.. code-block:: python

   import lsst.log as log
   ...
   def init_mdc():
       log.MDC("PID", os.getpid())
   ...
   log.MDCRegisterInit(init_mdc)

``LOG_MDC_INIT(function)`` returns an unspecified integer value, which can be used to do one-time initialization (for example, in a shared library):

.. code-block:: cpp

   #include "lsst/log/Log.h"
   ...
   void init_mdc() { LOG_MDC("MY_CONTEXT", "data"); }
   ...
   void foo() {
       static int dummyMdcInit = LOG_MDC_INIT(init_mdc);
       ....
   }

This initialization function is only called in the current thread (from which ``LOG_MDC_INIT()`` was called) and in new threads.
If other threads are running when ``LOG_MDC_INIT()`` is called, the function isn't called for them.
Normally, the function registered with ``LOG_MDC_INIT()`` is called only once per thread, but under some circumstances it may be called more than once.
Registering the same function multiple times results in multiple calls to the same function.
