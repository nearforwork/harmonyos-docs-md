# 三折叠应用开发

## 概述

华为推出的"三折叠"旗舰折叠手机，拥有三块可联动显示的屏幕，且三块屏幕均可折叠。相对于直板机，三折叠设备有以下明显特点：

* 设备屏幕尺寸可变，具有不同大小和形态的UX界面。

* 具有特殊的折叠状态和交互事件。三折叠具备折叠的能力，共有9种折叠状态，具体描述可以参考[设备折叠能力](#设备折叠能力)章节。

* 不同折叠状态下，可用的相机，相机的位置会发生变化。

三折叠主要产品为Mate XT、Mate XTs及Mate XT 2：

* Mate XT、Mate XTs常用的三种使用状态分别为：单屏态（F态）、双屏态（M态）和三屏态（G态）。
* Mate XT 2新增多个折叠形态，常用状态分别为：单屏态（F态、N态）、双屏态（LM态、RM态）和三屏态（G态）。

|产品名称|示意图|
|:------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XT**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/ab3bF3D3RrW0hxmgOEt4sg/en-us_image_0000003600141756.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CFC575FB32C6DE55C1A753430BE28B2D75DAF5EDD9DD7E72B45C6DB4251C487)|
|**Mate XT 2**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/AQkhDBSlS-uSLDmQ69GThQ/en-us_image_0000003600201298.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF0EA59B92A4D077D45621340238FED288A9850B63A495D3B07C8EA34EC5161)|

> 说明
>
> 本文聚焦于三折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

### 屏幕规格信息

本章节以Mate XTs和Mate XT 2的常用屏幕形态为例，介绍三折叠的屏幕规格信息：

|产品名称|设备形态|屏幕规格信息(宽*高)|示意图|
|:--------|:----------|:---------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|分辨率(vp)(向下取整)：350*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/DMA1pq2hSxGg8CpJWbQU6w/en-us_image_0000003600081810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=10B2CE37B94BF4667D7F7263D9597558420569DB340A7850D532EA9EA9406C3C "Click to enlarge")|
|Mate XTs|单屏态（F）(竖向)|分辨率(px)：1008*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/7MXJCjJtThKPdgEw5v94bQ/en-us_image_0000003600081810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=8399D582065B45846A7E74085676281FDF38250EEE9980DFA6FEE9A727338F5E "Click to enlarge")|
|Mate XTs|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/YdL-HnnRSWOHbFoAgIlEqg/en-us_image_0000003600081810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ADFFFA2C3462B19E21737C092D62ED5040EE8676B29C0A3A06857714C7A6EF7 "Click to enlarge")|
|Mate XTs|双屏态（M）(竖向)|分辨率(vp)(向下取整)：712*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/AafwtC4mT8u6vIhfaHfusg/en-us_image_0000003600141757.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A0CFFA4516C1DC75AE2DFFF2EE4031B99B773FC9542AAF20ECFD9C76CFFE47B)|
|Mate XTs|双屏态（M）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/rfXIkG2PS8WZnG5NhHcWbQ/en-us_image_0000003600141757.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E49C0BB33DA3A82F6989A701436618DD20382E74125ACEAA91E4623FE2B5FB6)|
|Mate XTs|双屏态（M）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/CjAL8qe4ShiYMaGT8FJj6w/en-us_image_0000003600141757.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8D4A3EE966F7845557F68D44DBF29DBF5AFFB7A2F9753F450EAADE6FE50D5FD)|
|Mate XTs|三屏态（G）(横向）|分辨率(vp)(向下取整)：1107*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/jdaF72xGTBezOlhl7e3DCg/en-us_image_0000003600201299.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BF0F085CF30526108C46FB84769395E77B337CBB65A5E7DC54C9572080CD8B0)|
|Mate XTs|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/_mARkUKTR3aKZeI6KYK0xA/en-us_image_0000003600201299.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1712F648565EA99A5E113C586C1F33C07828AD377521C43BB301502A9BE8BE41)|
|Mate XTs|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/B4xKkuqfQum39nvVrlG3DA/en-us_image_0000003600201299.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F1B3C245E9AD8CA2BC670A39EBA2C042781B98E761DEB09CDBBA3B6BDE263E3)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(vp)(向下取整)：380*814|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/ei5MQGWfQbCwqzdH1GStCQ/en-us_image_0000003600081811.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=46FB368956346C7D29D749054134BDB7D86EBCF7102F024F5B060E31EAD7CE6D)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(px)：1140*2442|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/t9-3vmDTTd-0T12q4p7kCA/en-us_image_0000003600081811.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DFD0F18651606A2D45A258FC7BC2987324ED982B40AE2484AA6B2E85E0AC264)|
|Mate XT 2|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/YeZ6ZhA_SIe2VZEdNYPYmA/en-us_image_0000003600081811.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=78BE136A357583127AEFA65387B761D907DE599AB74B31BAED6F49006D5F437A)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(vp)(向下取整)：378*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/OnJSb_dZSu26ZRpzUVSs-A/en-us_image_0000003600141758.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F12AFE9A2086BC92BB7BB941188E57D18ECCCC579766B460F6E6C3659F8344A)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(px)：1136*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/uCQ1WoBCRYq-6gS6I7Am3g/en-us_image_0000003600141758.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F0008BED1C3966C123228D488A3AD545611341AB1407B2461E39850CDAEF3ED)|
|Mate XT 2|单屏态（N）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/YXWONf7lSJSZFWoOf3zgLA/en-us_image_0000003600141758.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=95617D625BB5285172E8D221C5750F3E8BEAE2338109D6EDD5FE777C760A14A0)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(vp)(向下取整)：709*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/C4U-PRbhSMmQP5B7ylzyYA/en-us_image_0000003600201300.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5455F9131D2E116E8E01DD88D1DEA915D937516DD2F0F6C4A3E4272040FCE6D)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(px)：2128*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/V51gzIcyT_a99UYFs26eQw/en-us_image_0000003600201300.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03AAFAC388CA4047B4C38D538833089984EAB8D4EBD6209E8882911811FE6FA)|
|Mate XT 2|双屏态（LM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/9N0DE90YSp2z7nh_qAdQ8A/en-us_image_0000003600201300.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFB4D5D873B6CAA58340869E0086A0EEFF2B2457C179EFEC758DCB95ADB536F0)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(vp)(向下取整)：682*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/WFRuf_1MR52jKk5i5Sws_g/en-us_image_0000003600081812.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=65A1915500965E1DE8D0019E458A1B85FF9A436859C0AAD16B2D3012DC609D1F)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/vzr9YKnORFGq-RGSvl6rQw/en-us_image_0000003600081812.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA4CB9D41269B9C4CBA3AFF4A8DC67EB96FDDB16D78EBDC45E2CA9519AB0446F)|
|Mate XT 2|双屏态（RM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/aGUj0LYUQduNnhNEKf2Xeg/en-us_image_0000003600081812.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65A2C24C3BCF87C3BA24C3C220BEA06F44A59BF32A0AC9E97BBC3EFF36B730D)|
|Mate XT 2|三屏态（G）(横向）|分辨率(vp)(向下取整)：1061*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/l01ldDU5SpGsJMsu9B3efg/en-us_image_0000003600141759.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=D453D687D6BE8D7A92E806C051F05702D81095DC60139305A0CE3395756A933B)|
|Mate XT 2|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/zjl62zK_S26mR7aJaDSoDg/en-us_image_0000003600141759.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=364B45E3132AAFA8F0AFDF7ACD4F795B469F5B7ACDDA8C9E18519C378C5E0661)|
|Mate XT 2|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/g6Xnb33sSE2hgh8GRMlp_g/en-us_image_0000003600141759.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C2606EFB51198F9370A064117176C722E3FDE47AE5DBB0F7FE76D67CF849842)|

### 相机硬件信息

本章节介绍三折叠的相机硬件信息。以Mate XTs和Mate XT 2的相机为例：各形态下均配置一个前置相机和一个后置相机。

|产品名称|设备形态|相机硬件信息|相机硬件信息|示意图|
|:--------|:----------|:----------|:-----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/dOc1Wy3pQUiQ_j0674NqTg/en-us_image_0000003600201301.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=188620DA540330C7203AA856CAB600D42F1641F3424A6AD5C5D7C4E10581206A "Click to enlarge")|
|Mate XTs|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/e11RVhNoTcu0vTlPM3QpVg/en-us_image_0000003600201301.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A55562068E45F635079E29D41BA1E0DB26038C0E4C57E69152F2DD38E2164510 "Click to enlarge")|
|Mate XTs|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Y_CzoKNlQCGwbr3mdtWBIA/en-us_image_0000003600201301.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA4C8331D8FC7DA38FE90A23C00A87384AE34A6029F5A6EDF89E8560D243FFCF "Click to enlarge")|
|Mate XTs|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/9qrNZkicQcWrNU8pyt7uAg/en-us_image_0000003600201301.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=70D064979F7BEE7611E51C3B18E1CFA52ABF9485B2B5E5E87793345D0BF39771 "Click to enlarge")|
|Mate XTs|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/wJw8jSd8RayN-XN8-Q0baA/en-us_image_0000003600081813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=839335656CC9F20D40B181FB9CABB1493AD3330C13662A34D9EED771E2344B70)|
|Mate XTs|双屏态（M）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/R-f6wLXXST66wlt5xoXqYw/en-us_image_0000003600081813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=39721E1C097BF1B64ED6B795B40C7421CADBD9BF9E96EA7CBF187E9144BD9C8F)|
|Mate XTs|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/q6togDGRRGyxHMLhifml1Q/en-us_image_0000003600081813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=3857C2A5BB81EB8123B947EFA5662E564DF4D044E84E23DDCE8F13640A7C4011)|
|Mate XTs|双屏态（M）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MCyoKyv5Sp2Jp_4fs3ZLwA/en-us_image_0000003600081813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=502D305B92E6CB7FC2148A83C3F29C48FA0E380CAB8748F4AC59BCD20396DA2A)|
|Mate XTs|三屏态（G）(横向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/mA1DCLH_RsmaP4PdFbCkrA/en-us_image_0000003600141760.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=59CE9DE7944A657E82BFA4B9EDCD74417422A61603D25EDBA892818D1FDEAA76 "Click to enlarge")|
|Mate XTs|三屏态（G）(横向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/OaMYCV43Rfev5QaLGaZ1Og/en-us_image_0000003600141760.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68202CAC0BDE0F06210A5B1E94A55627B1966EC389E89B62EF78AE5185A5023 "Click to enlarge")|
|Mate XTs|三屏态（G）(横向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/BvSJFpIDT2u0NI3MR-rahg/en-us_image_0000003600141760.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA43AABEA689A9ED8B555A2732CDC9B14048046A4E7FDDB6133FA25EFACE6943 "Click to enlarge")|
|Mate XTs|三屏态（G）(横向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/YPW9wiptSsOwCydn1koqMA/en-us_image_0000003600141760.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=288FE6CCCE4A9FB3B16A0A3EE1A86D9BB424C19D5D789220201C646822A593CC "Click to enlarge")|
|Mate XT 2|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/KnW4Rzu1RW2NO4dMvBgt-Q/en-us_image_0000003600201302.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=44C3C8CAEEDC35F1A7A1E5C7813C5DCE2F5F9FF58BC62621E540EFF2A65CD9DB "Click to enlarge")|
|Mate XT 2|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/lyszdNGOT5ybFAeUFL-6Ww/en-us_image_0000003600201302.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BF78CDEE2F154C9E1088265A61D6A6F8FA776D2029C56E076FBE91432DE52C7 "Click to enlarge")|
|Mate XT 2|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/jd2WJhZcTROPxTLFTYP6MQ/en-us_image_0000003600201302.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1580F45B20211B21F7846742472B55A3A2604499354FF0C94C20FE7219FAACB "Click to enlarge")|
|Mate XT 2|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/TtiuX0N0RyKpX-2wZ78xFg/en-us_image_0000003600201302.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F44C907376384E1C4E879BEBB5204C664F7006795423B0A7467AFFC20087FEFD "Click to enlarge")|
|Mate XT 2|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/uVhbfwgqQqu2GWZWmE1h_g/en-us_image_0000003600081814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B31F70BA974C6EA9B697F88885B14CFE3F1BA5A7471D9E5670879E48FEF46E55 "Click to enlarge")|
|Mate XT 2|单屏态（N）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/tAJ9Yyt-Qv6xfTAdVWWCkg/en-us_image_0000003600081814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D43B0C85569547B4756DB6EBE8C89E8ECA4C3D3840617F8590917E073A33D38 "Click to enlarge")|
|Mate XT 2|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5-oRovxeRH-1DQV03eyjvQ/en-us_image_0000003600081814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBD5493A8287F061608B799B680CFA66EE5E1A81C160E262CB9F8A94EDF5F1ED "Click to enlarge")|
|Mate XT 2|单屏态（N）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/2UBk5oXWQ-G6T1njcAuudQ/en-us_image_0000003600081814.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4612C99300643B0C64F7B76EA6C9B2C83DBDEDD3003136EE1E867FF599EA2DE "Click to enlarge")|
|Mate XT 2|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/vjCNRobSSNC4GAgh2lo2oA/en-us_image_0000003600141761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1FB73C9DF6DDAF5CCBD137EB4E5CFBCE2A9B06B25E64C4DBD2461A9EAB1EE82 "Click to enlarge")|
|Mate XT 2|双屏态（LM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/w-jCf_GFRz2fkjXqO4TvLg/en-us_image_0000003600141761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7545C476EC101D0B7A8628A2C4CDD517E175BDEE069F76C97358108C595125 "Click to enlarge")|
|Mate XT 2|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/NrzPJiBsTZe0Tui91TdeyA/en-us_image_0000003600141761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=236A015B29D6224446CF1F8B8C4702147E668C54F833FABF52B35FE9EAB66A67 "Click to enlarge")|
|Mate XT 2|双屏态（LM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/btAOh9NpQcmor6k2s7bqWQ/en-us_image_0000003600141761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=584C6803960400DB7235E7F9C53DC203ADEEAD0C1E8E39F7C25358D3F5AE053A "Click to enlarge")|
|Mate XT 2|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/r00Cqa_QRuC2qqIVw78F_g/en-us_image_0000003600201303.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=51AB3F6EB7375CD11BFB31EDBE95CBB3FA85582D6A031BDB9A71EF4BCCF8342B "Click to enlarge")|
|Mate XT 2|双屏态（RM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/tQfKMRQKQgOkAPANxLDugg/en-us_image_0000003600201303.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=33DE67C87A2A00D331FD2EB0BBD743BB9FB4891F1A637EBA1996295F46316914 "Click to enlarge")|
|Mate XT 2|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/gWOp_9sJR0yHtCbh4Y5CQw/en-us_image_0000003600201303.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CD75BA4C6F458AEB1637CE965015A9C4FFE2E6B64A7BCC034636AFDE0D8FFF4 "Click to enlarge")|
|Mate XT 2|双屏态（RM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ZqiZgB-MQ_mCihvirSEMCQ/en-us_image_0000003600201303.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C96CCADF17F812C6ED5FFB796F0697EBF098C29F3129930A8B63DBD262C1D7 "Click to enlarge")|
|Mate XT 2|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/oPwYFvBpSWOZAW259STEUA/en-us_image_0000003600081815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E45172D0D0CF59827B1DE2848CDB3D5CA22F4FA7644DF4A892BD2AACD674D279 "Click to enlarge")|
|Mate XT 2|三屏态（G）(横向）|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/WKFd6Uy6RECgJnX5Awd3EA/en-us_image_0000003600081815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9435723C2F70AA195FC85ABE1DA0384A29E49C4F1C14615C3FDE103168D0CD1 "Click to enlarge")|
|Mate XT 2|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/TmrFRVNUROa_RhY2dyiZYQ/en-us_image_0000003600081815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F091D337CAA61941A8DC8674602CAF4CF5C1AD705942731653E8426D9712B4CD "Click to enlarge")|
|Mate XT 2|三屏态（G）(横向）|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/FeI_vg1uSKW1Oa-raYxi0Q/en-us_image_0000003600081815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=52D938F69A30A8E7A5EE2CE5E5DFCEADDC3F86D449F806360BD9FCDD95B0C93F "Click to enlarge")|

相机预览流旋转角度=（镜头安装角度+屏幕旋转角度）%360，在设备状态改变后（如横竖屏旋转）需要重置相机预览流，更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。
> 说明
>
> Mate XTs的双屏态（M态）及Mate XT 2的RM态下，前置相机功能可用，但由于设备开合角度和用户位置的限制，成像效果或使用体验可能不理想，因此不推荐在该状态下使用前置相机。

### 设备折叠能力

三折叠屏拥有9种折叠状态，在不同折叠状态下展现出不同的特性；可将其理解为左右两块双折叠屏组合而成，左右两块折叠屏各自包含3种折叠状态（折叠态/展开态/半折态），整体即为3×3=9种折叠状态。

通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。通过[display.getFoldDisplayMode()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfolddisplaymode10)接口可获取折叠设备当前的屏幕显示模式，返回结果可参考[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)。下表以Mate XTs产品为例，展示了三折叠的折叠状态和属性。

|[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)|[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)|效果图|
|:-----------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FOLD_STATUS_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/XRttq3uFRMmnRkXK4nxtVQ/en-us_image_0000003600141762.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=63DA3FD74F2B7796DD551CC9ECC3AC2A0F30C543BF6D08A278A04DC9D37DB485)|
|FOLD_STATUS_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/83BMADlcTZeNlY5Jgnq-3A/en-us_image_0000003600201304.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8118FD0AD89544297FE16FDD3BA2773C8BE8AE00E659786317AF9B6683D18BF)|
|FOLD_STATUS_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/E5WIDuQLSqKjiVbjfnhNuQ/en-us_image_0000003600081816.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DA162A93F664FFFCC67F99BC9EFFC6DB916C2014A961B1131B10AC03248C3BA)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/OldVD19lStinJgMFSD1tew/en-us_image_0000003600141763.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=109D3191E2C7C37B1D632451ADC8955FE72F9BD1E323BF6095D72503E6A168EC)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2xzZl9W1R_Ws2guoVLiPkQ/en-us_image_0000003600201305.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=411275A083CADAC3749740130FC83B88D6B8BA14DE531A2C221E7EE8B1E240A0)|
|FOLD_STATUS_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/jo-Ae8ebRXiDFkRTNPchKQ/en-us_image_0000003600081817.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B688B852A68906B60D297CDFBB77DD8FD5672193F424791BE670BAE6C3AD62)|
|FOLD_STATUS_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/krmjmA5FQx-FUPhpYzGjhg/en-us_image_0000003600141764.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=9947BFD9100A08C7AC4C28073B9908AB1672D22E4B8EB0EEDC53A79B5AA6B075)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/RlTgnwxOTX-N8W2IhGmn3A/en-us_image_0000003600201306.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7DA47D885C4CD9A9FD33469B52EAD8C3DE7BEAF8BC658B7B9DC387A1913AFC0)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/7H0EcBtiSY2K9FEwQIBNdg/en-us_image_0000003600081818.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0458356866664CEF1D85EEE4871E2584AC3B5E269605AC725949554EBB2979F)|

> 说明
>
> * 布局适配应优先基于响应式断点，而非设备折叠状态。统一通过横纵向[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#断点)判断页面布局，确保在不同屏幕状态下实现一致的响应式表现。切勿直接以设备折叠状态作为布局判断依据，避免因设备差异导致显示异常（如Pura X的FOLD_STATUS_EXPANDED状态对应的是展开态，为直板机布局；而三折叠的FOLD_STATUS_EXPANDED状态对应的是双屏态，应为大方形屏布局）。
>
> * 仅悬停态等特殊场景可针对性优化，此类场景可借助折叠状态实现专属布局设计，效果可参考[典型悬停适配案例](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141#section12307164615117)。

## 创新与体验提升

### 交互跟手

三折叠的双屏态和三屏态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双屏态和三屏态下的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹窗和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿**：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，适应性调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/j8d18M8IQg-ab7YbOGzYSQ/en-us_image_0000003600141765.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD37F034923A0A526AF55C575A6990A682AC1461BAE81EDA4E4965E1D6D940E6)

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框**：为了减少用户操作路径过长的情况，在双屏态和三屏态可通过跟手弹窗进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/8uegllNbTuGCk9CnaPbDJg/en-us_image_0000003600201307.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=081C2F2FD74BBA9783522A6E45178154072DCCFB9D175330D3E375945F119DA4)

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态**：在单屏态，半模态窗口通常从屏幕底部弹出；在双屏态，建议窗口居中显示；而在三屏态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType枚举说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手弹窗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/kw2nWfRzSyGiQAFt6jiCZQ/en-us_image_0000003600081819.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=449EA3B2205F44E84A2CBCCEB2061A223E57822A59D0E1049D7FE46C89B5F65C)

### 悬停态适配

Mate XT系列在双屏态下可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/PA47V_E0QMms1qPxIla30w/en-us_image_0000003600141766.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2606287C372DCD651F08DE8C39E819895A8D6AE7FEA274FEF1DB5EE8D550DAEF)
> 说明
>
> 由于硬件形态存在差异，Mate XT 2不支持悬停态。

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如三折叠设备在单屏态、双屏态和三屏态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#开合连续)章节。

### 悬浮组件

三折叠设备具备单屏、双屏、三屏三种形态，借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配双屏态和三屏态的分区操作，同时保障单屏、双屏、三屏形态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/3g2oP18lTBGsRAGJiexYCQ/en-us_image_0000003600201308.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BFC92FF9A35AE27616BE3B4D29B7218B03C5D3671DBF57DD3B62A64DCDD4DDF)

### 视频适应性沉浸

三折叠设备具备单屏、双屏、三屏三种形态，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用适应性沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#视频适配不同尺寸屏幕)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/s4Z0QMkrR9a4gcaUjWzLhw/en-us_image_0000003600081820.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=86C722B407CD749808B6BEEF7B68C76C076B6DFE0E6EDBC14649A6735BFB370F)

### 手写笔适配

三折叠的交互方式主要为触控屏，常见的操作有点击、双击、长按、拖拽等，应用可根据这些操作进行功能适配，详情可参考[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)。

Mate XTs及Mate XT 2产品搭载手写笔，支持无感连接与低延迟传输，开盒即用，适用于全局批注、提笔速记及按键遥控等功能场景，实现流畅自然的书写与交互体验。系统提供的[Pen Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pen-introduction)能力，可助力开发者灵活接入手写套件、全局取色、一笔成形等接口，提升书写交互的扩展性与创作效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/OOmscky5Sumxgq4SXrk97Q/en-us_image_0000003600141767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAC302CAFA57FE8B5C23D3D15E2626CA2284B63DAA90DA351271411C2F56A274)

### 键鼠适配

除触控屏交互外，三折叠还支持外接键鼠进行交互。以Mate XTs产品为例，键鼠交互事件的适配应包含：

* 鼠标悬浮效果：三折叠设备中，应用内可交互UI组件建议适配鼠标悬浮效果。开发方案请参考[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#交互归一)进行适配。

* 键盘快捷键：应用需支持常用快捷键响应，提升用户操作效率。开发方案请参考[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#交互归一)进行适配。

> 说明
>
> 外接键盘时，系统默认提供ESC按键事件，若应用未监听ESC事件，则返回上一页。onKeyEvent事件是默认冒泡的，在其回调方法中，若按键事件已完成处理，建议返回true完成事件消费，避免事件继续向上冒泡，造成上层节点重复响应，导致按键事件被触发多次。

### 焦点导航

三折叠设备接入键盘与应用程序进行间接交互时，建议将页面中可操作元素设置为可获焦状态，并配置获焦视觉效果，清晰指示当前焦点位置，以保证交互体验。开发方案请参考[焦点事件](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#焦点事件)。
> 说明
>
> 通常情况下，三折叠设备以触控交互为主，可通过[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#section088812013815)完成基础适配；当外接键鼠时，可额外适配鼠标悬浮效果、键盘快捷键及焦点导航，完善多输入方式的操作体验。

### 全景多窗

[全景多窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro#全景多窗)旨在帮助用户高效处理多个任务。通过全景多窗，用户可以突破物理屏幕局限，在同一屏幕内并行运行多款应用，实现应用间快捷切换，提升操作效率。以Mate XTs产品为例，该产品三屏态横屏状态下拥有更大的显示视野，具备更强的信息展示与内容承载能力。可依托全景多窗能力，充分利用大屏空间优势，最高支持三个窗口同屏并行运行，助力用户一边浏览资讯、一边编辑内容、一边沟通办公，多任务同步处理、互不冲突，实现办公、娱乐、日常操作一站式协同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/dUZurHdTSrG0JLaxDfLDyw/en-us_image_0000003600201309.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=14A4C70EC3AAEBDB80F2B35105ACD67ECF5E6188FE9D2E06B6E09171FBFA7CAB)

## 设备常见适配问题

### 截断/留白

**平板布局正常，但是三折叠G态布局异常**

问题描述：应用页面在平板上显示正常，但在三折叠G态下出现图片过大、字体偏大、画面拉伸/压缩、界面留白等布局异常。

可能原因：开发者使用"deviceType === tablet"作为lg断点布局的判断条件，仅适配了平板设备，导致三折叠三屏态无法匹配正确布局，出现显示异常。

解决方案：UX布局应依据窗口尺寸与窗口形状判断，而非物理设备类型。同一套UX布局需在不同设备的相同尺寸窗口下保持一致：三折叠三屏态与平板布局保持一致，双屏态与双折叠展开态布局保持一致，单屏态与直板机布局保持一致。建议使用断点方案替代设备形态接口，实现统一的UX布局判断逻辑，详细说明可参考[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#断点)。
> 说明
>
> 三折叠不同折叠状态下展示的页面布局，统一使用一多横向断点进行判断。下列方式不推荐作为判断UX布局的条件：
>
> 1. deviceInfo.deviceType：通过设备类型区分UX布局，会导致同一种UX布局无法实现一次开发、多设备适配。
>
> 2. display.isFoldable()、display.getFoldStatus()、display.getFoldDisplayMode()等折叠状态接口：该类接口无法区分双折叠、小折叠、阔折叠与三折叠设备，扩展性较差。多数折叠屏开合过程中出现的布局异常，均是直接以折叠状态、折叠显示模式作为布局判断条件所致；不同折叠屏即便处于同一折叠状态，屏幕实际属性差异较大，若共用一套布局易引发显示问题。

**展开态应用启动页面未铺满屏幕，出现异常布局**

问题描述：在折叠屏展开态启动应用时，应用的启动页面未铺满整个屏幕，出现白屏区域或者启动页被截断。

可能原因：应用未配置增强启动页。

解决方案：应用需要[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)，配置后启动页面中的背景、图片和图标等资源能根据窗口大小适应性填充，保证启动页面在不同设备形态上正常显示，配置中各标签的说明可参考[startWindow标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#startwindow标签)。

### 异常旋转

**三折叠G态仅支持竖屏，无法旋转**

问题描述：三折叠设备在G态下，页面仅支持竖屏展示，无法旋转。

可能原因：开发者通过判断双折叠设备的折叠状态为FoldStatus.FOLD_STATUS_EXPANDED（展开态）时开启旋转支持，其余状态默认竖屏；但三折叠G态对应的折叠状态为FoldStatus.FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED，与双折叠判定逻辑不匹配，因此无法触发旋转，仅能竖屏显示。

解决方案：应用可使用[跟随桌面的旋转策略](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#跟随桌面的旋转策略)，通过修改module.json5配置文件中的orientation属性为FOLLOW_DESKTOP解决该问题。

**折叠开合过程导致屏幕显示方向变化**

问题描述：三折叠设备在默认使用、未主动旋转屏幕的情况下，进行折叠开合操作时，屏幕显示方向会自动发生改变。

可能原因：三折叠设备在不同折叠形态下，即便屏幕旋转角度一致，系统对显示方向的定义也存在差异。

解决方案：开发时需留意三折叠不同折叠状态下默认显示方向的差异，避免因方向判断错误，而引发页面布局或功能异常。

|**三折叠屏幕折叠状态**|单屏态(F态)|双屏态(M态)|三屏态(G态)|
|:-------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**效果图(充电口朝下)**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/AMuqBIOdQPaRCnLZWFKEGA/en-us_image_0000003600081821.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2674FC9F017ADA7B62CD49D489062A147A6924862FF5640FAA5C62C913C3FF4)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/E84XevloT6ygw7captc_wA/en-us_image_0000003600141768.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=060C9828A3B48499A9532AEF4B1BD1942A6D99D4B0404BCE46EA16407176190B)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/oqWpv6VCSi67yvMtaFbi3A/en-us_image_0000003600201310.png?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4DBA916A1889B7A9B32F1837649789FECF9DD3C6ABDF464AD24BCEE5942BF24)|
|**屏幕旋转角度([Display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#display).rotation)**|0|0|0|
|**屏幕显示方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))**|PORTRAIT竖屏|PORTRAIT竖屏|LANDSCAPE_INVERTED反向横屏|

