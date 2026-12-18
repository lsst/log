.. _lsst.log-benchmarks:

##########
Benchmarks
##########

Measuring the performance of ``lsst.log`` when it actually writes log messages to output targets, such as a file or a socket, provides little to no information, due to buffering, and because these operations are limited by I/O in the absence of buffering.
Conversely, timing calls to log functions when the level threshold isn't met is quite valuable, since an ideal logging system adds no appreciable overhead when it's deactivated.
Basic measurements of the performance of ``lsst.log`` have been made with the level threshold set such that logging messages aren't written.
These measurements were made with a single-node instance of Qserv, running on lsst-dev03 without significant competition from other system activity.

The average time required to submit the following suppressed log message is 26 nanoseconds:

.. code-block:: cpp

   LOG_INFO("Hello default logger!");

The same holds for the ``iostream`` style interface (also 26 nanoseconds):

.. code-block:: cpp

   LOGS_INFO("Hello default logger!");

Importantly, the overhead is unaffected when formatting is introduced, since the CPU doesn't encounter these instructions when the logging threshold isn't met.
For example, the average time required to submit the following suppressed log message is also 26 nanoseconds:

.. code-block:: cpp

   const char* info_stuff = "important stuff";
   LOGS_INFO("Hello default logger with " << info_stuff);

These timings are indistinguishable from those using log4cxx directly, without the ``lsst.log`` layer.

Meanwhile, the situation is quite different when the logger is looked up by name.
For instance, the average time required to submit the following suppressed log message is 1.0 microseconds (about 40 times slower):

.. code-block:: cpp

   LOG("myLogger", LOG_LVL_INFO, "Hello my logger!");

The same holds when using the ``iostream`` style interface, or when formatting.
That is, the following example also takes 1.0 microseconds:

.. code-block:: cpp

   const char* info_stuff = "important stuff";
   LOGS("myLogger", LOG_LVL_INFO, "Hello my logger with " << info_stuff);

As an alternative to using the default logger, intermediate performance can be achieved for suppressed log messages by using logger objects.
Retrieve the logger object by name:

.. code-block:: cpp

   LOG_LOGGER myLogger = LOG_GET("myLogger");

Now, the following suppressed log message takes 190 nanoseconds:

.. code-block:: cpp

   LOG(myLogger, LOG_LVL_INFO, "Hello my logger!");

The 190 - 26 = 164 nanoseconds difference between this and the ``LOG_INFO`` example above is attributable to looking up the logging level ``LOG_LVL_INFO``.

These measurements were made with the OpenMP API, with code like the following:

.. code-block:: cpp

   int iterations = 1000;
   double start, stop;
   LOG_SET_LVL("", LOG_LVL_WARN);
   assert(!LOG_CHECK_LVL("", LOG_LVL_INFO));
   start = omp_get_wtime();
   for (int i=0; i < iterations; i++)
       // These log messages will not print.
       LOG_INFO("Hello default logger!");
   stop = omp_get_wtime();
   LOG_WARN("LOG_INFO(...): avg time = %f", (stop - start)/iterations);
