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
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/IT9uqNviQpam68jQUYUz2A/zh-cn_image_0000002829749763.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFEACFC36694A5E5EF84B5D60EFBB6C1129B11757CE0E7DC71C342862ECCB5A1)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/fFlRByttRgmbrSLPjLK3zA/zh-cn_image_0000002801309910.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BA2E4CACC1ED992822C1FA5CF2174C2EC7AE9CFA6495E9AF2EB534B57272D0B)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/TWZ5XLPmQg-viPGxwphdaw/zh-cn_image_0000002801149966.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=73CDE775C601B9BA068E2E9429843F1E87B41CB07C2412ECDFADA27EBDAA46B3)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/frkHA7L6RcyBJZrfPQP3WA/zh-cn_image_0000002829709821.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=15D0AA659AB6A8A4C0C8665634B5DDE3684FEA3EB6FC53DD323CD6595FD10F6B)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/v9L_Y8JARGCKiJMum0gRIQ/zh-cn_image_0000002829749765.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=136FDD49309E663F29CDB4B1E23FA39E0C68C52F76F0A1CA3B45F3955D78E9FF)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/U3zCHBdjQkq1PVWM0jb8xA/zh-cn_image_0000002801309914.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3765C26740E34ABA7BD3490A2B99A49287D926A9126C472339125A0600D4C58)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/dZcsprMXSJikWXfF4pHT6w/zh-cn_image_0000002801149968.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=83D435F4A55E003793E2530B8C14B8FBE558975D46CC58E6180FAAF22CCD2DAF)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/jV-Lc03sS7Kdt4msz-x4zw/zh-cn_image_0000002829709825.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3157FE48D73F9E0C9941418EF419820C3EE03573600E12D025081F476010D212)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/WXPp1G7gQwCSnnMyANcuMQ/zh-cn_image_0000002829749769.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8526D0E1874D41EBF14464F05824F8E6B557834B42857E93291E083F8E62023)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/HW1KcVLgQHibZXdNn063qA/zh-cn_image_0000002801309916.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FE86E3C7C41140F109572EEC6FD973D6D8C68F762963E942A7C0031E3DCC793)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/nFmoLL-gTAyOZ_3TFDforg/zh-cn_image_0000002801149972.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E7792CF89606204F6C19ABE0C71A2E2D3B7C03042C702A6372E3620025899C5)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/O6liDvsESa-2D4eqXIzU8w/zh-cn_image_0000002829709827.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=4363C61EC863A016D9E23D6900F411C71E7E6C9BEDF35CCCA79FF111CD192B47)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/E6hCekJ5TZW7d8nhhvuw8A/zh-cn_image_0000002829749771.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D566FC4199EA2204D74FA05048D2F7B20CE772830897529CADEE8748A3C3A6ED)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/ecClz9NCTo-tlBVtq3Mwdg/zh-cn_image_0000002801309920.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3754E61220FDC65DD09421066FB61780622ADE5C1B320784D8247151D7D749A2)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/dTJiz1OOQxKmQaKpyDs5rQ/zh-cn_image_0000002801149974.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A904B196517C992DD5B29484C49610EBC1C23C35CED1BFD4FD5C791E4C2DD97)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/HGYSb_J6SLC-i7eYmQMLcA/zh-cn_image_0000002829709829.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3957F42D641179F8246ED6764486AF19060F75EAFB84ECCE5370E7DFBB4CF621)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/RopOukusT12p9W6sg0DZ9g/zh-cn_image_0000002829749775.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8B677DD0A9F9AA11DE789C924FF53CBCB8E63F73FA8F17BC8BF2EC895DA0792)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/u2afYYAfRh28KZnMnlZ4jg/zh-cn_image_0000002801309922.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=60D1142C792985F6CDC3B8D35D12B252640A00F38FDC996ED57010C3C4790B50)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Cga-DkYCTFKu0L2cCAbA0g/zh-cn_image_0000002801149978.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB63AF465E6BC90B7E756FF08117E5DA6298CD92FFE04196238A43FF25727496)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/GlvV1AIBTEa6041Xnm-RUg/zh-cn_image_0000002829709833.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1A6803C8374FB46569A4378C22B1036B83E8E6C1167CF1084E8C1B124EF7956)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/8wxpU8HXTzO26krGywZSLg/zh-cn_image_0000002829749777.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B97C079A8273831B0B633664EBADD9EF88DB3C723E0F115B930B581F70311D5)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/RzwsPp8BQWyAkzDUtL6dOw/zh-cn_image_0000002801309926.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FF49EEF90601B14C050A6FC522D1720BD86FF2D3187D6C0F93CA26AA26B4306)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/qd69zCPFROqtKz8kfoYQoQ/zh-cn_image_0000002801149980.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9375634AD94D847516B2F418A2D3701A1CF909566E77F41323922A886F7AE8B9)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/ls6OhwXSSM-4ZtsujiyPEA/zh-cn_image_0000002829709835.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2972A7BD8350E5A061FC35F290793F6B07E4D1AF561C67021C96348BA8C5D713)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/-1g9X2dUSNKCDGK801pIHA/zh-cn_image_0000002829749781.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7A401ACE84048610899A65F42B730B545FD1E9DA1475DFADA82D59C415DA8D3)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/6gdc5G4PQxGOf_UrvbYAcw/zh-cn_image_0000002801309928.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=69E1033D8A2D4123A649A5457977C64DFE31FCE78259A72A957873B72DCD5359)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/WVhN5M7QT1O6klzQeqgONg/zh-cn_image_0000002801149982.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=26FBB45CD168CDC68E07D34F2EF0708E519B833DD6E81EE8169A65A514C96222)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/ofVKuAUCSjGpwAMkIKIfTg/zh-cn_image_0000002829709841.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7C6D9CE3D6FF2AD105822B3F9056C9D14061598B4F71ACFFC7FDA420B15424)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/nlveVdVcRN-AOWfFP4TaTw/zh-cn_image_0000002829749783.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=81AF9530506C11AB1E9FF2DEE0AF5BF677DEC61A80FEF48E4AC7F9F4927A421D)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/cKCaUKKvRAGbvyYOhV0CfQ/zh-cn_image_0000002801309930.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=970C578F461439FF8146C6BDE95456560A0D4AD0124D3ADE62C17139F0260C91)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/-v5W4qc1Q2eIi98Oeq3A4Q/zh-cn_image_0000002801149986.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3378321AD5A76DB52B852589298440780325282624EC6B1C2618D1F5D0F027F9)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/9BjgR6SHQxO1pLQADFNH5g/zh-cn_image_0000002829709843.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F898F57B69BE4F55EE36339B0F891FFAD3CAF30C4F730913E6F2794B7197483C)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Yg0Uzj19StugPLtmVDeunQ/zh-cn_image_0000002829749787.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB4A142907B74262F959D7D751AEA17D298A7FBD73D1734BF33059B1248E147)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/vwJC6QulQrqlE3tsRNOApA/zh-cn_image_0000002801309934.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD6E35B4A2F5DC6038EEA5D85822F075EF14A67E1607EC6E1A5588A7B4E60766)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/8fPGQWauTGmPg8BFtwR8rQ/zh-cn_image_0000002801149988.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=599DFA3A0914EBE48E6578D6688416F7C5170AB41A91959BA8A26446CFD5CB13)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/9jiU453fS4--PgLzZLCzFw/zh-cn_image_0000002829709847.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1A42BCB12725302214BA5C860B4BAEAE9755C23F48F98EC1A7B75BDA9A7650)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/WShN2QhNTWenLtu3aK5JNw/zh-cn_image_0000002829749789.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D4DC1126ACBD5154463F34806675F441D71DBEF7A1054C037BA682C6B0A569)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/NZcMRN2iRFiZnsTdBqsy9w/zh-cn_image_0000002801309936.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F82AC50208B8341B31CE4EE11B236EC6FBD7A1C2ED3E1B1030B638140031CFB7)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/mu3IsRNITt6E13lMklMijw/zh-cn_image_0000002801149992.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC075F2D83EACCEC7BD54DF615F71056CAA2880C8A7150A7B2EE09A9E1342A5C)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/N-3WV--aRZ-DjdjdX6_xzQ/zh-cn_image_0000002829709849.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD034E90108529F88ECCB92A09CD84A9C189B2272C8A2CB9C67E6EDAB166AC2A)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/JcMf5s8JSVy90IiJAFFkvw/zh-cn_image_0000002829749791.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D77423EFD5F8AA5FE3819974187B64A5ED995A10A6FA361FAF1C0BD01E77C8D4)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/hr-QiWQbQZ6YfVHfPJn5CQ/zh-cn_image_0000002801309940.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED9928B87433022B6A945A9F5FC760E34CB9F87E5DDAD90810965CCF1BC9EE9F)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/fTRH_RgKRsOsVnDKYi22kQ/zh-cn_image_0000002801149994.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC81CCDD66DE95460EC05C9BCF014DCE445DD80F61A0249480279E3CB709D9C)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/FXBszMiCSpGmkTEoGkmEQw/zh-cn_image_0000002829709851.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F80CCB2EC3F620F80C002753B1C3D11B39D132567578FC3DA4BEAAEBEC00B6E2)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/GX8mhP4ITKy6e87Bx28G1A/zh-cn_image_0000002829749795.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC01462117CAD823CC3CEBED6345EB8FD3C551B859F1B9B2CCA0F7882E19A833)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/PPIPgQymQYK1CoegUqkggg/zh-cn_image_0000002801309942.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AEBEA23411EB6078D904912A9310AFD505CFC8EDC37269415FF153609F2C657)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/73dmxbzHS1KdU_VWyw_3mA/zh-cn_image_0000002801149998.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCA552CC2CC37C3A9713329FE7FCE9DFD7BB3E40A77A2166713353C745B8E22C)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/9sodcqe2T3GpEE65SQ_07g/zh-cn_image_0000002829709855.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=7921C762A7E38EE228F13650970A408DBC9C819303511088D7AFB3E0044259DA)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/h2ufDXNjSIOqATsYFUZ06Q/zh-cn_image_0000002829749797.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=3363E96E84EE5792701F3127668F9FB7D4A49281151450C41646C56360441163)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/aJZRtponTfSgKH7v6tGnGw/zh-cn_image_0000002801309946.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6A7EB5ACBC215CEEDA1F09F1FECF671DDD409434A832E77ECA3AC715FB6DED7)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Eo4dyUHJSPinJeOaj_94ZA/zh-cn_image_0000002801150000.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9390CE1F7CF605F607A882EF46093E35F412CF7B1CAEA950D7A674A3D2E7EDA)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/F48OrJmETciiUUwSn2fDJA/zh-cn_image_0000002829709857.png?HW-CC-KV=V1&HW-CC-Date=20261208T060846Z&HW-CC-Expire=31536000000&HW-CC-Sign=2704E164BEDA7509D59DD960451E30434F226E3F2C9BAB602A80EF431D2B4682)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

