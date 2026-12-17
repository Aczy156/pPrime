========================
pPrime (pPreProc) 文档
========================

**pPrime** 是面向数据依赖采集（DDA）蛋白质组学质谱数据预处理的 Windows 应用
程序，集成了谱图重构、互补母离子检测以及带索引的 PFB/PFC 谱图访问接口。为保持
与现有 pFind 套件及 PFB/PFC 接口包的向后兼容，GitHub 仓库、Windows 发行版
（``pPreProc 2.5.2``）及公开阅读器包沿用 ``pPreProc`` 名称。本文档介绍应用
程序工作流程、公开 SDK 和文件格式规范。

应用程序以闭源 Windows 二进制软件包发布。公开仓库提供 PFB/PFC 格式规范、跨平
台开源参考 SDK、示例和文档，不包含应用程序核心源码及仪器厂商 SDK 源码。

.. toctree::
   :caption: 快速开始
   :maxdepth: 2

   getting-started/installation
   getting-started/quickstart

.. toctree::
   :caption: 操作指南
   :maxdepth: 2

   user-guide/application
   user-guide/reading-pfb-pfc

.. toctree::
   :caption: 原理与边界
   :maxdepth: 2

   concepts/architecture
   concepts/data-fidelity

.. toctree::
   :caption: 参考
   :maxdepth: 2

   reference/cli
   reference/python-api
   reference/cpp-api
   reference/pfb-pfc-format
   reference/compatibility

.. toctree::
   :caption: 帮助
   :maxdepth: 2

   project/support

相关链接
========

* `GitHub 仓库 <https://github.com/crf-pfind/pPreProc>`_
* `应用程序发布页 <https://github.com/crf-pfind/pPreProc/releases>`_
* `问题跟踪 <https://github.com/crf-pfind/pPreProc/issues>`_
* `讨论区 <https://github.com/crf-pfind/pPreProc/discussions>`_
