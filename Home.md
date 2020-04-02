# Notes

This repository contains the source code for the [`convert_prcs` extension][ConvertPRCS extension] for [Mercurial][] and
this wiki describes the repository.

[Mercurial]: <http://mercurial.selenic.com/>
[ConvertPRCS extension]: <http://mercurial.selenic.com/wiki/ConvertPrcsExtension>

[![(PyPI)](https://img.shields.io/pypi/v/hg-convert-prcs-extension)][hg-convert-prcs-extension at PyPI]
[![(Build status)](https://dev.azure.com/kazssym/PRCS%20Salvage/_apis/build/status/vx68k.hg-convert-prcs-extension?branchName=master)](https://dev.azure.com/kazssym/PRCS%20Salvage/_build/latest?definitionId=13&branchName=master)

[hg-convert-prcs-extension at PyPI]: https://pypi.org/project/hg-convert-prcs-extension/

# Usage

Enable this plugin in your `hgrc` file as follows:

```ini
[extensions]
;; Other extensions you need, and
convert =
convert_prcs =
```
