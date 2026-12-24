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
|未开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/B_3NjdMiRMGyeYz14J-JnQ/zh-cn_image_0000002840625665.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=F912007FD29323CBAEE71FBE077AA3FB2B7C014C7336FFD280CE23A9B6F31F5D)|
|开启|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/sy9eMVWNQfOKit5eCrAVEg/zh-cn_image_0000002812585808.png?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=16C3CC807CB966EA0D11454687D172CBD983D2FA147720B8148D9815DF4A404B)|

