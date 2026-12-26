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
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/EW2AJuzpQwinRjcC55kcDQ/zh-cn_image_0000002815580822.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=53CA7B424987C4B3A91EC3C3B3F1398467B6FEC7CF62F4AD2C728D1B22373DE6)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/0Nm_1BdjQhi6OrypCxlMHw/zh-cn_image_0000002843860563.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FEF14C101E35171F3A134C08F2059459C572FF73DE55E55994B268B16ED64F5)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/uFdgAN3hSe-yMZfE2WY7TQ/zh-cn_image_0000002843780583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2611F8A196C4FCBEA2F5283BD1123D92DE8D6141E480865AB1EEF705EA9E5D91)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/Rp2socoGSDyDAOzi4qJ43A/zh-cn_image_0000002815740794.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED06C7EB4E68E9E84CBF9945E03BCCF5049E187BFCBDF9AC8B42F1E47D2DBB35)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/48u7nWX4TKWB5elmA-WyrQ/zh-cn_image_0000002815580824.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CE9B623A1AEE7F382F1311BD97B70E28796E5194228470508541D7726D205C1)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/fNuDmOiuSYim4Vo0r9bDeA/zh-cn_image_0000002843860565.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CB01388FDF5FB6CB7A008CF7106698F88B917D179C4E4DF744BACFB5FFB8D23)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/-kp_UzVhQ3O-HBHvBbPipw/zh-cn_image_0000002843780585.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=76A58C3B452766E5D36EF02776C39E474A632F6A5FA956B97E4929428AD33201)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/xZCspm0wSqKhWuGeS9pEcA/zh-cn_image_0000002815740796.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=77B385538572765FA4DB9D0132CCA5EC0B1096D6002424E0AAFE9EC8F4388D8E)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/Jt3Jlu0WR1C7s_qOrDymZw/zh-cn_image_0000002815580826.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=438FA3EE26CC07686EDD914289910B855F221EA84F4036F314D675AFFB6BD551)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/gwkg6kepSnGLvI5OOEB5dw/zh-cn_image_0000002843860567.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A9189022140717EB5681A8A043E7E9AFED9C5709C90223504C857F6C50ACF6D)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/bfKEOA9ZTBiC3-36ZXZJpg/zh-cn_image_0000002843780587.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFFB855CBA001FD75D6CBB54FAEA839EDB1793B29D6A08C8E9E64CC78E295DA6)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Fv0EalSQTwiuVoHpOfAvdw/zh-cn_image_0000002815740798.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9557D8D238EADA0855895786A4B69638B941E46304A542912EC3B437B53E46EC)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Iyjmi8iUT4qOAwjfak__sQ/zh-cn_image_0000002815580828.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=183F2982A3ED444DFEB7237D4295E922A7291C05C7CF69EF7CCE2F81E962D8CB)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/EM46GXNmQgy3-IfpxOHNGw/zh-cn_image_0000002843860569.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=253F38A201A6E9A27F6A1566E652B517C3C79EEE0B5FFF1FA3CE0FE0350794F2)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/JhmFirxMRH6U2aYNTMCaRQ/zh-cn_image_0000002843780589.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=72315D3F9B6853C27723135CB1FA32C243EB62B6C501E51C90B610B87D4CD73A)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/YKB5JYnyRQeug5nntAWYUw/zh-cn_image_0000002815740800.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F401E387D6396F257DFAF6A6E1502E21DF6A94E0F21284518033440A33A9723F)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/FpXLzFV5QRu3zk9k_PR4Bw/zh-cn_image_0000002815580830.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=5021C597D390DEE3201FAEE994C47CFC902862CCE437AF22AA742B8D4399E1B6)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/JGANQ-1OT82tUJtOGd0HuA/zh-cn_image_0000002843860571.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF1A1975DD340B0BCD804EDEB8917F861602152919F6E36BCA54A8EC4842203)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/Lqwm6xClT0yNc6HIyZ4q7A/zh-cn_image_0000002843780591.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FBC30656478B33C4AD33617FBAEFD1B3FAB52137668BA71CEDA28AD61BF4848)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Dyn48KILTa-E37KPnp7K6Q/zh-cn_image_0000002815740802.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7A3F0C985C7DF5D63430BE67C8C9EAA428C080A58C2680FDED45F3BC1D41A9A)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/pqLwW_UYR_6QjSqCBci1Gg/zh-cn_image_0000002815580832.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D94FF71BE86B46E32B6984972A794C4E27FCFB7571BBBA5F888B34FCDFB4603)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/TseKccvlRAyG_A-F1YNBkw/zh-cn_image_0000002843860573.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A19CFEF63C0AD14F337D988664E1475A7C681413365356D52BDB978FA69282F)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/4sCy3Uv3RkqgCfL45HRkfw/zh-cn_image_0000002843780593.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC73B2BC6620BEC3B33D489B67831A1D52299DA8309DBDD1E9CE99E7BCDACD4C)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/0pJpJpJLRlGJT7Mcbj1SiA/zh-cn_image_0000002815740804.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF1F5F74547DDA00BB753CB97974EAD5857BE4BBA34986B1E853A8FEEB39BEC3)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/nzsbQ_udTjaO_0b9V31_4Q/zh-cn_image_0000002815580834.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81CC8AC32E63C446706E46B25FC04D3C6712E99C63E1454A8F709F073A9699A)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/nn8Dpxr7Rpqar0MeEN_-kA/zh-cn_image_0000002843860575.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A3E59088A8D39B5298A2B0210C9B50B7E7B277F0BB3E53EE046E3B606A58575)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/beS5tMc9R52SDyIYxqtt2g/zh-cn_image_0000002843780595.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=054C1BED731200C2C3654ADCB64E0B66FC80A549EDBAD5EC5720BDF28484CEA5)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/URY77Y6HTgWjIOpi_ZeRYQ/zh-cn_image_0000002815740806.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F58FFA37707A747CAB7DE4842FE788A9451EBF5C66959754060FA476F3838551)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/l-XrLy1RQAi2Gkp6LBo7ZQ/zh-cn_image_0000002815580836.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B2D50B9FD82D01B5F06005A7DA322706F585F8DEF2C289D2200215726957FA6)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/lkokWsbtQ3WJRkpEx9G8sw/zh-cn_image_0000002843860577.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=92C4B9849E5DE8EF6E32AA37BE80C80EC5B4277AF95C50625A8F185A3EA5DE26)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/8i4WTEkjRBGmUatWS6q4jw/zh-cn_image_0000002843780597.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E104A76A1CFEA4C2747EFFED550930C06E423BAD9AC2A27E6AE836E6F75D920)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/r-xYwQ1fQvy7ebsvt1oXOQ/zh-cn_image_0000002815740808.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C53305B75AA885C93E592C2BE05E17486F42BA9242599E704BBF467A95C70AF0)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/d_ivRMJyQDWyivD5Ww8Wnw/zh-cn_image_0000002815580838.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D65A8402803359CCC6190E6050CEE6E25B649F90223E6CD9F4D14A75A474E888)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/CDNJ8-dmTbCM43DzHMzzgg/zh-cn_image_0000002843860579.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=0310F00C37AA0553BA344BA3DD8D455ABA044EB0B7E888E87C92EA059713923E)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/MFWVop-eRraA1nJf9gMDZA/zh-cn_image_0000002843780599.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=13829756D146E96694D2AD730B3FB898E5C8D7B54CA01F5C30F5264EA95DBFE4)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/B7JD5KrRRZKMpyrTqcgz9A/zh-cn_image_0000002815740810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7388705C59D86C45E9557EED37737C22B034283942EA52C58D9CD044226E10F)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/NAmaPGTlTQWV3qRcj9KWyw/zh-cn_image_0000002815580840.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB5FFBBC7A4E48C3B61D26F70E71ED5065D6D33457BFB4BBA62FC86BDF8C887B)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/VCQs2LdjSQ2novODkwhRsw/zh-cn_image_0000002843860581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=626BE24DBA44B739C20FB235231E456FF8C869062940F2969237560FD09EA98A)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/XIHLAh9QQsir_5WaRHRhAQ/zh-cn_image_0000002843780601.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF6FEE82AF8DF9BB90E99713540BA20BCD5914001F0E43AF169611E0CF95868)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/1uNyORNFSeaa8H0gQA6qEQ/zh-cn_image_0000002815740812.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=617D0D2A2E343C78DC9A1D967B1F2147AE9173BB79A0B5FA24270110A1AC775F)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/pKz6_OeOQGC82Zm0EO-YyQ/zh-cn_image_0000002815580842.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA411141FC5A7C3C05B5CDFE4CFD08BC4723AEDD78F3D6F0B416EADACF5802BE)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/tRJNeRpRSEy6IQyDjnBvPw/zh-cn_image_0000002843860583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B239952ABC51CDAA24608A497EAD69B1041963B1B1C22F1F13584D89CC8C25)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/g6daoikqSfGe2JWxjwRuhA/zh-cn_image_0000002843780603.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CE97B209C154539F5429F7F82E1C9CE0EF2004E601A2AEA5DB97FEC77764035)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/hc_8o-btQGK7ioUIZnpXdg/zh-cn_image_0000002815740814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=C186E6273EAC8BD840C8249628A9EDDEA4E2F7D6C288B4CF7404B0FC0E5A9A01)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/dUcaU82TT6Oph1ByHrmVBw/zh-cn_image_0000002815580844.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=97F5AAE490D1844C464EAF424D585866AE57318DC34A617FD3E6A847A0F9A3A9)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/SMEfqKGJSxq0t8IFQcEHbg/zh-cn_image_0000002843860585.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB0F9E282CEE983A096E420A2563A64147F6E861938DD1061776C56AF5B05F3F)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/OsvKRb1LSk2w-soagaRarg/zh-cn_image_0000002843780605.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=591E9A9C1141939BF78DE2F44278A52203236484B8BB677A3F38FC57EF40F4DD)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/AkeZ2gvgRtCjQ7IA48Rq3A/zh-cn_image_0000002815740816.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3DEC77A916FA143106D4D0C982636FF999FDFFECFEA659DF3228D559903FAC2)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/FpY7rYPaS-qzx7jXtO14XQ/zh-cn_image_0000002815580846.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2B48B7B6A9C95C1BD92EF34C5E2F1324EB60FDCC8D0173A8A23600261BE5EDB)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZLIkHB4jSp6HwVyypibssg/zh-cn_image_0000002843860587.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FDB71A4F614D7FD775EB7FD72B0EABC58E8599B77FEA6580BE0219D716AD59A)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/RtuLRUjbRVyY-zjPqdkRrA/zh-cn_image_0000002843780607.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=B849AEC15ADBAE8653525EEDB69A439CA592D674D029B2FD091E3AC5CAD907F0)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/ubRl93FJTtqQxzoIgveiAQ/zh-cn_image_0000002815740818.png?HW-CC-KV=V1&HW-CC-Date=20261225T101803Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA6CADE3B496FD83437D9F8F4F7F34BFD6D0F527A9245489B38619581A0B25A6)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

