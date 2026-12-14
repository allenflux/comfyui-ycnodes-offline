# ComfyUI-YCNodes · 接线图册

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

```mermaid
flowchart LR
    N["LoRA Selector (YC)"]
    A["mode · COMBO<br/>index · INT"] -->|必填| N
    B["cascade_input · *<br/>input0 · *<br/>input1 · *<br/>input2 · *<br/>另有 7 项"] -->|可选| N
    N -->|输出| Z["selected_lora · *"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Dynamic Threshold"]
    A["input_value · INT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_value` | `INT` | 1 ～ 1000 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Extract Number (YC)

工作流标识 `YC Extract Number`　·　菜单 `YCNode/Logic`

```mermaid
flowchart LR
    N["Extract Number (YC)"]
    A["text · STRING<br/>default_value · INT"] -->|必填| N
    N -->|输出| Z["number · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `default_value` | `INT` | 整数 |
| 输出 1 | `number` | `INT` | 整数 |

<a name="node-14"></a>

### Mask Condition Switch (YC)

工作流标识 `YC Mask Condition Switch`　·　菜单 `YCNode/Logic`

```mermaid
flowchart LR
    N["Mask Condition Switch (YC)"]
    A["input_text · STRING<br/>preset_text · STRING<br/>case_sensitive · BOOLEAN"] -->|必填| N
    B["mask_a · MASK<br/>mask_b · MASK"] -->|可选| N
    N -->|输出| Z["mask · MASK<br/>is_matched · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Seed List (YC)"]
    A["min_num · INT<br/>max_num · INT<br/>method · COMBO<br/>total · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["seed · INT<br/>total · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Text Condition Switch (YC)"]
    A["input_text · STRING<br/>preset_text · STRING<br/>case_sensitive · BOOLEAN"] -->|必填| N
    B["image_a · IMAGE<br/>image_b · IMAGE"] -->|可选| N
    N -->|输出| Z["image · IMAGE<br/>is_matched · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Text Index Switch (YC)"]
    A["index · INT"] -->|必填| N
    B["text0 · STRING<br/>text1 · STRING<br/>text2 · STRING<br/>text3 · STRING<br/>另有 8 项"] -->|可选| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Universal Condition Gate (YC)"]
    A["input_text · STRING<br/>preset_text · STRING<br/>case_sensitive · BOOLEAN<br/>invert · BOOLEAN"] -->|必填| N
    B["input · *"] -->|可选| N
    N -->|输出| Z["output · *<br/>is_matched · BOOLEAN"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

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

```mermaid
flowchart LR
    N["Mask Blur (YC)"]
    A["mask · MASK<br/>amount · INT<br/>device · COMBO"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `amount` | `INT` | 0 ～ 256 |
| 必填 | `device` | `COMBO` | `auto` / `cpu` / `gpu` |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-20"></a>

### MaskPreview\_YC

工作流标识 `MaskPreviewNode`　·　菜单 `YCNode/Mask`

```mermaid
flowchart LR
    N["MaskPreview_YC"]
    A["mask · MASK"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
