# Kiwifruit flower models and fluid–structure interaction example

**Wei Hao (郝伟)** · [Download v1.1.0](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/tag/v1.1.0) · [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

Use the simplified case to explore how airflow interacts with a flower. The three detailed Siemens NX models provide separate geometries for studying the effect of flower form.

| File | Contents | Suggested hardware |
| --- | --- | --- |
| [kiwi-sim.sim](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.1.0/kiwi-sim.sim) | Idealized fluid–structure interaction (FSI) example in Simcenter STAR-CCM+ | Home desktop for an initial run |
| [kiwifruit-flower-half-open.prt](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.1.0/kiwifruit-flower-half-open.prt) | Half-open flower · 半开型 | Engineering workstation or HPC system for simulation |
| [kiwifruit-flower-fully-open.prt](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.1.0/kiwifruit-flower-fully-open.prt) | Fully open flower · 全开型 | Engineering workstation or HPC system for simulation |
| [kiwifruit-flower-recurved.prt](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/download/v1.1.0/kiwifruit-flower-recurved.prt) | Flower with recurved petals · 反卷型 | Engineering workstation or HPC system for simulation |

Download the model files from **Releases → Assets**. The source ZIP and Git clone contain the documentation and [checksums](SHA256SUMS). Compare each file's SHA-256 digest with the entry for that release.

## Start with the simplified case

Open a copy of `kiwi-sim.sim` in a compatible, licensed installation of Simcenter STAR-CCM+. The recorded version is 2210 (build 17.06.007). This idealized FSI case is designed for an initial simulation on a home computer. The saved iteration counter is zero. Runtime and memory use depend on the mesh, time step, solver settings and hardware. No minimum hardware specification or benchmark is provided.

Inspect the fluid region, the structural material properties, the supports and the fluid–solid interfaces. The model includes labels for petals (花瓣), styles (花柱), the flower center (花心) and the flower stalk (花杆). Inspect the mesh motion and the time step before starting a short test run.

## Use the detailed geometries

The three `.prt` files are native Siemens NX geometries with NX 12.0.0.27 recorded in the files. Each is a starting point for a new simulation. Only the download names were translated. Internal labels may be in Chinese.

1. Open a copy of the selected part in NX. Check its units, orientation, geometry and gaps between adjacent organs. Import the geometry into a compatible simulation environment.
2. Use the simplified case as a workflow reference. Rebuild the fluid domain, identify the individual solid regions and reassign their interfaces, material properties, supports and flow boundaries for this geometry.
3. Generate a new mesh and check narrow gaps, surface assignments and mesh quality. Test the setup with a short run, then assess mesh and time-step sensitivity before comparing flower forms.

For the detailed geometries, the author recommends a dedicated workstation or an HPC system to accommodate larger meshes and coupled calculations. The CAD files have no precomputed solver results. The example is separate from the rigid-wall particle-deposition calculations described in the associated study. This release does not provide a complete set of solved cases for the study.

## Citation and license

Hao, Wei. *Kiwifruit flower models and fluid–structure interaction example*. Version 1.1.0. [GitHub release](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/tag/v1.1.0).

The simulation case, three CAD models and documentation are available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Credit Wei Hao, link to the release and license, and indicate any changes when sharing. The software is separately licensed.

## 中文说明

[下载 v1.1.0 的全部模型文件](https://github.com/imau-davyhao/kiwifruit-flower-cfd/releases/tag/v1.1.0)。建议先在家用电脑上用简化的流固耦合算例 `kiwi-sim.sim` 熟悉建模与求解流程。该工程保存时的迭代计数为 0。运行所需的时间和内存取决于网格、时间步长及硬件配置。

三份 NX 几何模型分别对应半开型、全开型及花瓣反卷型。开展精细模拟时，可参照简化算例，针对各花型重新建立流体域、划分网格、指定材料和约束，并检查流固交界面。建议使用工程工作站或高性能计算平台。详细几何文件不含求解结果。简化算例用于演示流固耦合流程，论文中的颗粒沉积比较采用刚性壁面条件。

使用时请署名郝伟，注明版本、来源及修改情况，并遵守 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 许可。
