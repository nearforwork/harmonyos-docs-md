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
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/sc9OW1yHRNCpDvUbV3EbKw/zh-cn_image_0000002812587852.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=4989FEA9861D9C31F2A84A0C5212786598F9152BA8E66BF903BC3CED095F02E7)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/LwbUQcQpT-G3Mo_UPWzCpw/zh-cn_image_0000002812747856.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0B020C47AAA39A28E211C24B4A3B6FE4EA713FA97B72ED9A7200D6DBC87412D)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/5B-Ic4_lQAG8tTp14X8Y3w/zh-cn_image_0000002840747699.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1805A174098F9E551BFB3A161D739681C4E271D05418D543730A46BE55539B6)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/IWzdnvSvQIyijUH_j7novg/zh-cn_image_0000002840627713.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=717FCB2280F30E4741F02C7EE0A62E978207313F50624AF369FF1DBD8A19C04C)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/j-1-QdTBTSWVUdFjEpKs-g/zh-cn_image_0000002812587854.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=15DABA374B6BB58F7CC738198686A2EF686445127EAB092D3065DAE4576D4B31)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/KJ9f-EsWRzGEpXL6TkgkvA/zh-cn_image_0000002812747858.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=7744972577758C79FC32098EFCDF9A361D7F0CAD472676775B7E1F988ADB4E5C)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/ptnISls7S2WmgrRaDfRtxg/zh-cn_image_0000002840747701.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BC74AABE26E7EE2B7AF7F0D05E80A402A8D67159B7FE9FCC53F7AC537884002)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/X5ndvFRtSgOvXzEZEUFh2w/zh-cn_image_0000002840627715.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=30678439D849FB16BC3BB93741434F2B0490742AFEC910364FE1BFC4BE6691AB)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/jh_HlQiVSpax7nLG25pLxg/zh-cn_image_0000002812587856.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=01331BC67D3D0E8E9D31BD4A0BCB518A0C02520D1843C71E21B455ED9FA22ED6)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/LgkmrYB9Sman_pUepFKViw/zh-cn_image_0000002812747860.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C4DD75273BEBBCAEFBCEEC0450FC5C10E625B743861AE1D976F53B0E9D85F79)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/zJmlEiIXR9qX3XM2ZRXhUg/zh-cn_image_0000002840747703.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=48AB0505C0B281C9BD27642B7B1337A36D31F359B49488E3E4BBD50E9C9162F8)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/ZP8RWNxQT4ypLIDIA0ImRg/zh-cn_image_0000002840627717.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=12FD43F49A0CE72F8EEEC9E42D5851C5368899E3C39578E1F782A029942D090F)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/mjn4wz6LS8-k9pR6a8ECqQ/zh-cn_image_0000002812587858.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2AEE6D13AFC3D48DF7B751E0A09D80D2016E2A1B1FF4C278FE0921E65A84B73)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/8Q2qXjMSRB6QJKtIbRB4Pg/zh-cn_image_0000002812747862.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7B8D31A68AFCAC2F4FCC45ED7B8202773999C72A6AB209792B3F7C402FDF1DE)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/KrglMjjVTPmD_cUzPLClaA/zh-cn_image_0000002840747705.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=D795F5F8A7F07FE1F38390E0BC53B030B8EA509221289EAB09F2416AE748548B)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/UPZkbQzFTS2WxXGJSUMytw/zh-cn_image_0000002840627719.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF41D54B93F6A898C49E2553F336EDA5F7698D1F63E0E9D35C216DB626AC64E5)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/LQmrL9pBRfWgZsfaYjmYJw/zh-cn_image_0000002812587860.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FF0258ED7B47B7E35764BD0125ACC66CD5E38F755400F9BD286A9934513A39E)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/-Q6KGAMTQqONbPm-iwTDIA/zh-cn_image_0000002812747864.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=009189929F8E09669A25377D909E04E95456A3C50F0A0206786F7659029EC1B3)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/rf5ARx4RTYSyyls2V54RBg/zh-cn_image_0000002840747707.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=33B9DA71180E9A41BB94631179A59BDCE5BFF3F7979F6A99EFB4D1E661757835)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/6ouLuiymSKW65XSFuHDIWQ/zh-cn_image_0000002840627721.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B7EB1FB16A59AA5DE33C0F633BBE3F72F41CF41011F7D3010F530326C3F878A)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/49-nvQH-TxOeRW_tJ4UEzg/zh-cn_image_0000002812587862.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1F4BF2BA0EE57C56D3F02D3194428F7AE6D76210CE9A6CBBFB7B129F258920A)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/IIeofyuOR0yObfmlJZ-I4g/zh-cn_image_0000002812747866.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=6747BC1B76AE2699C2C9D2CCEB1A14F61E4B51CD02DC7DDB86597F785BB80056)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/p9RjPmKFQb6-dQ-7knl4vg/zh-cn_image_0000002840747709.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=92F3701BA3162FA8907950F95F5111CE49AC0F604756FC34E884E3D089459C8F)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ZOe0aHzgRSmkW54UPlp4uw/zh-cn_image_0000002840627723.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB2BB39E0B14BB6329090528A409B9BA577060D1D46E741BC917AA308B535601)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/YXJRhQAMS1Cv9J9sCaZgzQ/zh-cn_image_0000002812587864.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF87ADD834954026CD0A9DD088F3DC258FE2828C4F2C01DFBCAE7FEE9CA45430)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/FskkKnnpT0m0u2T6sPSUAw/zh-cn_image_0000002812747868.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECC508AB209A8D1B007626BC4B3F8F491986A042FAB9AE5FCE190C49EC3232C6)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/s8iXnib7RHWr-hDBBB5vbQ/zh-cn_image_0000002840747711.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=57D60FDE2CB41A231F8D656DE43BF652749707206EF1E3921FAA1E10C1C10B78)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/OPprgBL8S-yx_gkO1Wz0Jw/zh-cn_image_0000002840627725.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=022D20687C8D2A46B78EAFA5EA7348FA67B6A7AFBA4BF42CAA981E7EA9F39D7F)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/A7rEtwKFTGynaAbjkEQmoA/zh-cn_image_0000002812587866.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=143E8BCE6EB478DFB679C4F98ED362CF8D35AAC17DC71AB361CC0C10F22787BD)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/yb0869CxQ-2QnegrFVQv6A/zh-cn_image_0000002812747870.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=AACA15E0F1906DDDA04D30B579F7F12AEC9CEA5F39252792B6FA1651EC9D5274)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/LpK9YSZzRRGBGnVwvhNQIQ/zh-cn_image_0000002840747713.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A4D75EBD71F4696E78D53813A76F659085F0C74C7C72821D183A26A1165840E)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/pwy2XVw1T5-bv8nU9VpTaA/zh-cn_image_0000002840627727.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=A729012CF24D7E2A735CEB7EB1BD0F0BCE4B017607C79C122496012360ED31FF)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/CIbP3PgtQfauNj2jroiiJA/zh-cn_image_0000002812587868.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFD42587DFAC4940ABF24A21146ECA04785729A4E01778BD9FEC0742509AAD6)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/XAEpKlShQzeGEl_Ni5Aj8Q/zh-cn_image_0000002812747872.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6BDECDAEA2263004E92F8903E4D3E0345EFAFC87E7A632975D839C61BAB17D)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1C2n1aZ7Td6vfGiJklNjZA/zh-cn_image_0000002840747715.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3FDC8EB2D89A9718815949143131FA015E580AEBD42EAE891369147141E8CEC)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/8bmdcZU_SwGRP1VIMAS2Yw/zh-cn_image_0000002840627729.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA2B63FC135FE2D0F4D42BC72A28FAB2EFFDFA431F87524AA7AF0DF09858FD82)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/aZinajtXSJSAtlkjDx7h_Q/zh-cn_image_0000002812587870.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=8616109094B29BDB4E635A17DC9B42735D336590EB880B27E9E1E910D0E85680)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/IF0NEpz4Th6hEw5vkLuyOg/zh-cn_image_0000002812747874.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE6FC46F099F1A11A1942D0360118F78A3B0E448BB69C9EE18F77E2D58501F4F)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/_47fomQyTNSZHJu-n_sPAA/zh-cn_image_0000002840747717.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=389943ECA10FC3B5C74275A106D677A5EA1E23F31EF69B1ECC0D0A9387915B78)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/T7fbwtV5R8S6rfdMZ7GAAg/zh-cn_image_0000002840627731.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F34C07C36E68A9559C7F61B3CC6BCBD287EE3138804F082E3A7E4609E989BE)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/tLhNHfU7R-O7k8g26tPBzA/zh-cn_image_0000002812587872.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=C490DF83A36B3D8E8DF75281C6C7F179C329103ACB68C54D40076556399620AB)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9mLvL7I3SwWmrO-6IhB4lA/zh-cn_image_0000002812747876.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CBAC566DCA7ECCD1DAE1FA177CF9A62352DFE122B7A29AEA81C195FF78CCA10)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/fJZ9av_oTlWXMrlPigGJ5g/zh-cn_image_0000002840747719.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=35F4E21DB88B0DE0002F7C6DBEE67C7B823BD9467724AA68C09DF0A743DD5B5E)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/HkB4bim1SdqYl8NV-UWGoQ/zh-cn_image_0000002840627733.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=36182BB96B1CFF1CDE6C35F584DC06B85B5241550ED376E1D610E62A3E9DE667)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/2BMgpkj5QNy_2fCmhEZ96w/zh-cn_image_0000002812587874.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=95A03C6A02C26603C92D65F95F0F1AFFF9F3B332D44E6630063A01170C31241A)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/95F28hPCTaiG30XDjlifBA/zh-cn_image_0000002812747878.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB1ECD3D7CA0542B24D43123D2F89B7A238BB6A13D44854E0899779E7DA06753)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/ONcXyrhHSPeJ2Eqba0ft6g/zh-cn_image_0000002840747721.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=C38C3E634BE5A32CAA5985CE0256E25A1250FEF577B12F717A3114D40BFF6FB4)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/pdrCQzVRRQ6g9ME0Vsp7qg/zh-cn_image_0000002840627735.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=272151BF357FC12FE5ACCD0F06D757055C3B0D2AAF83BB87895C0C045F6A6404)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/CPSUeB8nTFyT03dsFr8T9g/zh-cn_image_0000002812587876.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=B33BEADBC5E73FFDCE5D0CF12AB36D9FE8396BB0874DD4C7F3F2D24CC601767F)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/P1ZbnFtPSXKzBx1OpSbPGg/zh-cn_image_0000002812747880.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DFA4EA59D391C4C264F679160843C7BA228A0AF12C00F272F39BE9C1035A115)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/G53QH8VmTbyW78KGZJznZg/zh-cn_image_0000002840747723.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E7B2B94629DE1695A3E236D497A41EBBEBE991DD08A026BDBEC94155D46837)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Kf1gmlSyTSqXUmFd06ULJA/zh-cn_image_0000002840627737.png?HW-CC-KV=V1&HW-CC-Date=20261221T083227Z&HW-CC-Expire=31536000000&HW-CC-Sign=6832EC8B7371439642148C7B5517481FA293D7B0AC1113838809F99AB989BF66)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

