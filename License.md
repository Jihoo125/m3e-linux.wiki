# License

Materialized Linux's own source code is licensed under the **MIT License** - see [LICENSE.md](https://github.com/Jihoo125/m3e-linux/blob/main/LICENSE.md) for the full text and [NOTICE.md](https://github.com/Jihoo125/m3e-linux/blob/main/NOTICE.md) for third-party notices.

Copyright (c) 2026 Jihoo125.

## What MIT means

| | |
|---|---|
| **Permitted** | Commercial use, modification, distribution, sublicensing, private use |
| **Conditions** | Include the copyright notice and permission notice in copies or substantial portions |
| **Limitations** | No warranty; no liability |

In short: you can do almost anything with the code, including using it in proprietary projects, as long as you keep the notice. The software is provided "as is".

## Third-party components

The MIT license covers the project's own code only. Vendored and packaged components keep their own licenses:

- **material-color-utilities** (`third_party/src/material-color-utilities`) - Apache License 2.0. Google's reference implementation, retained as the verification reference for `libm3`.
- **wlroots** - MIT, vendored and pinned (decision D-002).
- **Debian 13 packages in the live ISO** - Linux, systemd, GRUB, Qt, PipeWire, NetworkManager, BlueZ, UPower, UDisks2, PackageKit, Firefox ESR, Inter, Noto and others; each under its own license.

The README's "License and upstream credits" section lists the upstream components the distribution builds on.

## Contributions

By contributing to the repository, you agree that your contributions are licensed under the same MIT license. See [Contributing](Contributing).