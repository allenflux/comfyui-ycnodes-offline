# YCNodes · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [AD Image Selector](#node-1) | `AdvancedImageSelector` | 3 / 10 | `IMAGE` · `INT` · `STRING` |
| [Image Batch Selector](#node-2) | `ImageBatchSelector` | 2 / 1 | `IMAGE` |
| [Image Blend MaskFit Cover](#node-3) | `ImageBlendMaskFitCover` | 10 / 1 | `IMAGE` |
| [Image Blend Resize](#node-4) | `ImageBlendResize` | 10 / 3 | `IMAGE` · `MASK` |
| [Image Save YC](#node-5) | `YC_Image_Save` | 9 / 2 | `IMAGE` · `STRING` |
| [Image Selector](#node-6) | `ImageSelector` | 0 / 21 | `IMAGE` |
| [Image Upscale Tiled](#node-7) | `ImageUpscaleTiled` | 5 / 0 | `IMAGE` |
| [Load Images From Folder YC](#node-8) | `LoadImagesFromFolder` | 3 / 7 | `IMAGE` · `STRING` |
| [YC Constrain Image](#node-9) | `YCConstrainImage` | 6 / 0 | `IMAGE` |
| [YC Image Accumulator](#node-10) | `YCImageAccumulator` | 2 / 8 | `IMAGE` · `MASK` |

<a name="node-1"></a>

### AD Image Selector

Workflow ID `AdvancedImageSelector` · Menu `YCNode/Image`

![AD Image Selector · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mode` | `COMBO` | Dropdown |
| Required | `seed` | `INT` | Integer |
| Required | `index` | `INT` | 0 to 9 |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `image2` | `IMAGE` | Image batch |
| Optional | `image3` | `IMAGE` | Image batch |
| Optional | `image4` | `IMAGE` | Image batch |
| Optional | `image5` | `IMAGE` | Image batch |
| Optional | `image6` | `IMAGE` | Image batch |
| Optional | `image7` | `IMAGE` | Image batch |
| Optional | `image8` | `IMAGE` | Image batch |
| Optional | `image9` | `IMAGE` | Image batch |
| Optional | `image10` | `IMAGE` | Image batch |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `selected_index` | `INT` | Integer |
| Output 3 | `info` | `STRING` | Text |

<a name="node-2"></a>

### Image Batch Selector

Workflow ID `ImageBatchSelector` · Menu `YCNode/Image`

![Image Batch Selector · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `names` | `STRING` | Text |
| Optional | `selected_name` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Image Blend MaskFit Cover

Workflow ID `ImageBlendMaskFitCover` · Menu `YCNode/Image`

![Image Blend MaskFit Cover · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background_image` | `IMAGE` | Image batch |
| Required | `layer_image` | `IMAGE` | Image batch |
| Required | `layer_mask` | `MASK` | Mask |
| Required | `blend_mode` | `COMBO` | Dropdown |
| Required | `rotation` | `FLOAT` | -180.0 to 180.0 |
| Required | `opacity` | `INT` | 0 to 100 |
| Required | `invert_mask` | `BOOLEAN` | Boolean |
| Required | `offset_x` | `INT` | -4096 to 4096 |
| Required | `offset_y` | `INT` | -4096 to 4096 |
| Required | `bbox_scale` | `FLOAT` | 0.1 to 4.0 |
| Optional | `layer_alpha_mask` | `MASK` | Mask |
| Output 1 | `image` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Image Blend Resize

Workflow ID `ImageBlendResize` · Menu `YCNode/Image`

![Image Blend Resize · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `background_image` | `IMAGE` | Image batch |
| Required | `layer_image` | `IMAGE` | Image batch |
| Required | `blend_mode` | `COMBO` | Dropdown |
| Required | `resize_mode` | `COMBO` | Dropdown |
| Required | `scale` | `FLOAT` | 1.0 to 400.0 |
| Required | `x_pos` | `FLOAT` | 0.0 to 100.0 |
| Required | `y_pos` | `FLOAT` | 0.0 to 100.0 |
| Required | `rotation` | `FLOAT` | -180.0 to 180.0 |
| Required | `opacity` | `INT` | 0 to 100 |
| Required | `invert_mask` | `BOOLEAN` | Boolean |
| Optional | `layer_mask` | `MASK` | Mask |
| Optional | `fixed_width` | `INT` | 1 to 4096 |
| Optional | `fixed_height` | `INT` | 1 to 4096 |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `mask` | `MASK` | Mask |

<a name="node-5"></a>

### Image Save YC

Workflow ID `YC_Image_Save` · Menu `YCNode/Image`

![Image Save YC · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `output_path` | `STRING` | Text |
| Required | `filename_prefix` | `STRING` | Text |
| Required | `filename_delimiter` | `STRING` | Text |
| Required | `filename_number_mode` | `COMBO` | Dropdown |
| Required | `filename_number_padding` | `INT` | 1 to 9 |
| Required | `filename_number_position` | `COMBO` | Dropdown |
| Required | `filename_number_strategy` | `COMBO` | Dropdown |
| Required | `extension` | `COMBO` | Dropdown |
| Optional | `caption` | `STRING` | Connected input |
| Optional | `caption_file_extension` | `STRING` | Text |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `filenames` | `STRING` | Text |

This node can serve as a workflow output.

<a name="node-6"></a>

### Image Selector

Workflow ID `ImageSelector` · Menu `YCNode/Image`

![Image Selector · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Optional | `selected_name` | `STRING` | Text |
| Optional | `image1` | `IMAGE` | Image batch |
| Optional | `name1` | `STRING` | Text |
| Optional | `image2` | `IMAGE` | Image batch |
| Optional | `name2` | `STRING` | Text |
| Optional | `image3` | `IMAGE` | Image batch |
| Optional | `name3` | `STRING` | Text |
| Optional | `image4` | `IMAGE` | Image batch |
| Optional | `name4` | `STRING` | Text |
| Optional | `image5` | `IMAGE` | Image batch |
| Optional | `name5` | `STRING` | Text |
| Optional | `image6` | `IMAGE` | Image batch |
| Optional | `name6` | `STRING` | Text |
| Optional | `image7` | `IMAGE` | Image batch |
| Optional | `name7` | `STRING` | Text |
| Optional | `image8` | `IMAGE` | Image batch |
| Optional | `name8` | `STRING` | Text |
| Optional | `image9` | `IMAGE` | Image batch |
| Optional | `name9` | `STRING` | Text |
| Optional | `image10` | `IMAGE` | Image batch |
| Optional | `name10` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Image Upscale Tiled

Workflow ID `ImageUpscaleTiled` · Menu `YCNode/Image`

![Image Upscale Tiled · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `model_name` | `COMBO` | Dropdown |
| Required | `rows` | `INT` | 1 to 8 |
| Required | `cols` | `INT` | 1 to 8 |
| Required | `overlap` | `FLOAT` | 0 to 0.5 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-8"></a>

### Load Images From Folder YC

Workflow ID `LoadImagesFromFolder` · Menu `YCNode/Image`

![Load Images From Folder YC · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path_type` | `COMBO` | Dropdown |
| Required | `mode` | `COMBO` | `single` / `incremental` / `random` / `batch` |
| Required | `seed` | `INT` | Integer |
| Optional | `image_index` | `INT` | 0 to 99999 |
| Optional | `folder_name` | `COMBO` | Dropdown |
| Optional | `custom_path` | `STRING` | Text |
| Optional | `label` | `STRING` | Text |
| Optional | `output_filename` | `COMBO` | Dropdown |
| Optional | `allow_RGBA` | `COMBO` | Dropdown |
| Optional | `image_pattern` | `STRING` | Text |
| Output 1 | `image` | `IMAGE` | Image batch |
| Output 2 | `filename` | `STRING` | Text |

<a name="node-9"></a>

### YC Constrain Image

Workflow ID `YCConstrainImage` · Menu `YCNode/Image`

![YC Constrain Image · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `max_width` | `INT` | 1 to 8192 |
| Required | `max_height` | `INT` | 1 to 8192 |
| Required | `min_width` | `INT` | 0 to 8192 |
| Required | `min_height` | `INT` | 0 to 8192 |
| Required | `crop_if_required` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | List |

<a name="node-10"></a>

### YC Image Accumulator

Workflow ID `YCImageAccumulator` · Menu `YCNode/Image`

![YC Image Accumulator · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `selected_index` | `INT` | -1 to 999 |
| Optional | `clear_gallery` | `BOOLEAN` | Boolean |
| Optional | `max_images` | `INT` | 1 to 100 |
| Optional | `update_position` | `INT` | -1 to 99 |
| Optional | `batch_start` | `INT` | -1 to 99 |
| Optional | `batch_end` | `INT` | -1 to 99 |
| Optional | `align_mode` | `COMBO` | Dropdown |
| Optional | `pad_color` | `STRING` | Text |
| Optional | `save_to_output` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `masks` | `MASK` | Mask |

This node can serve as a workflow output.

[Node index](nodes.md) · [Next](ports-02.md)
