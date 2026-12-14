<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="YCNodes · 批量配对图像与遮罩并合成画面"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/117-extract-number.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

从文件夹或图像批次选取素材，按画幅缩放并用遮罩合成。配套的遮罩复制、重复和预览工具方便在批量处理前检查图像与遮罩的对应关系。

## 使用示例

![从文件夹读取图片 → 按序号选择素材 → 预览对应遮罩 → 缩放并合成画面](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.5**　·　**30** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-ycnodes-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **AD Image Selector**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [AD Image Selector](docs-cn/ports-01.md#node-1) | `AdvancedImageSelector` | 3 / 10 | `IMAGE` · `INT` · `STRING` |
| [Image Batch Selector](docs-cn/ports-01.md#node-2) | `ImageBatchSelector` | 2 / 1 | `IMAGE` |
| [Image Blend MaskFit Cover](docs-cn/ports-01.md#node-3) | `ImageBlendMaskFitCover` | 10 / 1 | `IMAGE` |
| [Image Blend Resize](docs-cn/ports-01.md#node-4) | `ImageBlendResize` | 10 / 3 | `IMAGE` · `MASK` |
| [Image Save YC](docs-cn/ports-01.md#node-5) | `YC_Image_Save` | 9 / 2 | `IMAGE` · `STRING` |
| [Image Selector](docs-cn/ports-01.md#node-6) | `ImageSelector` | 0 / 21 | `IMAGE` |
| [Image Upscale Tiled](docs-cn/ports-01.md#node-7) | `ImageUpscaleTiled` | 5 / 0 | `IMAGE` |
| [Load Images From Folder YC](docs-cn/ports-01.md#node-8) | `LoadImagesFromFolder` | 3 / 7 | `IMAGE` · `STRING` |
| [YC Constrain Image](docs-cn/ports-01.md#node-9) | `YCConstrainImage` | 6 / 0 | `IMAGE` |
| [YC Image Accumulator](docs-cn/ports-01.md#node-10) | `YCImageAccumulator` | 2 / 8 | `IMAGE` · `MASK` |
| [LoRA Selector (YC)](docs-cn/ports-02.md#node-11) | `YC Super Selector` | 2 / 11 | `*` |
| [Dynamic Threshold](docs-cn/ports-02.md#node-12) | `DynamicThreshold` | 1 / 0 | `FLOAT` |
| [Extract Number (YC)](docs-cn/ports-02.md#node-13) | `YC Extract Number` | 2 / 0 | `INT` |
| [Mask Condition Switch (YC)](docs-cn/ports-02.md#node-14) | `YC Mask Condition Switch` | 3 / 2 | `MASK` · `BOOLEAN` |
| [Seed List (YC)](docs-cn/ports-02.md#node-15) | `YC Seed List` | 5 / 0 | `INT` |
| [Text Condition Switch (YC)](docs-cn/ports-02.md#node-16) | `YC Text Condition Switch` | 3 / 2 | `IMAGE` · `BOOLEAN` |
| [Text Index Switch (YC)](docs-cn/ports-02.md#node-17) | `YC Text Index Switch` | 1 / 12 | `STRING` |
| [Universal Condition Gate (YC)](docs-cn/ports-02.md#node-18) | `YC Universal Gate` | 4 / 1 | `*` · `BOOLEAN` |
| [Mask Blur (YC)](docs-cn/ports-02.md#node-19) | `YCMaskBlur` | 3 / 0 | `MASK` |
| [MaskPreview\_YC](docs-cn/ports-02.md#node-20) | `MaskPreviewNode` | 1 / 0 | 执行终点 |
| [Mask Batch Composite](docs-cn/ports-03.md#node-21) | `MaskBatchComposite` | 2 / 0 | `MASK` |
| [Mask Batch Copy](docs-cn/ports-03.md#node-22) | `MaskBatchCopy` | 1 / 0 | `MASK` |
| [Mask From Batch](docs-cn/ports-03.md#node-23) | `MaskFromBatch` | 3 / 0 | `MASK` |
| [Mask Repeat Batch](docs-cn/ports-03.md#node-24) | `MaskRepeatBatch` | 2 / 0 | `MASK` |
| [text keyword](docs-cn/ports-03.md#node-25) | `TextKeyword` | 4 / 0 | `STRING` |
| [YC text box](docs-cn/ports-03.md#node-26) | `YC_SingleTextNode` | 1 / 0 | `STRING` |
| [YC text box combine](docs-cn/ports-03.md#node-27) | `YC_FiveTextCombineNode` | 6 / 0 | `STRING` |
| [YC Text Bracket Replace](docs-cn/ports-03.md#node-28) | `TextBracketReplace` | 4 / 1 | `STRING` |
| [YC Text Image Generator](docs-cn/ports-03.md#node-29) | `YCTextImageGenerator` | 17 / 0 | `IMAGE` · `MASK` |
| [YC text replace](docs-cn/ports-03.md#node-30) | `YC_textReplaceNode` | 1 / 6 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-ycnodes-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-YCNodes](https://github.com/yichengup/ComfyUI-YCNodes.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`52` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
