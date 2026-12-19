# Kiwifruit flower CFD simulation

**Wei Hao (郝伟)** · [Release v1.0.0](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/tag/v1.0.0) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

[Download kiwi-sim.sim (80.1 MiB)](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.0.0/kiwi-sim.sim)

This release provides one Simcenter STAR-CCM+ case for studying particle transport and deposition on a kiwifruit flower. The file is attached to the release. Cloning the repository or downloading the source ZIP retrieves the documentation and checksum only.

## Inspect the case

1. Download `kiwi-sim.sim` and compare the SHA-256 digest with [SHA256SUMS](SHA256SUMS). The original file is 84,008,181 bytes.
2. Open a working copy in Simcenter STAR-CCM+. The file records version 2210, build 17.06.007 (Windows, double precision). A compatible installation and license are required.
3. Inspect the geometry, region boundaries, Lagrangian phase (`keli`) and injector (`Injector 1`). Some object names are in Chinese, including 花瓣 (petal), 花柱 (style), 花心 (flower center) and 花杆 (flower stalk).

The stored iteration counter is zero. This single case documents a model setup. It does not establish that all flower forms, orientations, inlet velocities or converged solutions are present. Check the boundary assignments and injection settings before running a new case. The software and experimental records are outside this release.

## Citation and reuse

Hao, Wei. *Kiwifruit flower CFD simulation*, v1.0.0. [GitHub release](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/tag/v1.0.0).

The author-provided simulation file is distributed under [Creative Commons Attribution–NonCommercial 4.0 International](https://creativecommons.org/licenses/by-nc/4.0/). Credit Wei Hao, link to the release and the license, and indicate any changes.

## 中文说明

[下载仿真文件](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.0.0/kiwi-sim.sim)。本版本公开一份猕猴桃花朵喷雾颗粒输运与沉积的 STAR-CCM+ 工程。请在发行页面的附件中下载原文件，核对校验值后用兼容版本打开副本。工程记录的保存版本为 2210（17.06.007），迭代计数为 0。该文件用于查阅模型设置，未核实是否可复现论文的全部工况。非商业使用及修改请遵守 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，注明作者郝伟、版本、来源及修改情况。
