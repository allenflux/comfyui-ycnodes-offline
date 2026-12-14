# YCNodes · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `AdvancedImageSelector`　·　菜单 `YCNode/Image`

![AD Image Selector · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mode` | `COMBO` | 下拉选项 |
| 必填 | `seed` | `INT` | 整数 |
| 必填 | `index` | `INT` | 0 ～ 9 |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `image3` | `IMAGE` | 图像批次 |
| 可选 | `image4` | `IMAGE` | 图像批次 |
| 可选 | `image5` | `IMAGE` | 图像批次 |
| 可选 | `image6` | `IMAGE` | 图像批次 |
| 可选 | `image7` | `IMAGE` | 图像批次 |
| 可选 | `image8` | `IMAGE` | 图像批次 |
| 可选 | `image9` | `IMAGE` | 图像批次 |
| 可选 | `image10` | `IMAGE` | 图像批次 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `selected_index` | `INT` | 整数 |
| 输出 3 | `info` | `STRING` | 文本 |

<a name="node-2"></a>

### Image Batch Selector

工作流标识 `ImageBatchSelector`　·　菜单 `YCNode/Image`

![Image Batch Selector · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `names` | `STRING` | 文本 |
| 可选 | `selected_name` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Image Blend MaskFit Cover

工作流标识 `ImageBlendMaskFitCover`　·　菜单 `YCNode/Image`

![Image Blend MaskFit Cover · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background_image` | `IMAGE` | 图像批次 |
| 必填 | `layer_image` | `IMAGE` | 图像批次 |
| 必填 | `layer_mask` | `MASK` | 遮罩 |
| 必填 | `blend_mode` | `COMBO` | 下拉选项 |
| 必填 | `rotation` | `FLOAT` | -180.0 ～ 180.0 |
| 必填 | `opacity` | `INT` | 0 ～ 100 |
| 必填 | `invert_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `offset_x` | `INT` | -4096 ～ 4096 |
| 必填 | `offset_y` | `INT` | -4096 ～ 4096 |
| 必填 | `bbox_scale` | `FLOAT` | 0.1 ～ 4.0 |
| 可选 | `layer_alpha_mask` | `MASK` | 遮罩 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Image Blend Resize

工作流标识 `ImageBlendResize`　·　菜单 `YCNode/Image`

![Image Blend Resize · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `background_image` | `IMAGE` | 图像批次 |
| 必填 | `layer_image` | `IMAGE` | 图像批次 |
| 必填 | `blend_mode` | `COMBO` | 下拉选项 |
| 必填 | `resize_mode` | `COMBO` | 下拉选项 |
| 必填 | `scale` | `FLOAT` | 1.0 ～ 400.0 |
| 必填 | `x_pos` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `y_pos` | `FLOAT` | 0.0 ～ 100.0 |
| 必填 | `rotation` | `FLOAT` | -180.0 ～ 180.0 |
| 必填 | `opacity` | `INT` | 0 ～ 100 |
| 必填 | `invert_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `layer_mask` | `MASK` | 遮罩 |
| 可选 | `fixed_width` | `INT` | 1 ～ 4096 |
| 可选 | `fixed_height` | `INT` | 1 ～ 4096 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `mask` | `MASK` | 遮罩 |

<a name="node-5"></a>

### Image Save YC

工作流标识 `YC_Image_Save`　·　菜单 `YCNode/Image`

![Image Save YC · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `output_path` | `STRING` | 文本 |
| 必填 | `filename_prefix` | `STRING` | 文本 |
| 必填 | `filename_delimiter` | `STRING` | 文本 |
| 必填 | `filename_number_mode` | `COMBO` | 下拉选项 |
| 必填 | `filename_number_padding` | `INT` | 1 ～ 9 |
| 必填 | `filename_number_position` | `COMBO` | 下拉选项 |
| 必填 | `filename_number_strategy` | `COMBO` | 下拉选项 |
| 必填 | `extension` | `COMBO` | 下拉选项 |
| 可选 | `caption` | `STRING` | 接线输入 |
| 可选 | `caption_file_extension` | `STRING` | 文本 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `filenames` | `STRING` | 文本 |

可作为工作流执行终点。

<a name="node-6"></a>

### Image Selector

工作流标识 `ImageSelector`　·　菜单 `YCNode/Image`

![Image Selector · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 可选 | `selected_name` | `STRING` | 文本 |
| 可选 | `image1` | `IMAGE` | 图像批次 |
| 可选 | `name1` | `STRING` | 文本 |
| 可选 | `image2` | `IMAGE` | 图像批次 |
| 可选 | `name2` | `STRING` | 文本 |
| 可选 | `image3` | `IMAGE` | 图像批次 |
| 可选 | `name3` | `STRING` | 文本 |
| 可选 | `image4` | `IMAGE` | 图像批次 |
| 可选 | `name4` | `STRING` | 文本 |
| 可选 | `image5` | `IMAGE` | 图像批次 |
| 可选 | `name5` | `STRING` | 文本 |
| 可选 | `image6` | `IMAGE` | 图像批次 |
| 可选 | `name6` | `STRING` | 文本 |
| 可选 | `image7` | `IMAGE` | 图像批次 |
| 可选 | `name7` | `STRING` | 文本 |
| 可选 | `image8` | `IMAGE` | 图像批次 |
| 可选 | `name8` | `STRING` | 文本 |
| 可选 | `image9` | `IMAGE` | 图像批次 |
| 可选 | `name9` | `STRING` | 文本 |
| 可选 | `image10` | `IMAGE` | 图像批次 |
| 可选 | `name10` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Image Upscale Tiled

工作流标识 `ImageUpscaleTiled`　·　菜单 `YCNode/Image`

![Image Upscale Tiled · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 必填 | `rows` | `INT` | 1 ～ 8 |
| 必填 | `cols` | `INT` | 1 ～ 8 |
| 必填 | `overlap` | `FLOAT` | 0 ～ 0.5 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-8"></a>

### Load Images From Folder YC

工作流标识 `LoadImagesFromFolder`　·　菜单 `YCNode/Image`

![Load Images From Folder YC · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path_type` | `COMBO` | 下拉选项 |
| 必填 | `mode` | `COMBO` | `single` / `incremental` / `random` / `batch` |
| 必填 | `seed` | `INT` | 整数 |
| 可选 | `image_index` | `INT` | 0 ～ 99999 |
| 可选 | `folder_name` | `COMBO` | 下拉选项 |
| 可选 | `custom_path` | `STRING` | 文本 |
| 可选 | `label` | `STRING` | 文本 |
| 可选 | `output_filename` | `COMBO` | 下拉选项 |
| 可选 | `allow_RGBA` | `COMBO` | 下拉选项 |
| 可选 | `image_pattern` | `STRING` | 文本 |
| 输出 1 | `image` | `IMAGE` | 图像批次 |
| 输出 2 | `filename` | `STRING` | 文本 |

<a name="node-9"></a>

### YC Constrain Image

工作流标识 `YCConstrainImage`　·　菜单 `YCNode/Image`

![YC Constrain Image · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `max_width` | `INT` | 1 ～ 8192 |
| 必填 | `max_height` | `INT` | 1 ～ 8192 |
| 必填 | `min_width` | `INT` | 0 ～ 8192 |
| 必填 | `min_height` | `INT` | 0 ～ 8192 |
| 必填 | `crop_if_required` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 列表 |

<a name="node-10"></a>

### YC Image Accumulator

工作流标识 `YCImageAccumulator`　·　菜单 `YCNode/Image`

![YC Image Accumulator · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `selected_index` | `INT` | -1 ～ 999 |
| 可选 | `clear_gallery` | `BOOLEAN` | 布尔值 |
| 可选 | `max_images` | `INT` | 1 ～ 100 |
| 可选 | `update_position` | `INT` | -1 ～ 99 |
| 可选 | `batch_start` | `INT` | -1 ～ 99 |
| 可选 | `batch_end` | `INT` | -1 ～ 99 |
| 可选 | `align_mode` | `COMBO` | 下拉选项 |
| 可选 | `pad_color` | `STRING` | 文本 |
| 可选 | `save_to_output` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `masks` | `MASK` | 遮罩 |

可作为工作流执行终点。

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
