# ComfyUI-YCNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Mask Batch Composite](#node-21) | `MaskBatchComposite` | 2 / 0 | `MASK` |
| [Mask Batch Copy](#node-22) | `MaskBatchCopy` | 1 / 0 | `MASK` |
| [Mask From Batch](#node-23) | `MaskFromBatch` | 3 / 0 | `MASK` |
| [Mask Repeat Batch](#node-24) | `MaskRepeatBatch` | 2 / 0 | `MASK` |
| [text keyword](#node-25) | `TextKeyword` | 4 / 0 | `STRING` |
| [YC text box](#node-26) | `YC_SingleTextNode` | 1 / 0 | `STRING` |
| [YC text box combine](#node-27) | `YC_FiveTextCombineNode` | 6 / 0 | `STRING` |
| [YC Text Bracket Replace](#node-28) | `TextBracketReplace` | 4 / 1 | `STRING` |
| [YC Text Image Generator](#node-29) | `YCTextImageGenerator` | 17 / 0 | `IMAGE` · `MASK` |
| [YC text replace](#node-30) | `YC_textReplaceNode` | 1 / 6 | `STRING` |

<a name="node-21"></a>

### Mask Batch Composite

工作流标识 `MaskBatchComposite`　·　菜单 `YCNode/Mask/Batch`

```mermaid
flowchart LR
    N["Mask Batch Composite"]
    A["masks_1 · MASK<br/>masks_2 · MASK"] -->|必填| N
    N -->|输出| Z["combined_masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks_1` | `MASK` | 遮罩 |
| 必填 | `masks_2` | `MASK` | 遮罩 |
| 输出 1 | `combined_masks` | `MASK` | 遮罩 |

<a name="node-22"></a>

### Mask Batch Copy

工作流标识 `MaskBatchCopy`　·　菜单 `YCNode/Mask/Batch`

```mermaid
flowchart LR
    N["Mask Batch Copy"]
    A["masks · MASK"] -->|必填| N
    N -->|输出| Z["masks_1 · MASK<br/>masks_2 · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 输出 1 | `masks_1` | `MASK` | 遮罩 |
| 输出 2 | `masks_2` | `MASK` | 遮罩 |

<a name="node-23"></a>

### Mask From Batch

工作流标识 `MaskFromBatch`　·　菜单 `YCNode/Mask/Batch`

```mermaid
flowchart LR
    N["Mask From Batch"]
    A["masks · MASK<br/>batch_index · INT<br/>length · INT"] -->|必填| N
    N -->|输出| Z["selected_masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `batch_index` | `INT` | 0 ～ 63 |
| 必填 | `length` | `INT` | 1 ～ 64 |
| 输出 1 | `selected_masks` | `MASK` | 遮罩 |

<a name="node-24"></a>

### Mask Repeat Batch

工作流标识 `MaskRepeatBatch`　·　菜单 `YCNode/Mask/Batch`

```mermaid
flowchart LR
    N["Mask Repeat Batch"]
    A["masks · MASK<br/>amount · INT"] -->|必填| N
    N -->|输出| Z["repeated_masks · MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `masks` | `MASK` | 遮罩 |
| 必填 | `amount` | `INT` | 1 ～ 64 |
| 输出 1 | `repeated_masks` | `MASK` | 遮罩 |

<a name="node-25"></a>

### text keyword

工作流标识 `TextKeyword`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["text keyword"]
    A["text · STRING<br/>keyword · STRING<br/>mode · COMBO<br/>case_sensitive · BOOLEAN"] -->|必填| N
    N -->|输出| Z["processed_text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `keyword` | `STRING` | 文本 |
| 必填 | `mode` | `COMBO` | `before` / `after` |
| 必填 | `case_sensitive` | `BOOLEAN` | 布尔值 |
| 输出 1 | `processed_text` | `STRING` | 文本 |

<a name="node-26"></a>

### YC text box

工作流标识 `YC_SingleTextNode`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["YC text box"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `text` | `STRING` | 文本 |

<a name="node-27"></a>

### YC text box combine

工作流标识 `YC_FiveTextCombineNode`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["YC text box combine"]
    A["text1 · STRING<br/>text2 · STRING<br/>text3 · STRING<br/>text4 · STRING<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["text1_out · STRING<br/>text2_out · STRING<br/>text3_out · STRING<br/>text4_out · STRING<br/>另有 2 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text1` | `STRING` | 文本 |
| 必填 | `text2` | `STRING` | 文本 |
| 必填 | `text3` | `STRING` | 文本 |
| 必填 | `text4` | `STRING` | 文本 |
| 必填 | `text5` | `STRING` | 文本 |
| 必填 | `separator` | `STRING` | 文本 |
| 输出 1 | `text1_out` | `STRING` | 文本 |
| 输出 2 | `text2_out` | `STRING` | 文本 |
| 输出 3 | `text3_out` | `STRING` | 文本 |
| 输出 4 | `text4_out` | `STRING` | 文本 |
| 输出 5 | `text5_out` | `STRING` | 文本 |
| 输出 6 | `combined_text` | `STRING` | 文本 |

<a name="node-28"></a>

### YC Text Bracket Replace

工作流标识 `TextBracketReplace`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["YC Text Bracket Replace"]
    A["text · STRING<br/>start_char · STRING<br/>end_char · STRING<br/>replace_with · STRING"] -->|必填| N
    B["use_regex · BOOLEAN"] -->|可选| N
    N -->|输出| Z["text · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `start_char` | `STRING` | 文本 |
| 必填 | `end_char` | `STRING` | 文本 |
| 必填 | `replace_with` | `STRING` | 文本 |
| 可选 | `use_regex` | `BOOLEAN` | 布尔值 |
| 输出 1 | `text` | `STRING` | 文本 |

<a name="node-29"></a>

### YC Text Image Generator

工作流标识 `YCTextImageGenerator`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["YC Text Image Generator"]
    A["text · STRING<br/>canvas_width · INT<br/>canvas_height · INT<br/>font_size · INT<br/>另有 13 项"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 必填 | `canvas_width` | `INT` | 64 ～ 4096 |
| 必填 | `canvas_height` | `INT` | 64 ～ 4096 |
| 必填 | `font_size` | `INT` | 8 ～ 500 |
| 必填 | `orientation` | `COMBO` | 下拉选项 |
| 必填 | `alignment` | `COMBO` | `left` / `center` / `right` |
| 必填 | `vertical_alignment` | `COMBO` | 下拉选项 |
| 必填 | `x_position` | `INT` | -4096 ～ 4096 |
| 必填 | `y_position` | `INT` | -4096 ～ 4096 |
| 必填 | `background_color` | `COLOR` | — |
| 必填 | `text_color` | `COLOR` | — |
| 必填 | `background_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `text_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `font` | `COMBO` | 下拉选项 |
| 必填 | `letter_spacing` | `FLOAT` | -0.5 ～ 2.0 |
| 必填 | `word_spacing` | `FLOAT` | 0.5 ～ 5.0 |
| 必填 | `line_spacing` | `FLOAT` | 0.5 ～ 3.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-30"></a>

### YC text replace

工作流标识 `YC_textReplaceNode`　·　菜单 `YCNode/Text`

```mermaid
flowchart LR
    N["YC text replace"]
    A["prompt · STRING"] -->|必填| N
    B["find1 · STRING<br/>replace1 · STRING<br/>find2 · STRING<br/>replace2 · STRING<br/>另有 2 项"] -->|可选| N
    N -->|输出| Z["prompt · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `prompt` | `STRING` | 接线输入 |
| 可选 | `find1` | `STRING` | 文本 |
| 可选 | `replace1` | `STRING` | 文本 |
| 可选 | `find2` | `STRING` | 文本 |
| 可选 | `replace2` | `STRING` | 文本 |
| 可选 | `find3` | `STRING` | 文本 |
| 可选 | `replace3` | `STRING` | 文本 |
| 输出 1 | `prompt` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)
