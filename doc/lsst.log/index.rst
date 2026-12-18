.. py:currentmodule:: lsst.log

.. _lsst.log:

########
lsst.log
########

The ``lsst.log`` module provides logging for C++ and Python.
It's built on `log4cxx <https://logging.apache.org/log4cxx/>`_, and messages logged from Python can be forwarded to the Python `logging` module, and vice versa.

.. _lsst.log-using-toc:

Using lsst.log
==============

.. toctree::
   :maxdepth: 1

   using-lsst-log
   configuration
   mdc
   python-logging
   benchmarks

.. _lsst.log-contributing:

Contributing
============

``lsst.log`` is developed at https://github.com/lsst/log.
You can find Jira issues for this module under the `log <https://jira.lsstcorp.org/issues/?jql=project%20%3D%20DM%20AND%20component%20%3D%20log>`_ component.

.. _lsst.log-pyapi:

Python API reference
====================

.. automodapi:: lsst.log
   :no-main-docstr:
   :no-inheritance-diagram:

.. automodapi:: lsst.log.utils
   :no-main-docstr:
   :no-inheritance-diagram:
