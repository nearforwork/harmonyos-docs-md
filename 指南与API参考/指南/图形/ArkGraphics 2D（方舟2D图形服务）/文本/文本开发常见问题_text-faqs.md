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
|未开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rntKn7lVSWKBWLBYlysN4w/zh-cn_image_0000002810364664.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBBCF28B6EF458B0ECAB3E2744FAA3FFE1B89B62B004A2A6524CEFD70AE656C0)|
|开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/D5yzi8ACQcuoH0ysokmHAQ/zh-cn_image_0000002838524561.png?HW-CC-KV=V1&HW-CC-Date=20261217T121127Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA070BE75C988D7438AF71BFFA995EE049582F4A57C8A77823D249B2ED9BC99)|

