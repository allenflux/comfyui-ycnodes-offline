# YCNodes · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [LoRA Selector (YC)](#node-11) | `YC Super Selector` | 2 / 11 | `*` |
| [Dynamic Threshold](#node-12) | `DynamicThreshold` | 1 / 0 | `FLOAT` |
| [Extract Number (YC)](#node-13) | `YC Extract Number` | 2 / 0 | `INT` |
| [Mask Condition Switch (YC)](#node-14) | `YC Mask Condition Switch` | 3 / 2 | `MASK` · `BOOLEAN` |
| [Seed List (YC)](#node-15) | `YC Seed List` | 5 / 0 | `INT` |
| [Text Condition Switch (YC)](#node-16) | `YC Text Condition Switch` | 3 / 2 | `IMAGE` · `BOOLEAN` |
| [Text Index Switch (YC)](#node-17) | `YC Text Index Switch` | 1 / 12 | `STRING` |
| [Universal Condition Gate (YC)](#node-18) | `YC Universal Gate` | 4 / 1 | `*` · `BOOLEAN` |
| [Mask Blur (YC)](#node-19) | `YCMaskBlur` | 3 / 0 | `MASK` |
| [MaskPreview\_YC](#node-20) | `MaskPreviewNode` | 1 / 0 | Output node |

<a name="node-11"></a>

### LoRA Selector (YC)

Workflow ID `YC Super Selector` · Menu `YCNode/LoRA`

![LoRA Selector (YC) · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `index` | `INT` | 0 to 9 |
| Optional | `cascade_input` | `*` | Connected input |
| Optional | `input0` | `*` | Connected input |
| Optional | `input1` | `*` | Connected input |
| Optional | `input2` | `*` | Connected input |
| Optional | `input3` | `*` | Connected input |
| Optional | `input4` | `*` | Connected input |
| Optional | `input5` | `*` | Connected input |
| Optional | `input6` | `*` | Connected input |
| Optional | `input7` | `*` | Connected input |
| Optional | `input8` | `*` | Connected input |
| Optional | `input9` | `*` | Connected input |
| Output 1 | `selected_lora` | `*` | Wildcard |

<a name="node-12"></a>

### Dynamic Threshold

Workflow ID `DynamicThreshold` · Menu `YCNode/Logic`

![Dynamic Threshold · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_value` | `INT` | 1 to 1000 |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-13"></a>

### Extract Number (YC)

Workflow ID `YC Extract Number` · Menu `YCNode/Logic`

![Extract Number (YC) · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `default_value` | `INT` | Integer |
| Output 1 | `number` | `INT` | Integer |

<a name="node-14"></a>

### Mask Condition Switch (YC)

Workflow ID `YC Mask Condition Switch` · Menu `YCNode/Logic`

![Mask Condition Switch (YC) · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_text` | `STRING` | Text |
| Required | `preset_text` | `STRING` | Text |
| Required | `case_sensitive` | `BOOLEAN` | Boolean |
| Optional | `mask_a` | `MASK` | Mask |
| Optional | `mask_b` | `MASK` | Mask |
| Output 1 | `mask` | `MASK` | Mask |
| Output 2 | `is_matched` | `BOOLEAN` | Boolean |

<a name="node-15"></a>

### Seed List (YC)

Workflow ID `YC Seed List` · Menu `YCNode/Logic`

![Seed List (YC) · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `min_num` | `INT` | Integer |
| Required | `max_num` | `INT` | Integer |
| Required | `method` | `COMBO` | `random` / `increment` / `decrement` |
| Required | `total` | `INT` | 1 to 100000 |
| Required | `seed` | `INT` | Integer |
| Output 1 | `seed` | `INT` | Integer |
| Output 2 | `total` | `INT` | Integer |

<a name="node-16"></a>

### Text Condition Switch (YC)

Workflow ID `YC Text Condition Switch` · Menu `YCNode/Logic`

![Text Condition Switch (YC) · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_text` | `STRING` | Text |
| Required | `preset_text` | `STRING` | Text |
| Required | `case_sensitive` | `BOOLEAN` | Boolean |
| Optional | `image_a` | `IMAGE` | Image batch |
| Optional | `image_b` | `IMAGE` | Image batch |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `is_matched` | `BOOLEAN` | Boolean |

<a name="node-17"></a>

### Text Index Switch (YC)

Workflow ID `YC Text Index Switch` · Menu `YCNode/Logic`

![Text Index Switch (YC) · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `index` | `INT` | 0 to 11 |
| Optional | `text0` | `STRING` | Connected input |
| Optional | `text1` | `STRING` | Connected input |
| Optional | `text2` | `STRING` | Connected input |
| Optional | `text3` | `STRING` | Connected input |
| Optional | `text4` | `STRING` | Connected input |
| Optional | `text5` | `STRING` | Connected input |
| Optional | `text6` | `STRING` | Connected input |
| Optional | `text7` | `STRING` | Connected input |
| Optional | `text8` | `STRING` | Connected input |
| Optional | `text9` | `STRING` | Connected input |
| Optional | `text10` | `STRING` | Connected input |
| Optional | `text11` | `STRING` | Connected input |
| Output 1 | `text` | `STRING` | Text |

<a name="node-18"></a>

### Universal Condition Gate (YC)

Workflow ID `YC Universal Gate` · Menu `YCNode/Logic`

![Universal Condition Gate (YC) · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_text` | `STRING` | Text |
| Required | `preset_text` | `STRING` | Text |
| Required | `case_sensitive` | `BOOLEAN` | Boolean |
| Required | `invert` | `BOOLEAN` | Boolean |
| Optional | `input` | `*` | Wildcard |
| Output 1 | `output` | `*` | Wildcard |
| Output 2 | `is_matched` | `BOOLEAN` | Boolean |

<a name="node-19"></a>

### Mask Blur (YC)

Workflow ID `YCMaskBlur` · Menu `YCNode/Mask`

![Mask Blur (YC) · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `amount` | `INT` | 0 to 256 |
| Required | `device` | `COMBO` | `auto` / `cpu` / `gpu` |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-20"></a>

### MaskPreview\_YC

Workflow ID `MaskPreviewNode` · Menu `YCNode/Mask`

![MaskPreview_YC · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |

This node can serve as a workflow output.

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
