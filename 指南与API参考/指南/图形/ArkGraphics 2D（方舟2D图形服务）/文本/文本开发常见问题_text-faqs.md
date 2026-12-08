# 文本开发常见问题

## 如何对找不到字形的字符进行显示优化

目前对于找不到字形的字符默认显示为空白，可能让用户感到困惑。

系统提供开关，开启后，未找到字形的字符会显示为豆腐块。

* 在ArkTS环境中，可以使用setTextUndefinedGlyphDisplay接口开启开关，找不到字形的字符会强制显示为豆腐块。

  ```ts
  import { text } from "@kit.ArkGraphics2D";

  text.setTextUndefinedGlyphDisplay(text.TextUndefinedGlyphDisplay.USE_TOFU);
  ```

* 在C/C++环境中，可以使用OH_Drawing_SetTextUndefinedGlyphDisplay接口开启开关，找不到字形的字符会强制显示为豆腐块。

  ```c
  #include "drawing/drawing_text_global.h"

  OH_Drawing_SetTextUndefinedGlyphDisplay(TEXT_NO_GLYPH_USE_TOFU);
  ```

上述两个接口控制同一个开关，使用其一即可。

以"\uffffHello World\uffff"文本为例，其中\uffff表示一个找不到字形的字符。

对比效果如下：

|是否开启显示优化|示意效果|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|未开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/61gJtxAaRh2S_DHn65QBgg/zh-cn_image_0000002829707775.png?HW-CC-KV=V1&HW-CC-Date=20261208T060750Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9AECF990B6C2E6CDF3BB0EF7E5BF1DD4B196A7CEA44A654CD3E5FE300270084)|
|开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/mB92VnHkTH6SyPdnDMecyw/zh-cn_image_0000002829747719.png?HW-CC-KV=V1&HW-CC-Date=20261208T060750Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2C1B05B67AA09B8F9183B802EFF88AECDE0F097DC9BE3067356DD560E30A056)|

