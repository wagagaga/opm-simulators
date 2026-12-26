![OPM logo](https://github.com/OPM/.github/blob/main/profile/OPM%20logo%20small%20cropped.png)
# Open Porous Media Simulators
[![Home Page](https://img.shields.io/badge/Home_Page-opm--project.org-8888FF)](https://opm-project.org/)
[![License](https://img.shields.io/badge/License-GPL_V.3%2B-2ea44f)](#)
[![Documentation](https://img.shields.io/badge/docs-manual-999999)](https://opm-project.org/?page_id=955)
[![Main Article - 10.1016/j.camwa.2020.05.014](https://img.shields.io/badge/Main_Article-10.1016%2Fj.camwa.2020.05.014-FF9900)](https://doi.org/10.1016/j.camwa.2020.05.014)
[![Zenodo](https://img.shields.io/badge/Zenodo_Src-10.5281%2Fzenodo.12637570-ff2222)](https://doi.org/10.5281/zenodo.12637570)

> The `opm-simulators` repository contains the OPM Flow reservoir simulator which uses automatic differentiation and standard input-formats to simulate reservoirs of industrial complexity on real assets by commercial actors. It is cooperatively developed by multiple industry-partners and academic institutions under the GPL 3 license.
>
> Flow is a fully implicit black-oil simulators which also supports CO2 storage, H2 storage, thermal simulations, solvents, as well as polymers. It works with the Eclipse formats, making it easy to integrate into existing workflows. The automatic differentiation is implemented in [opm-common](https://github.com/OPM/opm-common). The manual can be found here on the OPM [home page](https://opm-project.org/?page_id=955).

## Supported Platforms
- RHEL 8+
- Ubuntu 22.04 LTS and 24.04 LTS
- Debian
- Mac OS X
- WSL2

[Download binaries here](https://opm-project.org/?page_id=36)


## Building from Source
`opm-simulators` Depends on:
- [opm-common](https://github.com/OPM/opm-common)
- [opm-grid](https://github.com/OPM/opm-grid)
- [Dune and all other dependencies are listed and tracked on the home page](https://opm-project.org/?page_id=239)

[Follow the build instructions on the home page](http://opm-project.org/?page_id=36).


## In-Code Documentation
In addition to providing the [manual](https://opm-project.org/?page_id=955) we also document the source code with Doxygen, using the `make doc` command.

### Numerical aquifer summary output

`ANQR` reports the net surface-volume flow rate through the numerical aquifer's
`AQUCON` connections. Internal aquifer flow and connections to reservoir cells
not listed in `AQUCON` are excluded. `ANQT` integrates the same rate over time.


## Reporting Issues
Issues can either be reported here on [GitHub repository](https://github.com/OPM/opm-simulators/issues), or using the [OPM mailing list](https://opm-project.org/?page_id=358)

To help diagnose build errors, please provide a link to a build log together
with the issue description.

You can capture such a log from the build using the `script' utility, e.g.:

    LOGFILE=$(date +%Y%m%d-%H%M-)build.log ;
    cmake -E cmake_echo_color --cyan --bold "Log file: $LOGFILE" ;
    script -q $LOGFILE -c 'cmake ../opm-core -DCMAKE_BUILD_TYPE=Debug' &&
    script -q $LOGFILE -a -c 'ionice nice make -j 4 -l 3' ||
    cat CMakeCache.txt CMakeFiles/CMake*.log >> $LOGFILE

The resulting file can be uploaded to for instance gist.github.com.


## Citing
To cite OPM Flow we primarily use the paper `The Open Porous Media Flow reservoir simulator` published in the `Computers & Mathematics with Applications` (CAMWA) Journal. The correctly attribute credit to later contributors, we also want the Zenodo repository containing the source code to be cited. The BibTex for both can be found below.
<details>
<summary>BibTeX for CAMWA article</summary>

```bibtex
@article{OPMFLOW,
 title = {The {Open} {Porous} {Media} {Flow} reservoir simulator},
 journal = {Computers \& Mathematics with Applications},
 volume = {81},
 pages = {159-185},
 year = {2021},
 note = {Development and Application of Open-source Software for Problems with Numerical PDEs},
 issn = {0898-1221},
 doi = {https://doi.org/10.1016/j.camwa.2020.05.014},
 url = {https://www.sciencedirect.com/science/article/pii/S0898122120302182},
 author = {Atgeirr Flø Rasmussen and Tor Harald Sandve and Kai Bao and Andreas Lauser and Joakim Hove and Bård Skaflestad and Robert Klöfkorn and Markus Blatt and Alf Birger Rustad and Ove Sævareid and Knut-Andreas Lie and Andreas Thune}
}
```
</details>

<details>
<summary> BibTeX for source code (Zenodo) </summary>

```bibtex
@software{ahmed_2025_15573878,
  author       = {Ahmed, Elyes and
                  Alvestad, Jostein and
                  BAO, KAI and
                  Baxendale, David and
                  Berge, Runar Lie and
                  Berland, Håvard and
                  Blatt, Markus and
                  Bowden, Josh and
                  Bueno, Jose Eduardo and
                  Chang, Justin and
                  Egberts, Paul and
                  Fuchs, Franz Georg and
                  Hægland, Håkon and
                  Hove, Joakim and
                  Kippe, Vegard and
                  Klöfkorn, Robert and
                  Krogstad, Stein and
                  Kvarving, Arne Morten and
                  Landa Marban, David and
                  Logstein, Jan Inge and
                  Lye, Kjetil Olsen and
                  Machado, Cintia Goncalves and
                  Marchiori, Giacomo and
                  Meyer Andersen, Tobias and
                  Mykkeltvedt, Trine and
                  Nane, Razvan and
                  Nebel, Lisa Julia and
                  Nilsen, Halvor Møll and
                  Qiu, Tong Dong and
                  Qiu, Tuoling and
                  Rasmussen, Atgeirr Flø and
                  Ritorto, Antonella and
                  Rustad, Alf Birger and
                  Sandve, Tor Harald and
                  Sævareid, Ove and
                  Skaflestad, Bård and
                  Skille, Torbjørn and
                  Tveit, Svenn and
                  Verveer, Peter and
                  Tóth, Michal and
                  Goodfield, Matthew and
                  Sæternes, Erik Hide},
  title        = {OPM Flow 2025.04},
  month        = jun,
  year         = 2025,
  publisher    = {Zenodo},
  version      = {2025.04},
  doi          = {10.5281/zenodo.15573878},
  url          = {https://doi.org/10.5281/zenodo.15573878},
}
```
</details>

We try to keep track of all publications having used OPM Flow in their scientific papers [here](https://opm-project.org/?page_id=39). Reach out to the contact point mentioned on the page if you want your article there.

## Contributing

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to contribute to this project.

---

# 中文说明

## Open Porous Media（OPM）多孔介质模拟器

[项目主页](https://opm-project.org/) · [使用手册](https://opm-project.org/?page_id=955) · [主要论文](https://doi.org/10.1016/j.camwa.2020.05.014) · [Zenodo 源码存档](https://doi.org/10.5281/zenodo.12637570)

`opm-simulators` 仓库包含油藏数值模拟器 **OPM Flow**。它采用自动微分技术和行业标准输入格式，企业可用它模拟实际油气田中具有工业级复杂度的油藏。多家企业与科研院校共同开发了这一软件，采用 GPL 第 3 版许可证。

Flow 是一款采用全隐式方法的黑油模拟器，也支持二氧化碳封存、地下储氢、热采、溶剂驱和聚合物驱等过程的模拟。它兼容 Eclipse 文件格式，便于接入已有的油藏模拟工作流程。自动微分功能由 [opm-common](https://github.com/OPM/opm-common) 实现。[OPM 官网](https://opm-project.org/?page_id=955)提供使用手册。

## 支持的平台

- Red Hat Enterprise Linux（RHEL）8 及以上版本
- Ubuntu 22.04 LTS 和 24.04 LTS
- Debian
- Mac OS X
- 适用于 Linux 的 Windows 子系统第二版（WSL 2）

[下载已编译的软件包](https://opm-project.org/?page_id=36)

## 从源码编译

编译 `opm-simulators` 需要以下依赖项。

- [opm-common](https://github.com/OPM/opm-common)
- [opm-grid](https://github.com/OPM/opm-grid)
- [Dune 及其他依赖项的完整清单](https://opm-project.org/?page_id=239)，由项目官网持续维护

请按[官网的编译指南](https://opm-project.org/?page_id=36)操作。

## 源码文档

除了[使用手册](https://opm-project.org/?page_id=955)，项目还提供了 Doxygen 格式的源码注释。运行 `make doc` 即可生成源码文档。

### 数值含水层的汇总输出

`ANQR` 表示通过数值含水层中由 `AQUCON` 指定的连接、按地面条件折算的净体积流量。计算时排除含水层内部的流动，也排除含水层与未在 `AQUCON` 中列出的油藏网格单元之间的流动。`ANQT` 是该净流量对时间的积分，表示累计净流量。

## 反馈问题

可以在[上游项目的 GitHub Issues 页面](https://github.com/OPM/opm-simulators/issues)提交问题，也可以通过 [OPM 邮件列表](https://opm-project.org/?page_id=358)反馈。

遇到编译错误时，请在描述问题的同时附上编译日志链接，方便开发者排查。可以用 `script` 工具记录编译过程，例如运行以下命令。

```bash
LOGFILE=$(date +%Y%m%d-%H%M-)build.log ;
cmake -E cmake_echo_color --cyan --bold "Log file: $LOGFILE" ;
script -q $LOGFILE -c 'cmake ../opm-core -DCMAKE_BUILD_TYPE=Debug' &&
script -q $LOGFILE -a -c 'ionice nice make -j 4 -l 3' ||
cat CMakeCache.txt CMakeFiles/CMake*.log >> $LOGFILE
```

生成的日志文件可以上传到 [GitHub Gist](https://gist.github.com/) 等平台。

## 引用方式

引用 OPM Flow 时，请优先引用发表在 *Computers & Mathematics with Applications*（CAMWA）期刊上的论文《The Open Porous Media Flow reservoir simulator》。为使后续参与开发的贡献者也得到应有的署名，项目团队希望使用者同时引用 Zenodo 上的源代码存档。展开下方条目即可复制对应的 BibTeX 记录。

<details>
<summary>CAMWA 论文的 BibTeX 引用条目</summary>

```bibtex
@article{OPMFLOW,
 title = {The {Open} {Porous} {Media} {Flow} reservoir simulator},
 journal = {Computers \& Mathematics with Applications},
 volume = {81},
 pages = {159-185},
 year = {2021},
 note = {Development and Application of Open-source Software for Problems with Numerical PDEs},
 issn = {0898-1221},
 doi = {https://doi.org/10.1016/j.camwa.2020.05.014},
 url = {https://www.sciencedirect.com/science/article/pii/S0898122120302182},
 author = {Atgeirr Flø Rasmussen and Tor Harald Sandve and Kai Bao and Andreas Lauser and Joakim Hove and Bård Skaflestad and Robert Klöfkorn and Markus Blatt and Alf Birger Rustad and Ove Sævareid and Knut-Andreas Lie and Andreas Thune}
}
```
</details>

<details>
<summary>Zenodo 源代码的 BibTeX 引用条目</summary>

```bibtex
@software{ahmed_2025_15573878,
  author       = {Ahmed, Elyes and
                  Alvestad, Jostein and
                  BAO, KAI and
                  Baxendale, David and
                  Berge, Runar Lie and
                  Berland, Håvard and
                  Blatt, Markus and
                  Bowden, Josh and
                  Bueno, Jose Eduardo and
                  Chang, Justin and
                  Egberts, Paul and
                  Fuchs, Franz Georg and
                  Hægland, Håkon and
                  Hove, Joakim and
                  Kippe, Vegard and
                  Klöfkorn, Robert and
                  Krogstad, Stein and
                  Kvarving, Arne Morten and
                  Landa Marban, David and
                  Logstein, Jan Inge and
                  Lye, Kjetil Olsen and
                  Machado, Cintia Goncalves and
                  Marchiori, Giacomo and
                  Meyer Andersen, Tobias and
                  Mykkeltvedt, Trine and
                  Nane, Razvan and
                  Nebel, Lisa Julia and
                  Nilsen, Halvor Møll and
                  Qiu, Tong Dong and
                  Qiu, Tuoling and
                  Rasmussen, Atgeirr Flø and
                  Ritorto, Antonella and
                  Rustad, Alf Birger and
                  Sandve, Tor Harald and
                  Sævareid, Ove and
                  Skaflestad, Bård and
                  Skille, Torbjørn and
                  Tveit, Svenn and
                  Verveer, Peter and
                  Tóth, Michal and
                  Goodfield, Matthew and
                  Sæternes, Erik Hide},
  title        = {OPM Flow 2025.04},
  month        = jun,
  year         = 2025,
  publisher    = {Zenodo},
  version      = {2025.04},
  doi          = {10.5281/zenodo.15573878},
  url          = {https://doi.org/10.5281/zenodo.15573878},
}
```
</details>

项目团队在[论文列表](https://opm-project.org/?page_id=39)中持续收录使用 OPM Flow 开展研究的论文。如希望收录你的文章，请通过该页面列出的联系方式与团队联系。

## 参与贡献

请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，了解如何为本项目贡献代码或文档。
