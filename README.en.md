# YCNodes

[简体中文](README.md) · English

## About

Select images from folders or batches, scale them to fit a canvas, and composite them with matching masks.

**Features**

- Folder input by index or filename-based batch
- Overlay controls for rotation, opacity and position
- Mask inversion and preview

<details>
<summary>Supported options for common parameters</summary>

- [Load Images From Folder YC](docs-en/ports-01.md#node-8) · `mode`  
  `single` · `incremental` · `random` · `batch`
- [Image Blend MaskFit Cover](docs-en/ports-01.md#node-3) · `blend_mode`  
  `normal` · `multiply` · `screen` · `overlay` · `soft_light` · `hard_light` · `darken` · `lighten` · `color_dodge` · `color_burn` · `difference` · `exclusion` · `hue` · `saturation` · `color` · `luminosity`

</details>

<a name="catalog"></a>

[Browse all 30 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Resize and composite images with a mask</summary>

1. Read images from a folder.
2. Select an image by index.
3. Preview the matching mask.
4. Resize and composite the image.

Nodes · [Load Images From Folder YC](docs-en/ports-01.md#node-8) · [Image Batch Selector](docs-en/ports-01.md#node-2) · [MaskPreview\_YC](docs-en/ports-02.md#node-20) · [Image Blend MaskFit Cover](docs-en/ports-01.md#node-3)

![Resize and composite images with a mask (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Images From Folder YC wiring diagram](docs-cn/art/node-008.svg)

</details>

<details>
<summary>Read a frame count</summary>

The parser extracts the number from `73 frames` and uses `0` if there is no match.

Example node · [Extract Number (YC)](docs-en/ports-02.md#node-13)

![Read a frame count](docs-cn/art/node-013.svg)

</details>

## ComfyUI workflow

[Read a frame count · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/117-extract-number.json)

The preview should contain `73`.

[Compare side-by-side and masked overlay layouts · JSON](example/IC%20image%20combination%20example.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-ycnodes-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Image Blend MaskFit Cover`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
