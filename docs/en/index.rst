===============================
pPrime (pPreProc) documentation
===============================

**pPrime** is a Windows mass-spectrometry preprocessing application for
data-dependent acquisition (DDA) proteomics with an indexed PFB/PFC interface
for fast downstream spectrum access. For backward compatibility with existing
pFind and PFB/PFC integrations, the repository, Windows release
(``pPreProc 2.5.2``), and public reader packages retain the ``pPreProc`` name.
This site documents the application workflow, public SDKs, and file-format
contract.

The application is distributed as a closed-source Windows binary. The public
repository contains the PFB/PFC specification, open-source cross-platform
reference SDKs, examples, and documentation; it does not contain the application
or vendor SDK source.

.. toctree::
   :caption: Getting started
   :maxdepth: 2

   getting-started/installation
   getting-started/quickstart

.. toctree::
   :caption: User guides
   :maxdepth: 2

   user-guide/application
   user-guide/reading-pfb-pfc

.. toctree::
   :caption: Concepts
   :maxdepth: 2

   concepts/architecture
   concepts/data-fidelity

.. toctree::
   :caption: Reference
   :maxdepth: 2

   reference/cli
   reference/python-api
   reference/cpp-api
   reference/pfb-pfc-format
   reference/compatibility

.. toctree::
   :caption: Help
   :maxdepth: 2

   project/support

Links
=====

* `GitHub repository <https://github.com/crf-pfind/pPreProc>`_
* `Application releases <https://github.com/crf-pfind/pPreProc/releases>`_
* `Issue tracker <https://github.com/crf-pfind/pPreProc/issues>`_
* `Discussions <https://github.com/crf-pfind/pPreProc/discussions>`_
