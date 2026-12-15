# YCNodes · Node reference

[Node index](nodes.md) · [Previous](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `MaskBatchComposite` · Menu `YCNode/Mask/Batch`

![Mask Batch Composite · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks_1` | `MASK` | Mask |
| Required | `masks_2` | `MASK` | Mask |
| Output 1 | `combined_masks` | `MASK` | Mask |

<a name="node-22"></a>

### Mask Batch Copy

Workflow ID `MaskBatchCopy` · Menu `YCNode/Mask/Batch`

![Mask Batch Copy · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Output 1 | `masks_1` | `MASK` | Mask |
| Output 2 | `masks_2` | `MASK` | Mask |

<a name="node-23"></a>

### Mask From Batch

Workflow ID `MaskFromBatch` · Menu `YCNode/Mask/Batch`

![Mask From Batch · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `batch_index` | `INT` | 0 to 63 |
| Required | `length` | `INT` | 1 to 64 |
| Output 1 | `selected_masks` | `MASK` | Mask |

<a name="node-24"></a>

### Mask Repeat Batch

Workflow ID `MaskRepeatBatch` · Menu `YCNode/Mask/Batch`

![Mask Repeat Batch · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `masks` | `MASK` | Mask |
| Required | `amount` | `INT` | 1 to 64 |
| Output 1 | `repeated_masks` | `MASK` | Mask |

<a name="node-25"></a>

### text keyword

Workflow ID `TextKeyword` · Menu `YCNode/Text`

![text keyword · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `keyword` | `STRING` | Text |
| Required | `mode` | `COMBO` | `before` / `after` |
| Required | `case_sensitive` | `BOOLEAN` | Boolean |
| Output 1 | `processed_text` | `STRING` | Text |

<a name="node-26"></a>

### YC text box

Workflow ID `YC_SingleTextNode` · Menu `YCNode/Text`

![YC text box · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `text` | `STRING` | Text |

<a name="node-27"></a>

### YC text box combine

Workflow ID `YC_FiveTextCombineNode` · Menu `YCNode/Text`

![YC text box combine · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text1` | `STRING` | Text |
| Required | `text2` | `STRING` | Text |
| Required | `text3` | `STRING` | Text |
| Required | `text4` | `STRING` | Text |
| Required | `text5` | `STRING` | Text |
| Required | `separator` | `STRING` | Text |
| Output 1 | `text1_out` | `STRING` | Text |
| Output 2 | `text2_out` | `STRING` | Text |
| Output 3 | `text3_out` | `STRING` | Text |
| Output 4 | `text4_out` | `STRING` | Text |
| Output 5 | `text5_out` | `STRING` | Text |
| Output 6 | `combined_text` | `STRING` | Text |

<a name="node-28"></a>

### YC Text Bracket Replace

Workflow ID `TextBracketReplace` · Menu `YCNode/Text`

![YC Text Bracket Replace · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `start_char` | `STRING` | Text |
| Required | `end_char` | `STRING` | Text |
| Required | `replace_with` | `STRING` | Text |
| Optional | `use_regex` | `BOOLEAN` | Boolean |
| Output 1 | `text` | `STRING` | Text |

<a name="node-29"></a>

### YC Text Image Generator

Workflow ID `YCTextImageGenerator` · Menu `YCNode/Text`

![YC Text Image Generator · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Required | `canvas_width` | `INT` | 64 to 4096 |
| Required | `canvas_height` | `INT` | 64 to 4096 |
| Required | `font_size` | `INT` | 8 to 500 |
| Required | `orientation` | `COMBO` | Dropdown |
| Required | `alignment` | `COMBO` | `left` / `center` / `right` |
| Required | `vertical_alignment` | `COMBO` | Dropdown |
| Required | `x_position` | `INT` | -4096 to 4096 |
| Required | `y_position` | `INT` | -4096 to 4096 |
| Required | `background_color` | `COLOR` | — |
| Required | `text_color` | `COLOR` | — |
| Required | `background_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `text_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `font` | `COMBO` | Dropdown |
| Required | `letter_spacing` | `FLOAT` | -0.5 to 2.0 |
| Required | `word_spacing` | `FLOAT` | 0.5 to 5.0 |
| Required | `line_spacing` | `FLOAT` | 0.5 to 3.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-30"></a>

### YC text replace

Workflow ID `YC_textReplaceNode` · Menu `YCNode/Text`

![YC text replace · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `prompt` | `STRING` | Connected input |
| Optional | `find1` | `STRING` | Text |
| Optional | `replace1` | `STRING` | Text |
| Optional | `find2` | `STRING` | Text |
| Optional | `replace2` | `STRING` | Text |
| Optional | `find3` | `STRING` | Text |
| Optional | `replace3` | `STRING` | Text |
| Output 1 | `prompt` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-02.md)
