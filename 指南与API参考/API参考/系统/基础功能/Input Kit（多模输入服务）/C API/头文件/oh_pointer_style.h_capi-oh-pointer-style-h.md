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
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/A_ubIrnJSYWuaDFufbCmYg/zh-cn_image_0000002805988230.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=5259C292F060074890E646B7707619A5F200D2B118F92A9B6A021F15BCA6CFBA)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/4Ssz0LrzS1a0PuA9_H8ifQ/zh-cn_image_0000002834467925.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FA5478CA57C96A685FC1E63C46C1E3CB3038BE1024197D4785532B0B04CCFCB)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/WO0V5RasQxKyYEzl4uLVkQ/zh-cn_image_0000002806148168.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=C516BC84BCBDADD69A38032038E0FD145900C4AF198B23AC0DC47FC07A91E370)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/ydJYnVj0RaG9CEx7STYzgw/zh-cn_image_0000002834387925.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=31F8E015C01129876692FF70F9F579457FB9DB55BEC5037F779AA88770CAD62B)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/aqsRk_24S7iVmSuXOI7t0A/zh-cn_image_0000002805988232.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=004828D361153363C8A8845AA571E7E59383529BB512623675D4CFCC4946E892)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/FPa7-I7xRwWFc7SrMcuRlQ/zh-cn_image_0000002834467927.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=B99DE7FD9675E528A32809E247514A09E24726D74F99AE411BC77AFE2EDB9D3B)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/I4svIbOIS767mkQ59fTa1Q/zh-cn_image_0000002806148170.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=1550EA18BD596AD63AAEC4F690890DEDB20FCED8ED52FBD9A0D0B7731A4CDA92)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/IIMaZ2FETmiSdI42eCs-hA/zh-cn_image_0000002834387927.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0707008ED820F82DB1B1312D77837BD3CD12AF04DAB86800249F3E0A8DA7E19)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/RjLQuVusQROVmSN59j05jw/zh-cn_image_0000002805988234.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=32955C55FCD9EADE42EAFB10E602FF68935F37ADD0CFB79EBBE76F0727A7759D)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/exqoX26ZQaO24b5oUee5Vg/zh-cn_image_0000002834467929.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=282FB290DA9DE9E0B2A34D6DC218FE17C40AA8087F8660E4E6846BCECC1460FE)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Q9jRLrH4T-uikobL9zreCg/zh-cn_image_0000002806148172.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=78EAE8714C472F3756A334F7A0AF541AABC3DFF640421DD1DC11FA79DAAAEF55)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/JFNyd9fTRKa0Cw1usteHYQ/zh-cn_image_0000002834387929.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=C84B22E5030F5B49B37EE96243A1BC266163B6D07FDE48ED3731E911CF60ED68)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/G2C-J3PVQL-oXSKYiTHewQ/zh-cn_image_0000002805988236.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E5EBFFA230C57E45700886E308B813A602FECFE6AA456AAC7542D0CEC74BF8A)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/ghRBnyh3SuuXUDkjuyw_8A/zh-cn_image_0000002834467931.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8240B8E328D5B6FF9B741FC7A2095918CB04787DE671DCD5C3442AFFBA55DEB)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/AQH1QIYnSqeeHuBYTzuHVg/zh-cn_image_0000002806148174.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F13E36BC0B9715DC33D8796370D1FCFA37919791671EE3CAA93C594F8B76DC1)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/MTqNL7soSLa_nnliVG3IIg/zh-cn_image_0000002834387931.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BC582A12FCB1DA2D033AB4A5616B8D07D335C95FD35222D201F871F0B6B6E61)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/fdL4eTuuSs-juOTjoRUGEA/zh-cn_image_0000002805988238.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=E42DEC72FFB367854069B294A7A55F12A37410525B1D1B86B7A9D4BD7A2FA5E5)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/m8ezw5faSISNlRcCmQHE7w/zh-cn_image_0000002834467933.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=A60116E555E7FC1CD11C990607CE7C55DCD41003668FE62174C3BE87A2837B4C)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/8nSLmP62R5OjSsPbCecGQg/zh-cn_image_0000002806148176.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9F9A715052E5861E4E4115E8864A3B8DF361CEB114E318D0B5B5B561B6ED99)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/kUh49yxjRTeUr8BjttjnFQ/zh-cn_image_0000002834387933.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D67C3FA9177431BC4BE23A257F54EB6FD7A21E7C94B2F2E644D62783AD9DAEC)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/88EEG14DQj6-DkRHt_SQ2Q/zh-cn_image_0000002805988240.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=38C4F541BA4A3B7A268DD0082C96D9F02B4C4D9CDF4855539AF3F3BA9E302800)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/p5UJZ6sNTt6T2jDpBqW3cw/zh-cn_image_0000002834467935.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C7830ECB8935046E2924248383EB39A2C0703D22CF3CBE4BC9CCC4D5D22B75C)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/nypXyNDOTyC9f6xbj05HCA/zh-cn_image_0000002806148178.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=387778AB32EEB11117E8D82BB81650E95394EADA56946583A2E32DC4CBE62B70)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/deaEmA7cTLCdVUf2UjTMMA/zh-cn_image_0000002834387935.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB67F4EA1A257301CE7FD1447E08C332D220569FC5F292D8F28FF842BE10AEBD)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/SSU9txeuSYKV7ObgbSG1sg/zh-cn_image_0000002805988242.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=726DF6826CF536C549E0C15634215668F3D812EA8AE5F4FA4B8F322AD4E8D519)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/Z6ynI7m-TH63BJA0XmAWHg/zh-cn_image_0000002834467937.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=4516D828F2FDFAFD574307702CEAB312958C2D0FEA032F50B5012C419FAED806)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_KEPfqLsRM25_4DDRK6CpA/zh-cn_image_0000002806148180.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5CDEEECF62E67700F4DA4C7E5AA8E480B7064EED24713018F46E2A0F44CD47C)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/H7uV_NIRRomGVj73aHNwyA/zh-cn_image_0000002834387939.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CA376528C91346E39D395893F636EC18090670052EDC21ABACF6401461D9234)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/a-5kbbjKRhaYleTs58ZWPQ/zh-cn_image_0000002805988246.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9435CD21E2DE8AF044AB112154C0E7852468FEBB6ECA834FEDB660EE29DCBFA)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/WoyMuUMLQXiCply7LNqF7A/zh-cn_image_0000002834467939.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=81A769C46A218D29C602332CC7B5F888DAFF6C29C956ADE277E62BED8A67C1A9)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/XfB4t5lNQJ-xlQDxguE_Qg/zh-cn_image_0000002806148182.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E78E2361A92FA7DB0EC6F1584065A5E14A47F43E84A25B56E382FA17670F3B)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/cy1USIVcTn6P3xrZDMGrEg/zh-cn_image_0000002834387941.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB0804EE881728E42BC0DA1B2C68BC931C520988B12BEA37D4F7ECD43DF88FDF)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/iaV3JJOlSDe6ehYoYsH2ag/zh-cn_image_0000002805988248.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=438A96F0450435BC6E01F6FDFF757CEE10E6020F16F0998A9E0C37D80C4BD3B2)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ExeRsv2ERIuCXdUUcbDgAw/zh-cn_image_0000002834467941.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED94DFA952BCB26DA52AC6FE5FC49631B4BF98FEAB81A96481E9C12672658AFF)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/a7yQM9BMTo2LYKY61VIT1A/zh-cn_image_0000002806148186.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C2E6495EC2E26BC72EB52FA623A8DAFA73C137446CE8527E91980D8B504CA41)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/3l7HFy-_SgSmjNCnwoj3Vg/zh-cn_image_0000002834387943.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=C11DCEEA5EA27A03D19BC42B92CDB8618DA86D76656D4279F8E9C6B7092E9D8F)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/4xK0xGJnRaeRMQW2tMsnDQ/zh-cn_image_0000002805988250.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F71DD788B1458BB9CAD45486AB9DE5E39484908729521B58B22A9C9191095A5)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/21JidLg8R3e0YV2txxHIyA/zh-cn_image_0000002834467943.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B16F889EA0C7086172F2C892DAE0822064DCA3FF97B5374BFEE22130E570917)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/MG793v5nSRmJGjNdZ9FCBw/zh-cn_image_0000002806148188.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=12F4302438BEC649B9DF69B1040E207DD8FE37EBFFDEF05E41B854A48D4506E4)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/ucdRCpEMQqSOvwtzxQUo6Q/zh-cn_image_0000002834387945.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=113022AA1FB079E47FD27B058A3A60DEB8BFF029C084D4A236880D40E72A4C7E)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/I5Bt-83ZTU2l8pD0yJnxvw/zh-cn_image_0000002805988252.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=09EB160EB6A27187DDE094D2F91B0E598023FB7BC37DDDD86DC8E1443F5C451D)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/J2yu920ISGaWjOZESs-gXQ/zh-cn_image_0000002834467945.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=35D0BA55D5F4F6209A897A5495CEE5F62CEA9E4437A26C1E176B7271E233D23F)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/vUgtVqCNQMmOtF3xJSWyPA/zh-cn_image_0000002806148190.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5DEAF3FFF3F5DB1F7BD12DF77E14CE16AEF7BE41CA9575E0F7C21E68E6B58D2)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/5BoCGoZBSHGvLGA5wOVZTg/zh-cn_image_0000002834387947.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=0367F4D9BBB21678F56EDC25A1FD506868C1170D017A7D4BFD822D9CBAE12C5A)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/50wrIi_7QICpDYOzk3mWvg/zh-cn_image_0000002805988254.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ADFE9978DE31D78406D6606A169E3E3E1E648B2E803D5D3A5CC9B1FE49634E0)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/zz5ZFF94QFOQyVvuedshcA/zh-cn_image_0000002834467947.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A45D6ACB3A70073F08BED7113984FAD4B1D46725545F0A976DD29B060F6F2C6)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/pDQLXTrlS1WlF0IlJ7Y5qw/zh-cn_image_0000002806148192.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=897C34992B5B73AA513B0A17FA135F4B8DFFBE31C70831A7C8FF2B09D9163CF4)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/VkwOmibWQUe94WieXr9fPA/zh-cn_image_0000002834387949.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=98F45AE969BD36CD42FFCF4F76DF3BBC388FCD95C945FDF8323A9454CF8CE554)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/oHBTflW5QPyOi0XOd4uAbQ/zh-cn_image_0000002805988256.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3511E15369C6E96A2570D0C113289BA5F48DFF72E3461B160CF862F99F01DCA)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5NEa6JjoQmKoRvrzkomNkA/zh-cn_image_0000002834467949.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=25CB3D8CA6EB45047D3E52E08CA836F10C310F17324D37E33D0D08DCDB28EF78)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/OnAXuDrAT-Wwaknp74xaoQ/zh-cn_image_0000002806148194.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=E188DE9D3072439D99114AF52F3BF3BE43C30AA7449F0A7E3767CB21A12FA8CD)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/5trKAbvtQmSN4aMvKkBBEw/zh-cn_image_0000002834387951.png?HW-CC-KV=V1&HW-CC-Date=20261215T061820Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBFBE8150F82CB4D58C9D7E47BB82D19796B06C32AE533C41528DED45F7FF781)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

