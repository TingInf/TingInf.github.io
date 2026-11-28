# 学术个人主页内容计划

基于 `Ting_Jiang_CV.yaml` 整理。主页正文用英文撰写，下面的英文段落是可以直接放上去的草稿。

## 定位

一句话：**有数学背景、对 ML / 优化的数学基础感兴趣的计算机本科生，目前在 MPI Magdeburg 做随机低秩矩阵近似方向的学士论文。**

主页的目标读者是潜在导师和硕士/博士项目的招生方，所以重点放在研究兴趣、研究经历、论文和数学基础上。建筑学背景只在简介里用一句话交代，作为跨学科经历，不展开。

## 部署

- 平台：GitHub Pages，用户站点 `https://tinginf.github.io`（仓库名 `TingInf.github.io`）
- `_config.yml`：`url: https://tinginf.github.io`，`baseurl:` 留空
- 以后如果买了自定义域名，可以再绑定到 GitHub Pages

## 站点结构（导航栏）

| 页面                                                   | 保留 | 说明                                                        |
| ------------------------------------------------------ | ---- | ----------------------------------------------------------- |
| about (首页)                                           | ✅   | 照片、简介、研究兴趣、联系方式、News、Selected publications |
| publications                                           | ✅   | 1 篇论文 + 1 个会议报告                                     |
| projects                                               | ✅   | 2 个项目                                                    |
| teaching                                               | ✅   | 助教经历                                                    |
| cv                                                     | ⏸️   | 网页版 CV 暂时空着，先不放进导航栏，等精简版 CV 改好再上线  |
| blog, books, repositories, dropdown, plugins, profiles | ❌   | 模板示例页，删除或设置 `nav: false`                         |

## 1. 首页 (about)

**基本信息**

- Name: Ting Jiang
- Subtitle: BSc Computer Science student, Otto von Guericke University Magdeburg
- Email: ting.jiang@ovgu.de
- LinkedIn: tingjiangcs
- ORCID: 0009-0008-0808-2449
- Google Scholar: bk2RGHgAAAAJ
- GitHub: TingInf。目前没有公开仓库，等 2DGS 项目公开后再加到首页

**简介草稿**

> I am a BSc student in Computer Science at Otto von Guericke University Magdeburg, supported by the Deutschlandstipendium.
> I am currently writing my bachelor's thesis on **randomized low-rank matrix approximation and Nyström methods** in the Computational Methods in
> Systems and Control Theory group at the Max Planck Institute for Dynamics of Complex Technical Systems, supervised by Prof. Peter Benner and
> Dr. Anshul Prajapati.
>
> Previously, I worked as a research assistant at the Chair of Virtual and Augmented Reality at OVGU on web-based 3D Gaussian Splatting, which
> led to a full paper at ACM Web3D 2026.
>
> Before moving to computer science, I studied landscape architecture at Tsinghua University (BEng) and Politecnico di Milano (MSc).

**研究兴趣**

- Mathematical foundations of machine learning and optimization
- Geometric and symmetry structure in computation
- Provable guarantees

**News**（越新越靠前）

| 日期     | 内容                                                                                                                         |
| -------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Nov 2026 | Started my bachelor's thesis at MPI Magdeburg on randomized low-rank approximation and Nyström methods.                      |
| Oct 2026 | Our paper on portal-based spatial hyperlinking was presented at ACM Web3D 2026 (Doha, Qatar); I led the live Q&A online.     |
| Sep 2026 | Awarded the Deutschlandstipendium (2026–2027). 链接到带颁奖照片的详情页（Photo: Jana Dünnhaupt / Uni Magdeburg）             |
| Oct 2025 | PORTare presented by co-author Jinzi Liang at the 5th International Conference on Brownfield Regeneration (Milan, 6–10 Oct). |
| Oct 2025 | Started as a tutor for Introduction to the Theory of Computation at OVGU (1 Oct).                                            |

**Selected publications**：首页展示 Web3D 论文（在 bib 里设置 `selected={true}`）。

## 2. Publications

用 `_bibliography/papers.bib` 管理，删除模板里的示例条目。分成 "Conference papers" 和 "Presentations" 两组。

**Conference papers**

- Wilhelm Herbrich, **Ting Jiang**, Aurelia Föllner, Christian Hansen, Danny Schott. _Spatial Hyperlinking for Novices: Portal-Based Navigation of
  Multi-Room Volumetric Captures._ In Proceedings of the 31st ACM International Conference on 3D Web Technology (Web3D '26), Doha, Qatar,
  October 13–15, 2026.
  - DOI: 10.1145/3822516.3834874
  - Code: https://osf.io/ewcf3/overview?view_only=7c8dd92c5512440f9e88d1013af18a12
  - Preview: `publication_preview/web3d26_thumb.jpg`

**Presentations**

- **Ting Jiang**, Jinzi Liang. _PORTare: Transforming Magdeburg's Flood-Prone Ports._ 5th International Conference on Brownfield Regeneration and
  Ecological Restoration, Milan, Italy, October 6–10, 2025. Presented by Jinzi Liang.
  - Preview: `publication_preview/portare_thumb.jpg`

## 3. Projects

每个项目一张卡片：缩略图、一句话说明、链接。

1. **Differentiable 2D Gaussian Splatting Renderer in PyTorch** (2026)
   - Derived the differentiable forward model of rotated anisotropic Gaussians in local frames without matrix inversion; built a vectorized
     PyTorch renderer with adaptive density control and benchmarked it against a fixed-capacity baseline.
   - Link: Colab notebook；以后加 GitHub 链接
   - 卡片图：`publication_preview/2dgs_thumb.jpg`；详情页图：`projects/2dgs_progress.jpg`
2. **Web-based 3D Gaussian Splatting with Spatial Hyperlinking** (2025–2026)
   - Open-source web tool for 3DGS reconstruction, multi-device (VR/mobile) navigation, and portal-based linking between rooms.
   - Link: OSF source code + Web3D paper
   - 卡片图：`publication_preview/web3d26_thumb.jpg`；详情页图：`publication_preview/web3d26.jpg`
3. **（可选）Bachelor's thesis: Randomized Low-Rank Approximation**，标注 "ongoing"，以后再补结果。

## 4. Teaching

- **Tutor, Introduction to the Theory of Computation**, OVGU (2025–present). Weekly exercise sessions for 40+ students, taught in German.
- **Tutor, Introduction to Computer Science**, OVGU (two consecutive academic years). Java programming and core CS concepts, 40+ students.

## 5. CV 页

暂时空着。等精简版 CV 改好之后，嵌入或链接 PDF（`assets/pdf/Ting_Jiang_CV.pdf`），再加回导航栏。

## 不放上主页的内容

以下内容保留在 PDF CV 里，主页上不写：

- 高中经历和高考排名
- 各学校的世界排名
- 课程的具体分数
- 留学博主频道、篮球队队长等课外活动
- 交换学期、DSU 奖学金等细节

## 图片

全部放在 `assets/img/` 下。原始大图（web3d26.png 原图 12.8 MB）已经压缩，不放进仓库。

| 文件                                    | 内容                                                 | 尺寸      | 状态      |
| --------------------------------------- | ---------------------------------------------------- | --------- | --------- |
| `prof_pic.jpg`                          | 个人头像                                             | 400×600   | ✅        |
| `publication_preview/web3d26_thumb.jpg` | Web3D 缩略图：裁出中间平板操作 portal 的那一格       | 686×800   | ✅        |
| `publication_preview/web3d26.jpg`       | Web3D 三联图完整版，用于项目详情页                   | 1600×569  | ✅        |
| `publication_preview/2dgs_thumb.jpg`    | 2DGS 缩略图："Initial Gaussians" 和 "Step 2000" 并排 | 748×390   | ✅        |
| `projects/2dgs_progress.jpg`            | 2DGS 完整训练过程图（含 PSNR 和误差图），用于详情页  | 1188×793  | ✅        |
| `publication_preview/portare_thumb.jpg` | PORTare 报告首页：裁到标题、点阵和副标题             | 745×830   | ✅        |
| `favicon_tj.png`                        | 网站图标：深蓝底白色衬线 "TJ"                        | 512×512   | ✅        |
| `apple-touch-icon.png`                  | iOS 主屏图标，同上                                   | 180×180   | ✅        |
| `deutschlandstipendium_2026.jpg`        | 奖学金颁奖照片（2026-11-10），用于 News 详情页       | 1600×1067 | ✅        |
| `assets/pdf/Ting_Jiang_CV.pdf`          | 精简版 PDF CV                                        | —         | ⏸️ 待定稿 |

`_config.yml` 里对应设置：`icon: favicon_tj.png`，`apple_touch_icon: apple-touch-icon.png`。

## 待确认

1. 2DGS 项目公开到 GitHub 后，加上 `github_username` 和项目里的代码链接
2. 精简版 CV 定稿后：放 `assets/pdf/Ting_Jiang_CV.pdf`，从 `_config.yml` 的 `exclude` 里去掉 `_pages/cv.md`，`cv.md` 改回 `nav: true`
