.. py:currentmodule:: lsst.log

.. _lsst.log-python-logging:

#############################
Redirecting to Python logging
#############################

For many Python applications, it's preferable to have everything forwarded to the Python `logging` system.
This package implements a special log4cxx appender class that supports this.
To forward all log4cxx events to Python, configure log4cxx with this special appender (which is naturally done from Python):

.. code-block:: python

   import lsst.log

   PROP = """
   log4j.rootLogger = INFO, PyLog
   log4j.appender.PyLog = PyLogAppender
   """
   lsst.log.configure_prop(PROP)

The configuration of the logging level needs special care in this case: for example, if ``DEBUG`` level output is needed, then the ``DEBUG`` level needs to be enabled in both log4cxx and `logging`.
An alternative is to always configure log4cxx with the ``TRACE`` level, and adjust the `logging` configuration to the selected level.
This option has performance implications, as all logging messages are generated and formatted in C++, which can slow things down significantly.

One complication with this scheme is the support for the :ref:`MDC <lsst.log-mdc>`.
``PyLogAppender`` converts the MDC to a Python dictionary-like object, and adds it as an ``MDC`` attribute to a `logging.LogRecord` instance, to make the MDC accessible on the Python side.
If the ``MDC`` attribute already exists in the `~logging.LogRecord` (for example, if it's added by a record factory), ``PyLogAppender`` assumes that it behaves like a dictionary, and updates it with the contents of the MDC.
Unfortunately, accessing the ``MDC`` attribute in a portable way isn't easy in Python.
You can render the MDC with a regular ``"%(MDC)s"`` expression in a `logging` format string, but that requires the ``MDC`` attribute to be present in every instance of `~logging.LogRecord`, which may not be true for records that originate from other sources.
There are two possible workarounds for this complication, described below.

.. _lsst.log-python-logging-mdc-log4cxx:

Rendering the MDC in log4cxx
============================

One option is to render the MDC into the log message before it's passed to Python.
This can be done by specifying the ``MessagePattern`` configuration option of the appender, for example:

.. code-block:: python

   PROP = """
   log4j.rootLogger = INFO, PyLog
   log4j.appender.PyLog = PyLogAppender
   log4j.appender.PyLog.MessagePattern = %m (%X{LABEL})
   """
   lsst.log.configure_prop(PROP)

The ``MessagePattern`` value has the same format as the ``ConversionPattern`` option of ``PatternLayout``, and can include other items.
If ``MessagePattern`` is missing, it has the same effect as specifying ``%m``.
In this example, if the MDC contains a "LABEL" key, its value is added to the message, enclosed in parentheses.
Note that the final formatting of the message still happens in Python: this configuration only changes the ``message`` part of the output, not the format of the whole record.

.. _lsst.log-python-logging-mdc-logging:

Rendering the MDC in logging
============================

It's also possible to specify the formatting of the MDC in a `logging` format string, but you have to make sure that the corresponding attribute exists in every generated record.
The easiest way to guarantee that is to implement a `logging` record factory that follows this pattern:

.. code-block:: python

   import lsst.log
   import logging

   old_factory = logging.getLogRecordFactory()

   def record_factory(*args, **kwargs):
       record = old_factory(*args, **kwargs)
       record.MDC = lsst.log.MDCDict()
       return record

   logging.setLogRecordFactory(record_factory)

   PROP = """
   log4j.rootLogger = INFO, PyLog
   log4j.appender.PyLog = PyLogAppender
   """

   lsst.log.configure_prop(PROP)
   logging.basicConfig(
       level=logging.INFO,
       format="%(levelname)s %(asctime)s %(name)s (%(MDC)s) %(filename)s:%(lineno)s - %(message)s")

The record factory adds an ``MDC`` attribute to every record, using an instance of the special `MDCDict` class, which is the same type that ``PyLogAppender`` uses when the ``MDC`` attribute doesn't exist in the `~logging.LogRecord`.
Potentially, any Python dictionary can be used in place of ``MDCDict()`` in the code above: `MDCDict` is just a subclass of `dict`, with a modified formatting that's more suitable for logging output.
It also acts like `~collections.defaultdict`, returning an empty string for any key that doesn't exist in the dictionary, which is useful when the format string accesses individual keys (as in the example below) but the key doesn't exist in the MDC.

The code above can be replaced by a call to a convenience function, `configure_pylog_MDC`:

.. code-block:: python

   import lsst.log
   import logging

   lsst.log.configure_pylog_MDC("INFO")
   logging.basicConfig(
       level=logging.INFO,
       format="%(levelname)s %(asctime)s %(name)s (%(MDC)s) %(filename)s:%(lineno)s - %(message)s")

Individual MDC items can be rendered in the formatted message with the format style of format strings, which supports indexing:

.. code-block:: python

   logging.basicConfig(
       level=logging.INFO,
       style="{",
       format="{levelname} {asctime} {name} ({MDC[LABEL]}) {filename}:{lineno} - {message}")

If the "LABEL" key is present in the MDC, its value appears in the output; if "LABEL" is missing, then an empty string is rendered, thanks to the defaultdict-like behavior of `MDCDict` objects.
As before, this depends on ``MDC`` being present in every `~logging.LogRecord`, so it has to be added by a record factory.
