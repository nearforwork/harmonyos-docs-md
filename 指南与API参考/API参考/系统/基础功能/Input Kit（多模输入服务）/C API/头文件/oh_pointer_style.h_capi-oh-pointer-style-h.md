# oh_pointer_style.h

> phone 22+ | 2in1 22+ | tablet 22+ | tv 22+ | car 26.0.1+ | wearable 22+

## 概述

> phone | 2in1 | tablet | tv | car | wearable

鼠标光标的样式。

**引用文件：** <multimodalinput/oh_pointer_style.h>

**库：** libohinput.so

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**相关模块：** [input](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-input)

## 汇总

> phone | 2in1 | tablet | tv | car | wearable

### 枚举

> phone | 2in1 | tablet | tv | car | wearable

|名称|typedef关键字|描述|
|:----------------------------------------|:-----------------|:------|
|[Input_PointerStyle](#input_pointerstyle)|Input_PointerStyle|鼠标光标样式。|

## 枚举类型说明

> phone | 2in1 | tablet | tv | car | wearable

### Input_PointerStyle

> phone 22+ | 2in1 22+ | tablet 22+ | tv 22+ | car 26.0.1+ | wearable 22+

```c
enum Input_PointerStyle
```

**描述**

鼠标光标样式。

**起始版本：** 22

|枚举项|描述|图示|
|:------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/_cXTQp-yRLGEM7k2RTTsvQ/zh-cn_image_0000002838526591.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=8345C17FCCCAC6210DB77EA544B6FDB5D7C877811566844D9B3244B1964BB534)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/bOp7GpL1QB2efDhT06hFAA/zh-cn_image_0000002810526688.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=17DD8E82DA28BCFE84F1092EFC845E142535C5F59273F0527B77BADF76FFA92F)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/P-AVSwJjRQS7hVWnL6O9Tg/zh-cn_image_0000002838486621.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E30E3EDCB8E29E28024565E29A058CFEBADB269CF1108F770CFB0F45CFCD25B)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/_lmCab-lQDGjEZ7H0bsLow/zh-cn_image_0000002810366694.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=97C52ABA37EDB36E570B147FB15BB9C6CAA42CA56A716927D58059A15945D47A)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/iuQ_jzF6T-GI6SCJv0XbQQ/zh-cn_image_0000002838526593.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=09B7B0635BB3284757B645F5407E5A3A8CA62137F628B1FAF9A3404890866EBF)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/CR6dg5PxSxCTiGdrsVq1fA/zh-cn_image_0000002810526690.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DAA990D3F0C3415DE670C80102764C338C9E4C6714EE6D17527A09E215D9E40)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/ASY8B8lYRJeZG7ao8ISuOA/zh-cn_image_0000002838486623.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=9781F3919CE4C5791FDE7BBBE4103F90F7474436A3A63310BB8D7E55A5A96D04)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/dCrFmBijTbeQHTd3Wyz-WQ/zh-cn_image_0000002810366696.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A193596BD67E1666965E07456A12457AAFDBB4F8A46E0E0664F834104164940)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/fvyEEbqlSOy69Q1Ycv9KXQ/zh-cn_image_0000002838526595.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=3265F38CBDDFEF193823B98D084B16641576D3D3D8528F3D05EED6D75FBE2594)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/LtukJBvdQcWKgE_K4APgNA/zh-cn_image_0000002810526692.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=68D9E3A4E718B5845492E24B6351D0B7184B7BB92C974C72BC78401EBAA41792)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/V58JCmjoQj6Aw7hIztptxg/zh-cn_image_0000002838486625.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=138C5F2C7582DF75D4D6CDCF83DCE3C5B544E21EE7DDE9DE32D2E52F64C4017E)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/h6GorI3NS2m-DnzVwC4J1w/zh-cn_image_0000002810366698.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F2DDBDA84DF2F71F73CEBB767864FFFD3B66FDDD44D1A3DA4BEF22BAA3714E)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/q7dNEkS4QHuByVVmbLZFlg/zh-cn_image_0000002838526597.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DB5B8641F5023C7CC7D8C037AAFE88AC4BA1FB4BC4EEC88B9DA631F16BD1007)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/Qh761BeVT9GfD9mPWEeOrg/zh-cn_image_0000002810526694.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=2421134D6635DE5AA2816C61A2D053024123D590B595FD22F818F89E257C79BE)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/g8vwMWkfTfaKRyo1ymydIA/zh-cn_image_0000002838486627.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE1DBB6FD66322819E053C9A8D9A91EBFCB97109AF1B3B7D24188AF7223A955B)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/CJTHng6KS52KDnAE6KAS_Q/zh-cn_image_0000002810366700.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B83A9F8232388E643243D87FC6A63DB8204180EC512BE7EB92DD3997C020B2E9)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/hTl-CpOXTymZ88aMb0GgtA/zh-cn_image_0000002838526599.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=58DB3AB87677CE06A812CC2A10B7E7D172C300BCD4F30D39B1C9645A65F914C6)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/GIJRIJUiRpK4EORBAc4mdQ/zh-cn_image_0000002810526696.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA66D0FD70048FD44DE118490C8A26F59A7353E0B773FA9779E415279E728379)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/T8HyEtU2SNCSSJkqebzzZg/zh-cn_image_0000002838486629.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7698172424BB367E1919B2CD9F69E455366626D618FBD5C3D37F051279BC3E)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/lqDLPSZJQk-cUfVePh9vFg/zh-cn_image_0000002810366702.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=010DA76A3814E128CD5F78BDED310A02C132E25BE4F104B982B1E0FD9CB9B586)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/AdoruSYKRtC3NpWLM_oCUw/zh-cn_image_0000002838526601.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6820E7A2FFD9FF74B64623226BBAB672A899CDC6CAB732EEFD33EB63792E440)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/MfNlMqMlR5uvKTqLFlWMIw/zh-cn_image_0000002810526698.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B38DE2266AC77ADE0AADF456C30A2515988026A988836F719D7DF6A1721EEE31)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/bCP6T0VWT4-9CKj3H0u6sw/zh-cn_image_0000002838486631.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E2D606AC9D0957C419A2C76A14B6908DDC9D626A4B32B9EB8583F8924C94C04)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/zxA9RWpuTle1-KAxsNmDXg/zh-cn_image_0000002810366704.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B092DD9CEB78CF10DD972F9B9F75C5C57DD806C81FEE82183A1385828B51F8B0)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/4LoEBs6WRSqbkPoQft1aUw/zh-cn_image_0000002838526603.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B9D1976FBC528117178DF7A9ED13049DFE57E8B5AD3B13CD0366E6C72FA5E39)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/BECF_PIzQI-f8ZDpmyS0pw/zh-cn_image_0000002810526700.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE2443CDD0C04E6AE08F1838661F204DA0D7331CC2EA30FC944BB1F3FCD4DFE2)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/CMLANtSLSs6rj1aNrxaFZA/zh-cn_image_0000002838486633.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=241F81B8072B6F557E3A99097290EC708E9B732D2B1CEC4454C531B8402E67FB)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/DDEoAB_oQsaL9B5mr4EdBQ/zh-cn_image_0000002810366706.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CD5EFB3BF872299D945A845D93D7D7256A06F792D6BD775BDB3C037BBE0E16)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/LLZ7h5hBRNa2oOMHl1IycA/zh-cn_image_0000002838526605.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FECBA8562479CED841F049F9C8F2211BE01BFE89E546AC5B103474A0BD7223A)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/ExJo_HSXS9aKlGhCUFTKFQ/zh-cn_image_0000002810526702.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F1AFF04749BE0FBC41B0269A6B2E4F849095C376AF728B9BB8C1026C0C6836)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/fBuGhrjFRxqOthFd9Z98AA/zh-cn_image_0000002838486635.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5F81BA1C79937AC5A21CE46DC9EAAE3D68478B81448C7E310D842D3D0B5A15B)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/DNbaB38tSWOd9L0NY0UOIw/zh-cn_image_0000002810366708.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB15C2D8CEC4E09DB7C71FBE025F467594C52AA71F6559004A9152251DA2ACF2)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/2soGqIyeTay5bAWXzFNanw/zh-cn_image_0000002838526607.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B926BD10B0A3CD536FD4E821540434DB76A7577AC923D5E811FA6DE446BBB5CA)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/_AyedmGCTIOSf0xzJoNPow/zh-cn_image_0000002810526704.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=550A0C52DEB376BE1DA89D60861A2E348700E0B615558A0D10A1989D0A7363C5)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/YzGAP_MdSyK1VuEwtWnXQw/zh-cn_image_0000002838486637.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB438B1C5233BA6B82D21B4C035FBC132943F9C2374B21532026A2CCDD4C22B)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/OEPrpwPdQF6kRDj3LTxsCA/zh-cn_image_0000002810366710.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=D88E9A63AEDD979FEE790A7B586D02D9D49728F98039BEE991ADD22A39FF619C)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/nkr-y65aS56Y7Zcyy9aYYQ/zh-cn_image_0000002838526609.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=824E6F2285D6A5A788940979F48EDCF979AAB3119E3AD9E47B4C72A8FB781B06)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/MMO44VBCTN2pHUenRkzjgA/zh-cn_image_0000002810526706.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FA016F2231697984C50DC19553A88A1C763B220DF633FADBFD029B023E5A382)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/bUoEvlvnTcWVBXWtoVsmLA/zh-cn_image_0000002838486639.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=29DAAA12F0331CE388B59BF21D018A0D20D84D9BB2ABB700D202EEDD0C5377E2)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/ASFquIQ7TpGNJN45Ng6WHA/zh-cn_image_0000002810366712.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=32A6C035728178286FE876853780ECF94455F1F60EC40C1F8E2C013B2F84D645)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Au8iTnwESTGSshWJpAIOuw/zh-cn_image_0000002838526611.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=50DC4386C6C34C023C8BED54741450630CEE361C4CFCBC212CCE738756B70AA3)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mvhuQMX6SPWJeZ0waUI67Q/zh-cn_image_0000002810526708.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA88CFFD09D1AC4014ED802CB2CD51B5ACCC2C948EDDABBE68E2703494B2DD4)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Se6aM_9iS5yI1gPGR2JvzQ/zh-cn_image_0000002838486641.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A26944F3EBACB09C9154A0D65C02626620CD050D0844593354D66F89B3F2666)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/j7sWc-61SxO9g1nrj_LQbA/zh-cn_image_0000002810366714.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A17B86CB016583F8F5FF6F58C40382F836AA5766219A066B90A8D71454EF3EE)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/2cs2eEwsTCmQHoixgxLfKQ/zh-cn_image_0000002838526613.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A5A2B8421C6B368C97BA5CA581BEAF8E577989F7B44D1D215FE3A7D449F981)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/crp_kjjmQ2i3_yUsVHTm1A/zh-cn_image_0000002810526710.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2236DFE849BDF013E9092D23FD03F547B196CF6921556F7AEF5EAD37DFDBB9F)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/tN-Yj9NmQ6-ADySulPyYWg/zh-cn_image_0000002838486643.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=81DAB625828CEFA88421AB3AE87E714040F00F7E78E0636DF9EB7A8E1199114F)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/QkQNQ8oLRNCBuWGTqJMnNg/zh-cn_image_0000002810366716.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7349E79B5462BF5C7A87578D930683CC9F59633E21D45FFD4BD9044CE9C36B)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/yp9QcdTZTIyQYb8WJ8v0OQ/zh-cn_image_0000002838526615.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CC21498076CFB35082B4C15C98897AEB2D4C9C597E9B933F8D4EE6DEB3B9529)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/dk49uIV7SDOv01sXx1E-Ag/zh-cn_image_0000002810526712.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=208F9CC05599161AF02D866B6B6E99D67CE5F4F59B3298D73F25F8E1E8B38F46)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/af222N1PTJWeXSPnOdCqzQ/zh-cn_image_0000002838486645.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=62CCC22E02F0FE02E93CE6E4D64AAE350992FCF1996BF5E3F1BFC170E088B360)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/UiCGtwdqSlSlYXByelTarw/zh-cn_image_0000002810366718.png?HW-CC-KV=V1&HW-CC-Date=20261217T121246Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5D84D4C9FE29CAC3A2B4C7FFD1727E0AE377A338B794538A912CD8ADCCDD528)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

