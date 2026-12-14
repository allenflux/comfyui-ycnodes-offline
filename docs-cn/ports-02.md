# YCNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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
| [MaskPreview\_YC](#node-20) | `MaskPreviewNode` | 1 / 0 | 执行终点 |

<a name="node-11"></a>

### LoRA Selector (YC)

工作流标识 `YC Super Selector`　·　菜单 `YCNode/LoRA`

![LoRA Selector (YC) · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `index` | `INT` | 0 ～ 9 |
| 可选 | `cascade_input` | `*` | 接线输入 |
| 可选 | `input0` | `*` | 接线输入 |
| 可选 | `input1` | `*` | 接线输入 |
| 可选 | `input2` | `*` | 接线输入 |
| 可选 | `input3` | `*` | 接线输入 |
| 可选 | `input4` | `*` | 接线输入 |
| 可选 | `input5` | `*` | 接线输入 |
| 可选 | `input6` | `*` | 接线输入 |
| 可选 | `input7` | `*` | 接线输入 |
| 可选 | `input8` | `*` | 接线输入 |
| 可选 | `input9` | `*` | 接线输入 |
| 输出 1 | `selected_lora` | `*` | 通配类型 |

<a name="node-12"></a>

### Dynamic Threshold

工作流标识 `DynamicThreshold`　·　菜单 `YCNode/Logic`

![Dynamic Threshold · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_value` | `INT` | 1 ～ 1000 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Extract Number (YC)

工作流标识 `YC Extract Number`　·　菜单 `YCNode/Logic`

![Extract Number (YC) · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `default_value` | `INT` | 整数 |
| 输出 1 | `number` | `INT` | 整数 |

<a name="node-14"></a>

### Mask Condition Switch (YC)

工作流标识 `YC Mask Condition Switch`　·　菜单 `YCNode/Logic`

![Mask Condition Switch (YC) · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_text` | `STRING` | 文本 |
| 必填 | `preset_text` | `STRING` | 文本 |
| 必填 | `case_sensitive` | `BOOLEAN` | 布尔值 |
| 可选 | `mask_a` | `MASK` | 遮罩 |
| 可选 | `mask_b` | `MASK` | 遮罩 |
| 输出 1 | `mask` | `MASK` | 遮罩 |
| 输出 2 | `is_matched` | `BOOLEAN` | 布尔值 |

<a name="node-15"></a>

### Seed List (YC)

工作流标识 `YC Seed List`　·　菜单 `YCNode/Logic`

![Seed List (YC) · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `min_num` | `INT` | 整数 |
| 必填 | `max_num` | `INT` | 整数 |
| 必填 | `method` | `COMBO` | `random` / `increment` / `decrement` |
| 必填 | `total` | `INT` | 1 ～ 100000 |
| 必填 | `seed` | `INT` | 整数 |
| 输出 1 | `seed` | `INT` | 整数 |
| 输出 2 | `total` | `INT` | 整数 |

<a name="node-16"></a>

### Text Condition Switch (YC)

工作流标识 `YC Text Condition Switch`　·　菜单 `YCNode/Logic`

![Text Condition Switch (YC) · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_text` | `STRING` | 文本 |
| 必填 | `preset_text` | `STRING` | 文本 |
| 必填 | `case_sensitive` | `BOOLEAN` | 布尔值 |
| 可选 | `image_a` | `IMAGE` | 图像批次 |
| 可选 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `is_matched` | `BOOLEAN` | 布尔值 |

<a name="node-17"></a>

### Text Index Switch (YC)

工作流标识 `YC Text Index Switch`　·　菜单 `YCNode/Logic`

![Text Index Switch (YC) · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `index` | `INT` | 0 ～ 11 |
| 可选 | `text0` | `STRING` | 接线输入 |
| 可选 | `text1` | `STRING` | 接线输入 |
| 可选 | `text2` | `STRING` | 接线输入 |
| 可选 | `text3` | `STRING` | 接线输入 |
| 可选 | `text4` | `STRING` | 接线输入 |
| 可选 | `text5` | `STRING` | 接线输入 |
| 可选 | `text6` | `STRING` | 接线输入 |
| 可选 | `text7` | `STRING` | 接线输入 |
| 可选 | `text8` | `STRING` | 接线输入 |
| 可选 | `text9` | `STRING` | 接线输入 |
| 可选 | `text10` | `STRING` | 接线输入 |
| 可选 | `text11` | `STRING` | 接线输入 |
| 输出 1 | `text` | `STRING` | 文本 |

<a name="node-18"></a>

### Universal Condition Gate (YC)

工作流标识 `YC Universal Gate`　·　菜单 `YCNode/Logic`

![Universal Condition Gate (YC) · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_text` | `STRING` | 文本 |
| 必填 | `preset_text` | `STRING` | 文本 |
| 必填 | `case_sensitive` | `BOOLEAN` | 布尔值 |
| 必填 | `invert` | `BOOLEAN` | 布尔值 |
| 可选 | `input` | `*` | 通配类型 |
| 输出 1 | `output` | `*` | 通配类型 |
| 输出 2 | `is_matched` | `BOOLEAN` | 布尔值 |

<a name="node-19"></a>

### Mask Blur (YC)

工作流标识 `YCMaskBlur`　·　菜单 `YCNode/Mask`

![Mask Blur (YC) · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `amount` | `INT` | 0 ～ 256 |
| 必填 | `device` | `COMBO` | `auto` / `cpu` / `gpu` |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-20"></a>

### MaskPreview\_YC

工作流标识 `MaskPreviewNode`　·　菜单 `YCNode/Mask`

![MaskPreview_YC · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
