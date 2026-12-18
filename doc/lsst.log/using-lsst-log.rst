.. py:currentmodule:: lsst.log

.. _lsst.log-using:

###########################
Logging from C++ and Python
###########################

.. note::

   See also the `Developer Guide <https://developer.lsst.io/coding/logging.html#logging>`_ for guidance on how to use the logging framework in practice.

.. _lsst.log-features:

Features
========

- Simple, consistent interface across both C++ and Python (via pybind11).
- Multiple logging levels (trace, debug, info, warn, error, fatal).
- Multiple output channels (for example console, files, remote server).
- Format logging in C++ using either varargs/printf or ``iostream`` style interfaces.
- Optionally retrieve a logging object in C++ for high-performance applications.
- Optionally include and format metadata including date, time, level, logger name, thread, function, source file, and line number.
- Optionally add arbitrary thread-scoped metadata (for example key/value pairs) to the logging context programmatically.
- Hierarchical, named loggers with independent configurations (for example levels, output channels, metadata, formatting).
- Offers an alternative interface that is compatible with the standard Python `logging` module.
- Configure loggers with a single standard log4cxx XML or standard log4j Java properties file.
- Designate the configuration file programmatically, with an environment variable, or by using the default name and location.
- Automatically works without a configuration file, using default settings (for example logging to the console).
- Programmatically adjust and query level thresholds.
- Use of macros in C++ allows logging and debugging statements to be converted into "no ops" in production versions of software.

.. _lsst.log-cpp-examples:

Basic C++ examples
==================

The varargs/printf style interface:

.. code-block:: cpp

   subject = "important stuff";
   LOG("myLogger", LOG_LVL_INFO, "Here is some information about %s.", subject);

The ``iostream`` style interface:

.. code-block:: cpp

   subject = "important stuff";
   LOGS("myLogger", LOG_LVL_INFO, "Here is some information about " << subject << ".");

Using the default logger:

.. code-block:: cpp

   LOG_DEBUG("My debugging statement.");

A logger object may be retrieved and used to avoid the cost of excessive lookups:

.. code-block:: cpp

   static LOG_LOGGER logger = LOG_GET("myLogger");
   LOG(logger, LOG_LVL_WARN, "Here is a warning sent using a logging object.");

.. _lsst.log-python-examples:

Basic Python examples
=====================

.. code-block:: python

   subject = "important stuff"
   lsst.log.log("myLogger", lsst.log.INFO, "Here is some information about %s.", subject)

   lsst.log.debug("My debugging statement.")

The standard Python `logging` module may also be used (and it is recommended for applications that mix Python logging and C++ logging):

.. code-block:: python

   lgr = logging.getLogger()
   lgr.setLevel(logging.DEBUG)
   lgr.addHandler(lsst.log.LogHandler())
   lgr.info("This is an info statement via the logging module.")

In this case, messages from Python logging are forwarded to log4cxx, and they are filtered by both Python logging and log4cxx.
It's easiest to avoid filtering on the Python side by setting the logging level to ``DEBUG`` for the root logger, and instead configure log4cxx with the proper logging level.

Alternatively, get a logger through ``lsst.log``:

.. code-block:: python

   lgr = lsst.log.getLogger("myLogger")
   lgr.setLevel(lgr.DEBUG)
   lgr.info("This is an info statement via %s", "lsst.log interface.")

.. _lsst.log-example-output:

Example output
==============

.. code-block:: text

   20140313 00:30:06,226 0x7f1f06bf6700 INFO  Here is some information about important stuff.
   20140313 00:30:06,226 0x7f1f06bf6700 DEBUG My debugging statement.

.. code-block:: text

   2014-03-05 17:04:32,380 [0x7feca357e700] INFO  myLogger qserv::master::AsyncQueryManager::add (bld/control/AsyncQueryManager.cc:149) - Here is some information about important stuff.

The first two examples above use the following formatting string to display the date, time, thread ID, log level, and log message:

.. code-block:: text

   %d{yyyyMMdd HH:mm:ss,SSS} %t %-5p %m%n

The last example above uses the following formatting string to display the date, time, thread ID, log level, logger name, function, source file, source line number, and log message:

.. code-block:: text

   %d [%t] %-5p %c{2} %M (%F:%L) - %m%n

.. _lsst.log-functions:

Logging functions
=================

In C++, the following varargs/printf style logging macros are available:

``LOG(loggername, level, fmt...)``
   Log a message of level ``level`` with format string ``fmt`` and corresponding comma-separated arguments to the logger named ``loggername``.
``LOG_TRACE(fmt...)``, ``LOG_DEBUG(fmt...)``, ``LOG_INFO(fmt...)``, ``LOG_WARN(fmt...)``, ``LOG_ERROR(fmt...)``, ``LOG_FATAL(fmt...)``
   Log a message of level ``LOG_LVL_TRACE``, ``LOG_LVL_DEBUG``, and so on, with format string ``fmt`` and corresponding comma-separated arguments to the default logger.
``LOGL_TRACE(logger, fmt...)``, ``LOGL_DEBUG(logger, fmt...)``, ``LOGL_INFO(logger, fmt...)``, ``LOGL_WARN(logger, fmt...)``, ``LOGL_ERROR(logger, fmt...)``, ``LOGL_FATAL(logger, fmt...)``
   Log a message of level ``LOG_LVL_TRACE``, ``LOG_LVL_DEBUG``, and so on, with format string ``fmt`` and corresponding comma-separated arguments to the logger ``logger``.

An alternative set of macros uses iostream-based formatting.
In the macros below, ``expression`` is any C++ expression that can appear on the right side of the stream insertion operator, for example ``LOGS_DEBUG("coordinates: x=" << x << " y=" << y);``.
The usual caveat regarding commas inside macro arguments applies to the ``expression`` argument.

``LOGS(loggername, level, expression)``
   Log a message of level ``level`` to the logger named ``loggername``.
``LOGS_TRACE(expression)``, ``LOGS_DEBUG(expression)``, ``LOGS_INFO(expression)``, ``LOGS_WARN(expression)``, ``LOGS_ERROR(expression)``, ``LOGS_FATAL(expression)``
   Log a message of level ``LOG_LVL_TRACE``, ``LOG_LVL_DEBUG``, and so on, to the default logger.
``LOGLS_TRACE(logger, expression)``, ``LOGLS_DEBUG(logger, expression)``, ``LOGLS_INFO(logger, expression)``, ``LOGLS_WARN(logger, expression)``, ``LOGLS_ERROR(logger, expression)``, ``LOGLS_FATAL(logger, expression)``
   Log a message of level ``LOG_LVL_TRACE``, ``LOG_LVL_DEBUG``, and so on, to the logger ``logger``.

In Python, the following logging functions are available in the ``lsst.log`` module.
These functions take a variable number of arguments following a format string in the style of ``printf()``.
Passing the arguments to the function is recommended over formatting the message with the ``%`` operator, to avoid formatting log messages that don't meet the level threshold.

``log(loggername, level, fmt, *args)``
   Log a message of level ``level`` with format string ``fmt`` and variable arguments ``*args`` to the logger named ``loggername``.
``trace(fmt, *args)``, ``debug(fmt, *args)``, ``info(fmt, *args)``, ``warn(fmt, *args)``, ``error(fmt, *args)``, ``fatal(fmt, *args)``
   Log a message of level ``TRACE``, ``DEBUG``, and so on, with format string ``fmt`` and corresponding arguments ``*args`` to the default logger.

.. _lsst.log-threshold:

Programmatic control of the threshold
=====================================

The threshold level of any logger can be set or queried programmatically in both C++ and Python.

In C++, the following macros are available:

``LOG_SET_LVL(loggername, level)``
   Assign ``level`` as the threshold of the logger named ``loggername``.
``LOG_GET_LVL(loggername)``
   Return the threshold level of the logger named ``loggername``.
``LOG_CHECK_LVL(loggername, level)``
   Return ``true`` or ``false``, indicating whether a logging message of level ``level`` meets the threshold of the logger named ``loggername``.
``LOG_CHECK_TRACE()``, ``LOG_CHECK_DEBUG()``, ``LOG_CHECK_INFO()``, ``LOG_CHECK_WARN()``, ``LOG_CHECK_ERROR()``, ``LOG_CHECK_FATAL()``
   Return ``true`` or ``false``, indicating whether a logging message of level ``trace``, ``debug``, and so on, meets the threshold of the default logger.

The logging levels are:

- ``LOG_LVL_TRACE``: trace logging level (5000).
- ``LOG_LVL_DEBUG``: debug logging level (10000).
- ``LOG_LVL_INFO``: info logging level (20000).
- ``LOG_LVL_WARN``: warn logging level (30000).
- ``LOG_LVL_ERROR``: error logging level (40000).
- ``LOG_LVL_FATAL``: fatal logging level (50000).

In Python, the ``lsst.log`` module includes the following functions:

``setLevel(loggername, level)``
   Assign ``level`` as the threshold of the logger named ``loggername``.
``getLevel(loggername)``
   Return the threshold level of the logger named ``loggername``.
``isEnabledFor(loggername, level)``
   Return `True` or `False`, indicating whether a logging message of level ``level`` meets the threshold of the logger named ``loggername``.

The logging levels are ``TRACE`` (5000), ``DEBUG`` (10000), ``INFO`` (20000), ``WARN`` (30000), ``ERROR`` (40000), and ``FATAL`` (50000).

.. _lsst.log-fine-debugging:

Fine-level debugging example
============================

The following is a simple recipe for emulating additional debugging levels using the above API within Python.
Analogous code can be readily written in C++ using the corresponding macros.

.. code-block:: python

   def debugLoggerName(num):
       """Return the logger name that corresponds to fine-level debugging
       number ``num``.
       """
       return "MyLogger.debug{}".format(num)


   def debugAt(num, fmt, *args):
       """Send the log message created from ``fmt`` and ``*args`` to the
       logger corresponding to fine-level debugging number ``num``.
       """
       lsst.log.log(debugLoggerName(num), lsst.log.DEBUG, fmt, *args)


   def debugSetAt(num):
       """Adjust logging level thresholds to emulate debugging with
       fine-level ``num``.
       """
       for i in range(5):
           lsst.log.setLevel(debugLoggerName(i), lsst.log.INFO if i < num else lsst.log.DEBUG)


   debugSetAt(1)
   debugAt(1, "Debug 1 statement that will display")
   debugAt(2, "Debug 2 statement that will display")
   debugAt(3, "Debug 3 statement that will display")
   debugAt(4, "Debug 4 statement that will display")
   debugAt(5, "Debug 5 statement that will display")
   debugSetAt(2)
   debugAt(1, "Debug 1 statement that will NOT display")
   debugAt(2, "Debug 2 statement that will display")
   debugAt(3, "Debug 3 statement that will display")
   debugAt(4, "Debug 4 statement that will display")
   debugAt(5, "Debug 5 statement that will display")
   debugSetAt(3)
   debugAt(1, "Debug 1 statement that will NOT display")
   debugAt(2, "Debug 2 statement that will NOT display")
   debugAt(3, "Debug 3 statement that will display")
   debugAt(4, "Debug 4 statement that will display")
   debugAt(5, "Debug 5 statement that will display")
   debugSetAt(4)
   debugAt(1, "Debug 1 statement that will NOT display")
   debugAt(2, "Debug 2 statement that will NOT display")
   debugAt(3, "Debug 3 statement that will NOT display")
   debugAt(4, "Debug 4 statement that will display")
   debugAt(5, "Debug 5 statement that will display")
   debugSetAt(5)
   debugAt(1, "Debug 1 statement that will NOT display")
   debugAt(2, "Debug 2 statement that will NOT display")
   debugAt(3, "Debug 3 statement that will NOT display")
   debugAt(4, "Debug 4 statement that will NOT display")
   debugAt(5, "Debug 5 statement that will display")
