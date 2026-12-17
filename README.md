# pPrime (pPreProc)

[![CI](https://github.com/crf-pfind/pPreProc/actions/workflows/ci.yml/badge.svg)](https://github.com/crf-pfind/pPreProc/actions/workflows/ci.yml)
[![Documentation](https://readthedocs.org/projects/ppreproc/badge/?version=latest)](https://ppreproc.readthedocs.io/en/latest/)

**pPrime** is a Windows application for data-dependent acquisition (DDA)
mass-spectrometry preprocessing, integrating instrument-aware spectrum
restructuring, complementary precursor detection, and indexed PFB/PFC spectrum
access.

> **Naming note:** For backward compatibility with existing pFind and PFB/PFC
> integrations, the standalone Windows release (`pPreProc 2.5.2`), GitHub
> repository, documentation URLs, and public reader packages (`ppreproc_pfb`,
> `ppreproc`, `ppreproc-pfb`) retain the `pPreProc` name.

[Download](https://github.com/crf-pfind/pPreProc/releases) ·
[Documentation](https://ppreproc.readthedocs.io/en/latest/) ·
[中文文档](https://ppreproc.readthedocs.io/zh-cn/latest/) ·
[Issues](https://github.com/crf-pfind/pPreProc/issues) ·
[Discussions](https://github.com/crf-pfind/pPreProc/discussions)

## Download

The standalone **pPrime** Windows application is distributed as
`pPreProc-<version>-windows-x64.zip` (with SHA-256 checksum) from
[GitHub Releases](https://github.com/crf-pfind/pPreProc/releases). The
automatically generated source archives are not runnable application packages.
Installation and command examples are in the
[documentation](https://ppreproc.readthedocs.io/en/latest/getting-started/installation.html).

## Repository contents

This repository contains the public components that accompany the Windows
application:

- [Python PFB/PFC SDK and CLI](sdk/python/)
- [C++17 PFB/PFC SDK](sdk/cpp/)
- [PFB/PFC format specification](interfaces/pfb-pfc/)
- [English and Chinese documentation](docs/)

The proprietary application executables (`pXtract3` and `pParse2+`) and vendor
SDK source are not included; they run as Windows command-line/desktop binaries
and are not exposed as callable software libraries. External workflows can
invoke the Windows application and integrate its outputs through MGF/PF2 exports
or the open-source, cross-platform Python and C++17 PFB/PFC readers. The
supported application, SDK, and format combinations are listed in the
[compatibility reference](https://ppreproc.readthedocs.io/en/latest/reference/compatibility.html).

## Python SDK

```console
git clone https://github.com/crf-pfind/pPreProc.git
cd pPreProc
python -m pip install .
ppreproc-pfb validate sdk/python/tests/fixtures/minimal.pfb --full
```

```python
from ppreproc_pfb import PFBReader

with PFBReader("run.pfb") as reader:
    spectrum = reader.get_spectrum_by_scan(102)
```

See the [Python](https://ppreproc.readthedocs.io/en/latest/reference/python-api.html)
and [C++](https://ppreproc.readthedocs.io/en/latest/reference/cpp-api.html)
references for the complete public API.

## Support and license

- Report reproducible defects through [GitHub Issues](https://github.com/crf-pfind/pPreProc/issues).
- Use [GitHub Discussions](https://github.com/crf-pfind/pPreProc/discussions) for questions and proposals.
- Report vulnerabilities according to the [security policy](.github/SECURITY.md).
- Public contributions follow the [contribution guide](.github/CONTRIBUTING.md).

The public SDKs, specification, examples, and documentation are licensed under
[BSD-3-Clause](LICENSE). The Windows application and bundled runtimes are
governed by the terms included with each application release. Citation metadata
for the public PFB/PFC SDK are available in [CITATION.cff](CITATION.cff).
