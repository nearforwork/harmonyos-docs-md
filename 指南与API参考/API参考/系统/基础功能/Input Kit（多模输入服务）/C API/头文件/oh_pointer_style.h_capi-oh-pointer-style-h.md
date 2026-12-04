# oh_pointer_style.h

> phone 22+ | 2in1 22+ | tablet 22+ | tv 22+ | wearable 22+

## 概述

> phone | 2in1 | tablet | tv | wearable

鼠标光标的样式。

**引用文件：** <multimodalinput/oh_pointer_style.h>

**库：** libohinput.so

**系统能力：** SystemCapability.MultimodalInput.Input.Core

**起始版本：** 22

**相关模块：** [input](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-input)

## 汇总

> phone | 2in1 | tablet | tv | wearable

### 枚举

> phone | 2in1 | tablet | tv | wearable

|名称|typedef关键字|描述|
|:----------------------------------------|:-----------------|:------|
|[Input_PointerStyle](#input_pointerstyle)|Input_PointerStyle|鼠标光标样式。|

## 枚举类型说明

> phone | 2in1 | tablet | tv | wearable

### Input_PointerStyle

> phone 22+ | 2in1 22+ | tablet 22+ | tv 22+ | wearable 22+

```c
enum Input_PointerStyle
```

**描述**

鼠标光标样式。

**起始版本：** 22

|枚举项|描述|图示|
|:------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|DEFAULT = 0|应用未设置时显示的光标样式。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/3DmrOftWTPWfZ-qJvWznXQ/zh-cn_image_0000002826514483.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF66F20ACF858DC1B5A232B3ACC6497B22BE3E9646FF4F168824C44BE6C4EE0B)|
|EAST = 1|向东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/O4l-6FgTROmQcR-ubFpvtw/zh-cn_image_0000002798154486.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A83DAC31E8125737092CB2313F5E2B91FCF600E07E2DD8613B877D677190EE2)|
|WEST = 2|向西箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/iM5rhK8cS5O62dlyOfIZLQ/zh-cn_image_0000002797994554.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7126AB2937C77410D6939EE9AF36AB2F5C3EB9023F564DB055C6A375F0FF676)|
|SOUTH = 3|向南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/S9I04KBXTpec9uTQcQPUcw/zh-cn_image_0000002826634423.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C87180F6D66E44C37755D765B76307AD218B320F37334218FD7B223BFCE0279)|
|NORTH = 4|向北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/Q7TH_W6BR9SbXrkhdJOsSg/zh-cn_image_0000002826514485.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6B504F170B09107D6162E499085E716DC7AE56FD51112A44CCF8ED263B0E694)|
|WEST_EAST = 5|向西东箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/B6Ub_R_GS_qK9b6oOy2_5g/zh-cn_image_0000002798154488.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=860B5B10BE667C63A8907E7F1CE1EBF07D727E1846F0C0E528028B8F5503EA61)|
|NORTH_SOUTH = 6|向北南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/9M5Bp9O6RheA19hfbc2ZXg/zh-cn_image_0000002797994556.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCCF0D03A02F76F1DCFBBEE2F034FC743517AE6992F757AD9675EE4781F2A50B)|
|NORTH_EAST = 7|向东北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/JVxImJBbQeiZhFQ9Plgv4Q/zh-cn_image_0000002826634425.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B430B42754662326C5C06469513D86B10629CAA3D6919A9D973FEF81106879C3)|
|NORTH_WEST = 8|向西北箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Crxl2ToISQa8NuHZgQTv3A/zh-cn_image_0000002826514487.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8206D4B5EE59A32929A0241BE45D78AE6CE4052FA9BF5233421CE665A4DF932)|
|SOUTH_EAST = 9|向东南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/k8tyPTekSeehYhYGLn4SfQ/zh-cn_image_0000002798154490.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A474ACF869B6BCF78AE541E41E62E72CA3467473B9D95D37BA41D9E2FB4406FE)|
|SOUTH_WEST = 10|向西南箭头|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/fRMoa0NyRoqcm3ilM6TN3g/zh-cn_image_0000002797994558.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=29CDE0B3695E76258D1ACA6D6588815C7261BAA4D508E0222210595228846BC0)|
|NORTH_EAST_SOUTH_WEST = 11|东北西南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/hLUhAE0RQnesq_CFRyO8aw/zh-cn_image_0000002826634427.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D8F5D21CF67138EFF955F354781DE02ED61A1453A03F495E58CDA31F7FC3665)|
|NORTH_WEST_SOUTH_EAST = 12|西北东南调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/_aT0Hw44SpuAf4z8tpE47A/zh-cn_image_0000002826514489.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=8275CA53314F38BDBFE8E365CF2802ED8064802A97EA46483B67AA14A1623F72)|
|CROSS = 13|准确选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Uso30bniQyCF1bzIN_4MDw/zh-cn_image_0000002798154492.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEE15EC335EDB00A8012473E41D98CDB43554FD289075FFFDDC997A9A637846A)|
|CURSOR_COPY = 14|复制|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/nOkOfbQyQPSakVXTRDUE6A/zh-cn_image_0000002797994560.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3360403DB9509893C1D6C56BC6FBC9926131C1B65B6F87F1E95C5638A838EC94)|
|CURSOR_FORBID = 15|不可用|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/JOaXs9JGSmu2r5tY--M8Ew/zh-cn_image_0000002826634429.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=251FEA9433A99BF21D442DC157E836D59426B0625DB6D1F888C283BCB2927327)|
|COLOR_SUCKER = 16|取色器|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/QnmxAV3zSGmdkvQCylUZNw/zh-cn_image_0000002826514491.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7755A7E40C5D60F7F9617BB0856872D4ABF1D2F4C89672BE0E8DA9A98851F6F)|
|HAND_GRABBING = 17|并拢的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/vjSUQVmTRcO2yBsRSOVt3Q/zh-cn_image_0000002798154494.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=681A4DE870B7B53E8C048F2CD394196CDAE487DBFAF2C9D193C64892A84FC8B0)|
|HAND_OPEN = 18|张开的手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/v1WTya_3SAOYsZIBpfSaeA/zh-cn_image_0000002797994562.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3300F5E8A9D4FA5CDC2094C72FBE2638E6395EC2004E55E104AE591FEBC7179A)|
|HAND_POINTING = 19|手形指针|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/5dyGn3O5Tvqx7Yy7LB1jLQ/zh-cn_image_0000002826634431.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E259953A10D19A0F83DAC1CFDBE557515AEFFD59C967E3DB01C0C933649FBA)|
|HELP = 20|帮助选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/KuDWmyK_Qxa4iacxpqQJ0A/zh-cn_image_0000002826514493.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D8CC93307DFDEE4842F6A04BFCE5EBCF8C002122DE61FCA8C663ED6E621D42F)|
|MOVE = 21|移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/oawgVOOUR2i20Ht7oPb5WA/zh-cn_image_0000002798154496.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=58A4B3C6BEF757BD21249D95DDF95ABD477CF7E4AF3537D0C3AC1224A1C7689D)|
|RESIZE_LEFT_RIGHT = 22|内部左右调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ldVC3I9LTtSx_igL66f36g/zh-cn_image_0000002797994564.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6C3A6C2ECF6F8D24C59501C43E4C527942A4E09BC84119397381C30FE718AF3)|
|RESIZE_UP_DOWN = 23|内部上下调整|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/P6PPxCmrSya06YmyUkryCg/zh-cn_image_0000002826634433.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=873DCEA9AA5A87CD1605C68DE78391DF93B0F61655DB798449DF58A0A5258BBE)|
|SCREENSHOT_CHOOSE = 24|截图十字准星|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/b-3SLJ4_TuGCV9ZxsxSqzg/zh-cn_image_0000002826514495.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2BA0BB53C9B2E6C79F7D182E8F958DC2EEC9CCFB61C9047A0B97F7486283A6A)|
|SCREENSHOT_CURSOR = 25|截图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/BDxU1mOVS4mPNQn9jLjb3Q/zh-cn_image_0000002798154498.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=78F64875D86A3973345D652DAAC46A64881F23CAD85F5B9991BC7E68A8F6AF50)|
|TEXT_CURSOR = 26|文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/IMIHfW39RSujVzNNxMivww/zh-cn_image_0000002797994566.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=51CAE2E50F50A899BECD85C85CB09F0F83F86E1B1275306CA2580B938E6E9E04)|
|ZOOM_IN = 27|放大|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/455z6HQCQbOinfn7hN_WZw/zh-cn_image_0000002826634435.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D68305EA024FED7CC19E15E227411A0A1AA5E7ECA029FD462E4AA2663FC85CD9)|
|ZOOM_OUT = 28|缩小|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ZVOFyvfXQ6modyuxAqQtHw/zh-cn_image_0000002826514497.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=90ECAB978C686B21ED7384D747D78DD9D4B547ABAF9F7338F05224D6A0B4D9DC)|
|MIDDLE_BTN_EAST = 29|向东滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/06sBefMRQjiahUCw9qXJ0Q/zh-cn_image_0000002798154500.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E8A543192A865F2AF478DB68DCFF5711B5914ACA0A96BEA6684E88452B00F25)|
|MIDDLE_BTN_WEST = 30|向西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Tuc7lcIaQLefDA_9WEWTDw/zh-cn_image_0000002797994570.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7342F901CD894E86AE42D261807A2FF635DAADCA2E52943456FD8CA04A53C1D2)|
|MIDDLE_BTN_SOUTH = 31|向南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/tKy-v3aFQnmdJcpU_S5bgA/zh-cn_image_0000002826634437.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=41D0F44AAFB41A5A14DBC0ED9E25282FFB33B600996134EDEF9799F0E7C9CC12)|
|MIDDLE_BTN_NORTH = 32|向北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/Pcb6QHUIRnWhQSwdJsNq6g/zh-cn_image_0000002826514499.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1D09E48370E0A482806C8886A1853DBF6C8B4AF3198BD1406E7963DA2DB36E1)|
|MIDDLE_BTN_NORTH_SOUTH = 33|向南北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/Pqc9PnVZTVWQw4XbNhVWMg/zh-cn_image_0000002798154502.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A3C37332EDFD164CF4663B3C0FCA64E7B3FB0A093BFBC7A6D0C8AB4F28CBA78)|
|MIDDLE_BTN_NORTH_EAST = 34|向东北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Yyt798J0Tdumzu8gleeIuQ/zh-cn_image_0000002797994572.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82C4413E9A07B52E0441E82AD98662250238AE66695B09887E5D9B61B08FAF0)|
|MIDDLE_BTN_NORTH_WEST = 35|向西北滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/xQtxwnWpTJCbOPBW9RkDmg/zh-cn_image_0000002826634439.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F376619BC13A99D123A63CD0A0E31060B2A046DAAC18EFB72F7B21A13A448B72)|
|MIDDLE_BTN_SOUTH_EAST = 36|向东南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/957XJDE9SPS4qBnToAo4Jg/zh-cn_image_0000002826514501.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3212E740F7F494108F1F803311B83F2CA35E9CD33E8EE7494EE4401CE3699B2E)|
|MIDDLE_BTN_SOUTH_WEST = 37|向西南滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/M1zSVkvpRhSRvfahUSzZCQ/zh-cn_image_0000002798154504.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F810EAB2EB746BC4ACD3D78C6A8E5050176E3A6134D343919AA7071908F8D8CE)|
|MIDDLE_BTN_NORTH_SOUTH_WEST_EAST = 38|四向锥形移动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/6k7TcofVTOuVnDvRNJmsGA/zh-cn_image_0000002797994574.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=376181116C1BBCE4E363CC411E72A3488EAC10F926EEDDCE99F1ADB66189911A)|
|HORIZONTAL_TEXT_CURSOR = 39|水平文本选择|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/H1kTprquQeS6QS_Qnwu-ig/zh-cn_image_0000002826634441.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=675AAFBCED34FF8B77B4E86FE4E323FEAEFF1D5488F2681CA6FFA782586AD0BE)|
|CURSOR_CROSS = 40|十字光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/WSjllos9Qu2z8X9CpuhwIQ/zh-cn_image_0000002826514503.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3859CFB6032D8A64E455FD6DC62D15D7B76355815CC61659AC703CB3CC65A47A)|
|CURSOR_CIRCLE = 41|圆形光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/2-7ga5OPR4aqPBJGy_knsA/zh-cn_image_0000002798154508.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=313E0B1AEA34C01441CE32FD894BBDFC62B3F1DA3703CADE2DF2C47DA37CC5F4)|
|LOADING = 42|正在载入动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/vxf9vlX5RB-jBbZQLCQrpA/zh-cn_image_0000002797994576.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD98928D9ACFB353AF11F47606ECEA0DC07DFC1B1AAA04E78961D4A6B57EC34E)|
|RUNNING = 43|后台运行中动画光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/2dOkGWQ3Sqqkj2Ldm8Z5QA/zh-cn_image_0000002826634443.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=45AFF736D8AC84958FFB37E8A6E014DF64B0D2756C14612CEC6E904060E543F0)|
|MIDDLE_BTN_EAST_WEST = 44|向东西滚动|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/ficg0ezWTTeCntLuihehXg/zh-cn_image_0000002826514505.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B534831F6373563EEF7D30859182DA4F3A0F391C807080FF6C2F2D03348C28C)|
|RUNNING_LEFT = 45|后台运行中动画光标（拓展1）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/5t2EmU8RSBKw3s-ae8NOog/zh-cn_image_0000002798154510.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=515B0AF436FC50FC549302C4ED456FFCAA6818BD8EB5E06709D731DAAE829157)|
|RUNNING_RIGHT = 46|后台运行中动画光标（拓展2）|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/B4Ec14vMQ4iBdFeuKRG1Nw/zh-cn_image_0000002797994578.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A370DFB782B8B764C08367D0228AA9F89654BDFE2B16B1CCCE2FF2F427AB68E6)|
|AECH_DEVELOPER_DEFINED_ICON = 47|圆形自定义光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/WWC0rYUkS7-B9O-jBpzHHw/zh-cn_image_0000002826634445.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A19C1ADF5DDAFB028076812A526696DEDC70E6BBB06F39BE782101D80EAA4385)|
|SCREENRECORDER_CURSOR = 48|录屏光标|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/7o1O5-inTkyC0tV5Az0iog/zh-cn_image_0000002826514507.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C242451B6363E54C9C4BC9FAD7BDDA689BCF85F16F663DDB1F9C03C61C24060)|
|LASER_CURSOR = 49|悬浮光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/gxcSjZeGQNGBFwdsEEZuQg/zh-cn_image_0000002798154512.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEA26AF8B70D398ED2FB96F1CEA4F9E4D9DB89E10DB91B5B8BCC7083BD988D74)|
|LASER_CURSOR_DOT = 50|点击光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/9wldpyisSnCBzFoVOoR3vw/zh-cn_image_0000002797994580.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA63A00A30D5370B8A0F29F3D398BE8AE6E31BD3204D74AEE126A385F37861B3)|
|LASER_CURSOR_DOT_RED = 51|激光笔光标。手写笔进入空鼠模式时使用该光标，无法直接设置。 空鼠模式支持通过手写笔在空中转动来控制屏幕上虚拟光标的移动，并借助笔身按键实现上下翻页功能，用于演示PPT、隔空操作等场景。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/6mUIvixrSrm4aB5gY6c5Bg/zh-cn_image_0000002826634447.png?HW-CC-KV=V1&HW-CC-Date=20261130T072830Z&HW-CC-Expire=31536000000&HW-CC-Sign=566B845BBB9C51C233B010238B7500329AC4DF0762D938EB90865E8DE36B4FBD)|
|DEVELOPER_DEFINED_ICON = -100|自定义光标，开发者可使用[OH_Input_SetCustomCursor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setcustomcursor)设置自定义光标，不支持使用[OH_Input_SetPointerStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-input-manager-h#oh_input_setpointerstyle)直接设置。|自定义光标样式，通过接口设置。|

