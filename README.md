# YCNodes

简体中文 · [English](README.en.md)

## 简介

从文件夹或图像批次选取素材，按画幅缩放并用遮罩合成。

**主要功能**

- 按索引读取目录中的单张图片，或按文件名批量读取
- 叠图时可独立设置旋转角度、透明度和横纵偏移
- 支持蒙版反转和预览

<details>
<summary>常用参数的可选值</summary>

- [Load Images From Folder YC](docs-cn/ports-01.md#node-8) · `mode`  
  `single` · `incremental` · `random` · `batch`
- [Image Blend MaskFit Cover](docs-cn/ports-01.md#node-3) · `blend_mode`  
  `normal` · `multiply` · `screen` · `overlay` · `soft_light` · `hard_light` · `darken` · `lighten` · `color_dodge` · `color_burn` · `difference` · `exclusion` · `hue` · `saturation` · `color` · `luminosity`

</details>

<a name="catalog"></a>

[查看全部 30 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按遮罩缩放并合成素材</summary>

从文件夹或图像批次按序号挑选素材，缩放到目标画幅后用遮罩合成。批量处理前先预览几组图像与遮罩，确认两者的顺序一致。

相关节点　[Load Images From Folder YC](docs-cn/ports-01.md#node-8) · [Image Batch Selector](docs-cn/ports-01.md#node-2) · [MaskPreview\_YC](docs-cn/ports-02.md#node-20) · [Image Blend MaskFit Cover](docs-cn/ports-01.md#node-3)

![按遮罩缩放并合成素材](docs-cn/art/workflow.svg)

![Load Images From Folder YC 接线图](docs-cn/art/node-008.svg)

</details>

<details>
<summary>从帧数描述提取数字</summary>

从 `73 frames` 提取数字，未匹配时使用默认值 `0`。

示例节点　[Extract Number (YC)](docs-cn/ports-02.md#node-13)

![从帧数描述提取数字](docs-cn/art/node-013.svg)

</details>

## ComfyUI 工作流

[从帧数描述提取数字 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/117-extract-number.json)

预览文本应包含 `73`。

[对比横向拼接与蒙版叠加 · JSON](example/IC%20image%20combination%20example.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-ycnodes-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Image Blend MaskFit Cover`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
