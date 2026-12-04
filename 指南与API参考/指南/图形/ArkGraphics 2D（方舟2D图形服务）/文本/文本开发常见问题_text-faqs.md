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
|未开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/c32TWzl_QLGTqtuBJjRLgQ/zh-cn_image_0000002826632371.png?HW-CC-KV=V1&HW-CC-Date=20261130T072725Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBCC5839AE2FE5DE4997D0372E01868775B38D43F1DFF49C4CEED32C78B1E7EC)|
|开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Mtr5F3uHR1qdZyq1D_CEkg/zh-cn_image_0000002826512431.png?HW-CC-KV=V1&HW-CC-Date=20261130T072725Z&HW-CC-Expire=31536000000&HW-CC-Sign=5830BBE116CE5A2E7079890F4151D01273B3CA8DAF54C93D2151F2CC0296A953)|

