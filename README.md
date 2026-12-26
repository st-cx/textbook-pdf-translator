# Textbook PDF Translator · 教材 PDF 中文重排翻译

**简体中文** | [English](./README.en.md)

把英文教材译成中文，**让段落自然换行、续页，保留原公式和代码**。每张译页的页边标明原书页码，做题时能翻回原文。支持数字 PDF、纯扫描件、带旧 OCR 文字层的文档和混合 PDF，也能处理没有书签的书。

[下载候选版源码](https://github.com/st-cx/textbook-pdf-translator/releases/tag/v2.0.0-rc.8) · [安装](docs/INSTALL.md) · [桌面操作](docs/AUTOMATIC.md) · [扫描件](docs/SCANNED_PDF.md) · [验证记录](docs/VALIDATION.md)

> **2.0.0-rc.8 仍是候选版。** 自动模式生成待检查的阅读稿，疑难处会保留英文并标记。大型教材尚未完成全书翻译和逐页验收。建议先用三页检查公式、图注和分页。

| [英文输入 PDF](examples/original-demo/generated/original-counting-en.pdf) | [中文重排 PDF](examples/original-demo/generated/native/counting-native-zh.pdf) |
| :---: | :---: |
| ![英文示例，包含行内公式、分式和 Python 代码](examples/original-demo/generated/source-preview.png) | ![中文段落重新断行，保留原公式和代码](examples/original-demo/generated/native/preview-001.png) |

试着对照中间的分式和下方的 Python 代码。这个[原创示例](examples/original-demo)用已知坐标和人工译文演示重排，未测试 OCR 或模型翻译质量。也可对照[图片版输入](examples/original-demo/generated/original-counting-image-only.pdf)与[图片版成品](examples/original-demo/generated/raster/counting-raster-zh.pdf)。

## 先试三页

已验证 **Windows x64、64 位 Python 3.13、Typst 0.15.1**。首次安装需要联网。下面的脚本会建立 `.venv`、安装依赖、下载并校验 Typst、准备识别模型。已解压源码的用户可直接在项目根目录执行最后一行。

```powershell
git clone https://github.com/st-cx/textbook-pdf-translator.git
cd textbook-pdf-translator
powershell -ExecutionPolicy Bypass -File .\安装依赖.ps1
```

### 在桌面生成阅读稿

1. 将 `config.example.json` 复制为 `config.json`，填写自己的服务地址、模型和密钥。检查单价与限额，示例价格只用于估算。不要提交真实配置。识别在本机运行，选择外部 API 时会向供应商发送翻译或复核所需的内容。
2. 双击 `开始翻译.bat`，选 PDF 和新的任务目录，页码填 `1-3`（PDF 物理页）。分别选择翻译和复核模型，点击「开始 / 继续翻译」。并发默认 32，可设为 1–32，限流时可先调低。
3. 进入任务目录的 `reading_draft`，打开 `*_中文阅读稿.pdf` 和 `阅读稿检查清单.html`。从清单找出保留英文、公式边界不清或图文关系存疑的原页，对照原 PDF 核查。

**继续上次任务**时保留原 PDF 位置并选回同一任务目录。点击「安全停止」会等待当前批次保存。停止后用「只生成阅读稿」可复用已有译文，无需再次请求模型。换书或换页码范围请另建目录。[完整操作说明](docs/AUTOMATIC.md)

### 用命令行分阶段处理

先分析来源。检查文字识别和公式边界后，再决定是否调用付费服务。

```powershell
.\.venv\Scripts\python.exe translate_pdf.py "书.pdf" --stage prepare --pages 1-3 --out "试译" --no-legacy-import
```

以下示例使用配置模板中的 `example` 和 `example-review`。如修改过供应商名称，请同步替换。严格流程遇到已知来源阻断项会停止，自动阅读稿可标记问题范围后继续。

```powershell
.\.venv\Scripts\python.exe translate_pdf.py --out "试译" --stage translate --provider example --workers 2
.\.venv\Scripts\python.exe translate_pdf.py --out "试译" --stage review --review-provider example-review --workers 2
.\.venv\Scripts\python.exe translate_pdf.py --out "试译" --stage layout
.\.venv\Scripts\python.exe translate_pdf.py --out "试译" --stage qa
```

只重排时可以复用解析和译文。也可用 `tp_worker.py` 领取并提交代理任务，无需外部翻译 API。[工作流程](docs/WORKFLOW.md) · [安装排障](docs/INSTALL.md)

## 哪些内容能保留

- **公式与代码**　数字页复用矢量对象，扫描页保留原图裁片。翻译时用身份标记保护对象，提交时检查缺失、重复或改写。旧 OCR 文字层仅作线索。
- **段落与页码**　正文 10.5 pt、习题 9.5 pt、图注与脚注 8.5 pt。图注、说明、习题和小问参与分页。无法确认印刷页码时，页边标注原 PDF 物理页。
- **图内标签**　中文放不下时，阅读稿可单独保留已核实的英文标签，其余译文仍显示。该标签不计入实际显示中文的数量，严格排版仍会报告问题。

<details>
<summary>公式、论证与版式的详细检查</summary>

- 已确认完整的[多行公式](evidence/display-math-layout-20261023.json)可指定独立成块，短注跟随，题号对齐正文首行。超宽时报告问题，保留原尺寸。
- [完整论证](docs/ARGUMENTS.md)按前提、分隔线、结论和原生标记联合复核。定义底色与页边标签随段落移动，检查原 CMYK 和字体资源。[设计块](docs/DESIGN_PANELS.md)
- 用原嵌入字体、字形 ID 和变换矩阵测量墨迹范围，核对斜体外伸与末端笔画。缺失字体或不支持的旋转会留下来源问题。中文朗道记号名称保持整词换行。
- [实验性显式复核](docs/EXPLICIT_REVIEW.md)覆盖核实过的数量单位、日期、月份、世纪及连续跨页正文，检查中文语序调整后的遗漏或重复。

</details>

## 当前验证到哪一步

[Rosen 全书记录](docs/ROSEN_PROGRESS.md)中，rc.8 的 1,118 张原页可追溯到 1,446 张输出页。28,579 个需译元素中，26,534 个实际显示中文，11 张输出页整页保留原文。仍有 1,748 条来源诊断待修或待核，其中涉及公式裁片、上下标及图文归属。这个数字不能直接当作数学错误数。

rc.8 修复了反复失败的请求阻塞后续翻译、图形拆散和照片重复归属等问题。[修复范围](docs/READING_REPAIR.md) · [完成标准](docs/CONVERGENCE.md) · [原始风险记录](evidence/ordinary-math-ink-risk-20261022.json) · [本机回归记录与文件哈希](evidence/source-regressions-20261030-convergence-v2.json)

<details>
<summary>展开历史样本与检查结果</summary>

| 内部样本 | 原页→译页 | 结果 |
|---|---:|---|
| Rosen代表性数字页 | 24→25 | 635条有效译文，458条语义复核；796/796个保护对象像素通过，另2处横幅有解释；4项提醒 |
| Rosen连续页 | 7→7 | 142条译文，111条复核；421/421个保护对象像素通过；3项提醒 |
| Weiss无文字层、无索引扫描小样 | 3→3 | 27条译文全部独立复核；38个保护对象中36项像素自动通过，2项小变量经目视确认；7项提醒保留 |

以上 35 张译页是 rc.2 的历史样本。另一次 source66 连续 7 页样本有 186 条有效译文、212/212 个成品对象像素通过，自动检查 0 错误、1 提醒。像素比对仅说明成品和当时裁片的一致性，原始裁片可能仍有遗漏。语义抽样也无法证明全书正确。详见[验证记录](docs/VALIDATION.md)。

</details>

## 架构与复用

```mermaid
flowchart LR
  PDF[数字 / 扫描 PDF] --> Parse[本地解析与来源台账]
  Parse --> Model[Book / Element / Asset]
  Model --> DB[SQLite统一规则与任务]
  DB --> API[API并发]
  DB --> Agent[代理领取]
  API --> Check[提交校验与语义复核]
  Agent --> Check
  Check --> Typst[Typst中文重排]
  Typst --> QA[来源页码与成品检查]
```

| 组件 | 使用方式 |
|---|---|
| BabelDOC 0.6.4 | 隔离适配字符、字体、段落与公式解析；最终排版走本项目Typst链路 |
| Typst 0.15.1 | 段落断行、分栏、分页及原公式对象嵌入 |
| PyMuPDF 1.28.2 | 原始对象保存、图像/矢量PDF处理和输出检查 |
| RapidOCR 3.10.0 + ONNX Runtime 1.31.0 | 本地正文识别，保留权重来源与校验值 |
| DocLayout-YOLO + Pix2Text MFD | 互补版面和公式检测，结合源图证据修正 |
| PDFMathTranslate-next | 供应商协议、限流和缓存参数设计参考，本项目独立集成 |

<details>
<summary>任务分配、限流和中断恢复</summary>

API 和代理共用 SQLite 任务、租约、规则版本及提交校验。可选多个供应商按容量和配额分担翻译，跨批次保留限流冷却时间。复核模型单独选择。可选的 `thinking` 和 `reasoning_effort` 字段默认不传。[并发与路由](docs/MODEL_ROUTING.md)

每次请求最多包含 6 个完整元素，大题另附完整只读上下文。截断后可拆分的请求会拆小，单个元素仍截断时保留待处理状态。反复无效的请求会记录原因，后续任务可继续。每个任务最多 128 次请求，含内联复核。有效的部分结果会保留，支持单段重做。

</details>

这是一套针对教材的工程改进。尚未启用托管 CI，也没有同条件速度、费用或质量对测。复杂布局、图内文字、扫描噪点和公式边界仍需人工检查。[架构说明](ARCHITECTURE.md) · [项目对比](docs/INNOVATION.md) · [完整限制](docs/LIMITATIONS.md) · [版本记录](CHANGELOG.md)

## 参与和许可

欢迎提交可公开分享的最小合成示例、诊断或修复。[参与开发](CONTRIBUTING.md)

自有代码采用 [AGPL-3.0-or-later](LICENSE)。依赖、模型和字体保留各自许可。仓库不含教材、译本、私人任务库、凭据、模型权重或运行时中文字库，仅附四个自绘测试小字体。MFD 权重上游的 MIT 与 AGPL 声明差异见[第三方说明](THIRD_PARTY.md)。
