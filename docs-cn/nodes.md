# YCNodes · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<details>
<summary>跳转到菜单分组</summary>

- [YCNode/Image](#group-1) (10)
- [YCNode/LoRA](#group-2) (1)
- [YCNode/Logic](#group-3) (7)
- [YCNode/Mask](#group-4) (2)
- [YCNode/Mask/Batch](#group-5) (4)
- [YCNode/Text](#group-6) (6)

</details>

<a name="group-1"></a>

### YCNode/Image

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [AD Image Selector](ports-01.md#node-1) | `AdvancedImageSelector` | 3 / 10 | `IMAGE` · `INT` · `STRING` |
| [Image Batch Selector](ports-01.md#node-2) | `ImageBatchSelector` | 2 / 1 | `IMAGE` |
| [Image Blend MaskFit Cover](ports-01.md#node-3) | `ImageBlendMaskFitCover` | 10 / 1 | `IMAGE` |
| [Image Blend Resize](ports-01.md#node-4) | `ImageBlendResize` | 10 / 3 | `IMAGE` · `MASK` |
| [Image Save YC](ports-01.md#node-5) | `YC_Image_Save` | 9 / 2 | `IMAGE` · `STRING` |
| [Image Selector](ports-01.md#node-6) | `ImageSelector` | 0 / 21 | `IMAGE` |
| [Image Upscale Tiled](ports-01.md#node-7) | `ImageUpscaleTiled` | 5 / 0 | `IMAGE` |
| [Load Images From Folder YC](ports-01.md#node-8) | `LoadImagesFromFolder` | 3 / 7 | `IMAGE` · `STRING` |
| [YC Constrain Image](ports-01.md#node-9) | `YCConstrainImage` | 6 / 0 | `IMAGE` |
| [YC Image Accumulator](ports-01.md#node-10) | `YCImageAccumulator` | 2 / 8 | `IMAGE` · `MASK` |

<a name="group-2"></a>

### YCNode/LoRA

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [LoRA Selector (YC)](ports-02.md#node-11) | `YC Super Selector` | 2 / 11 | `*` |

<a name="group-3"></a>

### YCNode/Logic

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Dynamic Threshold](ports-02.md#node-12) | `DynamicThreshold` | 1 / 0 | `FLOAT` |
| [Extract Number (YC)](ports-02.md#node-13) | `YC Extract Number` | 2 / 0 | `INT` |
| [Mask Condition Switch (YC)](ports-02.md#node-14) | `YC Mask Condition Switch` | 3 / 2 | `MASK` · `BOOLEAN` |
| [Seed List (YC)](ports-02.md#node-15) | `YC Seed List` | 5 / 0 | `INT` |
| [Text Condition Switch (YC)](ports-02.md#node-16) | `YC Text Condition Switch` | 3 / 2 | `IMAGE` · `BOOLEAN` |
| [Text Index Switch (YC)](ports-02.md#node-17) | `YC Text Index Switch` | 1 / 12 | `STRING` |
| [Universal Condition Gate (YC)](ports-02.md#node-18) | `YC Universal Gate` | 4 / 1 | `*` · `BOOLEAN` |

<a name="group-4"></a>

### YCNode/Mask

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Mask Blur (YC)](ports-02.md#node-19) | `YCMaskBlur` | 3 / 0 | `MASK` |
| [MaskPreview\_YC](ports-02.md#node-20) | `MaskPreviewNode` | 1 / 0 | 执行终点 |

<a name="group-5"></a>

### YCNode/Mask/Batch

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Mask Batch Composite](ports-03.md#node-21) | `MaskBatchComposite` | 2 / 0 | `MASK` |
| [Mask Batch Copy](ports-03.md#node-22) | `MaskBatchCopy` | 1 / 0 | `MASK` |
| [Mask From Batch](ports-03.md#node-23) | `MaskFromBatch` | 3 / 0 | `MASK` |
| [Mask Repeat Batch](ports-03.md#node-24) | `MaskRepeatBatch` | 2 / 0 | `MASK` |

<a name="group-6"></a>

### YCNode/Text

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [text keyword](ports-03.md#node-25) | `TextKeyword` | 4 / 0 | `STRING` |
| [YC text box](ports-03.md#node-26) | `YC_SingleTextNode` | 1 / 0 | `STRING` |
| [YC text box combine](ports-03.md#node-27) | `YC_FiveTextCombineNode` | 6 / 0 | `STRING` |
| [YC Text Bracket Replace](ports-03.md#node-28) | `TextBracketReplace` | 4 / 1 | `STRING` |
| [YC Text Image Generator](ports-03.md#node-29) | `YCTextImageGenerator` | 17 / 0 | `IMAGE` · `MASK` |
| [YC text replace](ports-03.md#node-30) | `YC_textReplaceNode` | 1 / 6 | `STRING` |
