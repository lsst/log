.. py:currentmodule:: lsst.log

.. _lsst.log-configuration:

####################
Configuring lsst.log
####################

.. _lsst.log-initialization:

Initialization
==============

The underlying log4cxx system can be initialized explicitly from either C++ or Python, or it is initialized with defaults.

In C++, the following macros can be used:

``LOG_CONFIG(filename)``
   Initialize log4cxx using the XML or Java properties configuration file ``filename`` (see :ref:`lsst.log-configuration-files`).
``LOG_CONFIG()``
   Initialize log4cxx with the default configuration file if it's found, and otherwise with the basic configuration (see :ref:`lsst.log-configuration-files`).
``LOG_CONFIG_PROP(string)``
   Initialize log4cxx using the Java properties syntax in a string.

In Python, the following functions are available in the ``lsst.log`` module:

``configure(filename)``
   Initialize log4cxx using the XML or Java properties configuration file ``filename`` (see :ref:`lsst.log-configuration-files`).
``configure()``
   Initialize log4cxx with the default configuration file if it's found, and otherwise with the basic configuration (see :ref:`lsst.log-configuration-files`).
``configure_prop(string)``
   Initialize log4cxx using the Java properties syntax in a string.

If none of these is called, logging is initialized with defaults, and configured according to the rules described below.

.. _lsst.log-configuration-files:

Configuration
=============

The logging system is configured with a standard log4cxx XML configuration file, a standard log4j Java properties file, or the default configuration.
While log4cxx allows for programmatic configuration, only the adjustment of the logging level threshold (see :ref:`lsst.log-threshold`) is exposed by the ``lsst.log`` API.
All other configuration (for example outputs and formatting) is controlled by a configuration file.

In the absence of an explicit call to one of the configuration macros (or Python functions), ``lsst.log`` first tries to configure itself from a default configuration file.
The name of this default configuration file is the value of the ``LSST_LOG_CONFIG`` environment variable.
If this variable is set and points to an existing readable file, then that file is used for the configuration, as if ``LOG_CONFIG(filename)`` were called.
If errors happen while the file is parsed, log4cxx prints error messages but continues to run in an unconfigured state.
If ``LSST_LOG_CONFIG`` isn't set, or its value doesn't refer to a readable file, then log4cxx is configured with a predefined configuration:

- A single ``ConsoleAppender`` is added to the root logger.
- The output of the appender is sent to standard output.
- The output is formatted using a ``PatternLayout`` set to the pattern ``"%c %p: %m%n"``.
- The logging level is set to ``INFO``, suppressing ``DEBUG`` and ``TRACE`` messages by default.

The same configuration algorithm applies to the C++ macro ``LOG_CONFIG()`` and the Python function `configure` when they're called without a file path argument (which makes calls to them optional).

``LOG_CONFIG(filename)`` takes the name of a file that contains the log4cxx configuration.
If the file name ends with ``.xml``, it's assumed to be a standard log4cxx XML configuration; otherwise it should contain standard log4j Java properties, as explained below.
If the file can't be parsed, log4cxx prints error messages to standard error but continues to run (likely in an unconfigured state).

``LOG_CONFIG_PROP(string)`` takes a string with log4j Java properties (including new lines).
This is a useful shortcut when the configuration has to be included in the application itself.

All configuration macros and their Python wrappers reset the existing logging configuration before applying the new one: there's no way to configure logging incrementally with them.

Below is an example of an XML file that configures three appenders and two loggers: the root logger and the named logger "debugs".
Each of the appenders contains a layout that defines which metadata to display and how to format log messages.

.. code-block:: xml

   <?xml version="1.0" encoding="UTF-8" ?>
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
     <!-- Output the log message to system console.
       -->
     <appender name="appxConsoleAppender" class="org.apache.log4j.ConsoleAppender">
       <param name="Target" value="System.out"/>
           <layout class="org.apache.log4j.PatternLayout">
               <param name="ConversionPattern" value="%d{yyyyMMdd HH:mm:ss,SSS} %t %-5p %m%n"/>
           </layout>
     </appender>

     <!-- Output the log message to log file
       -->
     <appender name="appxFileAppender" class="org.apache.log4j.FileAppender">
       <param name="file" value="/u1/bchick/sandbox2/modules/var/log/qserv-master.log" />
       <param name="append" value="true" />
       <layout class="org.apache.log4j.PatternLayout">
         <param name="ConversionPattern" value="%d %-5p %c{2} - %m%n" />
       </layout>
     </appender>

     <!-- My debugging file
       -->
     <appender name="debugsAppender" class="org.apache.log4j.FileAppender">
       <param name="file" value="/u1/bchick/sandbox2/modules/var/log/debugs.log" />
       <param name="append" value="true" />
       <layout class="org.apache.log4j.PatternLayout">
         <param name="ConversionPattern" value="%d [%t] %-5p %c{2} %M (%F:%L) - %m%n" />
       </layout>
     </appender>

     <root>
           <priority value="info" />
           <appender-ref ref="appxFileAppender"/>
           <appender-ref ref="appxConsoleAppender"/>
     </root>

     <!-- Specify the level and appender for my logger -->
     <category name="debugs" additivity="false" >
           <priority value ="debug" />
           <appender-ref ref="debugsAppender"/>
     </category>

    </log4j:configuration>

The root logger is set up to append to both the console and the file :file:`var/log/qserv-master.log`, with a threshold of ``INFO``.
The named logger "debugs", meanwhile, is set to exclusively append to the file :file:`var/log/debugs.log`, with a threshold of ``DEBUG``.
In this way, "debugs" may capture and isolate verbose debugging messages without polluting the main log.
This behavior is triggered by setting the ``additivity`` attribute of the ``category`` tag to ``"false"``.
If ``additivity`` were set to ``"true"`` (the default value), all messages sent to "debugs" that met its threshold of ``DEBUG`` would also be sent to the console and to :file:`var/log/qserv-master.log`, the targets of the appenders of the root logger.

As an alternative to XML, a configuration file with log4j Java properties may be used.
Here's a trivial example of a log4j properties file that corresponds to the default configuration described above:

.. code-block:: properties

   # Set root logger level to INFO and its only appender to A1.
   log4j.rootLogger=INFO, A1

   # A1 is set to be a ConsoleAppender.
   log4j.appender.A1=org.apache.log4j.ConsoleAppender

   # A1 uses PatternLayout.
   log4j.appender.A1.layout=org.apache.log4j.PatternLayout
   log4j.appender.A1.layout.ConversionPattern=%c %p: %m%n

Values in the configuration file can include Unix environment variables, using the ``${ENVVAR}`` notation.
In addition, ``${user.home}`` and ``${user.name}`` may be useful substitutions.
Note that ``~`` substitution does *not* work.

Useful appenders include:

- ``org.apache.log4j.ConsoleAppender``, taking a ``target`` property with values ``System.out`` and ``System.err``.
- ``org.apache.log4j.FileAppender``, taking ``file`` and ``append`` properties.
- ``org.apache.log4j.rolling.RollingFileAppender``, taking a ``rollingPolicy`` property (which can only be configured with an XML file, not a properties file).
- ``org.apache.log4j.SyslogAppender``, taking ``facility`` and ``syslogHost`` properties.

All the conversion specifiers of the log4j `PatternLayout <http://logging.apache.org/log4j/1.2/apidocs/org/apache/log4j/PatternLayout.html>`_ should work with ``PatternLayout``.

Read more about the `log4cxx configuration <http://logging.apache.org/log4cxx/usage.html>`_.
