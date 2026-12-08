# 三折叠应用开发

## 概述

华为推出的"三折叠"旗舰折叠手机，拥有三块可联动显示的屏幕，且三块屏幕均可折叠。相对于直板机，三折叠设备有以下明显特点：

* 设备屏幕尺寸可变，具有不同大小和形态的UX界面。
* 具有特殊的折叠状态和交互事件。三折叠具备折叠的能力，共有9种折叠状态，具体描述可以参考[设备折叠能力](#section15762231134610)章节。
* 不同折叠状态下，相机的可用状态及位置会发生变化。

三折叠主要产品为Mate XT、Mate XTs及Mate XT 2：

* Mate XT、Mate XTs常用的三种使用状态分别为：单屏态（F态）、双屏态（M态）和三屏态（G态）。
* Mate XT 2新增多个折叠形态，常用状态分别为：单屏态（F态、N态）、双屏态（LM态、RM态）和三屏态（G态）。

|产品名称|示意图|
|:------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XT**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/P6yjJeEVRa2E5u7xXuAU_w/zh-cn_image_0000002800525956.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=3135B4F6BA2840DB2CD8E815DCA5EE187868495FF085FA35215599D9749B0155 "单击放大")|
|**Mate XT 2**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/J2yZKHifQvWxQodWYvueUg/zh-cn_image_0000002800685898.jpg?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4791732BBA827A95011EDEF61133995026F044206402F11543EDD5B373A15677 "单击放大")|

> 说明
>
> 本文聚焦于三折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

### 屏幕规格信息

本章节以Mate XTs和Mate XT 2的常用屏幕形态为例，介绍三折叠的屏幕规格信息：

|产品名称|设备形态|屏幕规格信息(宽*高)|示意图|
|:----------------|:----------|:---------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XTs**|单屏态（F）(竖向)|分辨率(vp)(向下取整)：350*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/tIhGpcGfSCKFVJ6W7vG1eQ/zh-cn_image_0000002829205735.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C351B7834E2BDB9D32272EB05F65101E09B71C0808B327271C73B81F77BCA61 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|分辨率(px)：1008*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/tIhGpcGfSCKFVJ6W7vG1eQ/zh-cn_image_0000002829205735.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C351B7834E2BDB9D32272EB05F65101E09B71C0808B327271C73B81F77BCA61 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/tIhGpcGfSCKFVJ6W7vG1eQ/zh-cn_image_0000002829205735.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C351B7834E2BDB9D32272EB05F65101E09B71C0808B327271C73B81F77BCA61 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|分辨率(vp)(向下取整)：712*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/FaGo13o8RTC54qbuKwZJJA/zh-cn_image_0000002800525948.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA473D4964DD12155FE6C6DBC965F6B3F95184E70F0569503003417AE8268F96 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/FaGo13o8RTC54qbuKwZJJA/zh-cn_image_0000002800525948.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA473D4964DD12155FE6C6DBC965F6B3F95184E70F0569503003417AE8268F96 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/FaGo13o8RTC54qbuKwZJJA/zh-cn_image_0000002800525948.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA473D4964DD12155FE6C6DBC965F6B3F95184E70F0569503003417AE8268F96 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|分辨率(vp)(向下取整)：1107*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/TzOWQ0J4SaWpeZNb2uX41Q/zh-cn_image_0000002829085799.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA8CC3AD855762CC4FEF72B7CD03314CA3C178B0F66362D22D23E1532BBEFAE "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/TzOWQ0J4SaWpeZNb2uX41Q/zh-cn_image_0000002829085799.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA8CC3AD855762CC4FEF72B7CD03314CA3C178B0F66362D22D23E1532BBEFAE "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/TzOWQ0J4SaWpeZNb2uX41Q/zh-cn_image_0000002829085799.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CA8CC3AD855762CC4FEF72B7CD03314CA3C178B0F66362D22D23E1532BBEFAE "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|分辨率(vp)(向下取整)：380*814|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2xc6FwOfS8-sI_FdfI2x8w/zh-cn_image_0000002800525966.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=239ED0F0C637071A409ADB5D7CF727F5B56EBFFF3DC428FB101CFD93D1D1C0DC "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|分辨率(px)：1140*2442|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2xc6FwOfS8-sI_FdfI2x8w/zh-cn_image_0000002800525966.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=239ED0F0C637071A409ADB5D7CF727F5B56EBFFF3DC428FB101CFD93D1D1C0DC "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2xc6FwOfS8-sI_FdfI2x8w/zh-cn_image_0000002800525966.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=239ED0F0C637071A409ADB5D7CF727F5B56EBFFF3DC428FB101CFD93D1D1C0DC "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|分辨率(vp)(向下取整)：378*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/-mdcmlfzQW2WJv0rk6QXlQ/zh-cn_image_0000002829085813.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=637A9B8421B294D921C2A8416E9AD2B824029B1408E4E56C84DB5711ED0AA6FF "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|分辨率(px)：1136*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/-mdcmlfzQW2WJv0rk6QXlQ/zh-cn_image_0000002829085813.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=637A9B8421B294D921C2A8416E9AD2B824029B1408E4E56C84DB5711ED0AA6FF "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/-mdcmlfzQW2WJv0rk6QXlQ/zh-cn_image_0000002829085813.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=637A9B8421B294D921C2A8416E9AD2B824029B1408E4E56C84DB5711ED0AA6FF "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|分辨率(vp)(向下取整)：709*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/8qNyeK90R3S_-3q3ziZlJA/zh-cn_image_0000002829205749.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=29556251109334D1EFF2C606BF5C307CECD620325E9337DB57EF415A4902A53C "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|分辨率(px)：2128*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/8qNyeK90R3S_-3q3ziZlJA/zh-cn_image_0000002829205749.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=29556251109334D1EFF2C606BF5C307CECD620325E9337DB57EF415A4902A53C "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/8qNyeK90R3S_-3q3ziZlJA/zh-cn_image_0000002829205749.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=29556251109334D1EFF2C606BF5C307CECD620325E9337DB57EF415A4902A53C "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|分辨率(vp)(向下取整)：682*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/mGAZh2LmSOKnSxk5s1_aFw/zh-cn_image_0000002800685908.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13610DA1B17B6194851A75D9DD4DF618C7A040EBF62155327EF97581A1C4A61 "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/mGAZh2LmSOKnSxk5s1_aFw/zh-cn_image_0000002800685908.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13610DA1B17B6194851A75D9DD4DF618C7A040EBF62155327EF97581A1C4A61 "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/mGAZh2LmSOKnSxk5s1_aFw/zh-cn_image_0000002800685908.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C13610DA1B17B6194851A75D9DD4DF618C7A040EBF62155327EF97581A1C4A61 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|分辨率(vp)(向下取整)：1061*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/35HwerBgRuCz7Tmu63__cQ/zh-cn_image_0000002800685892.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB676E0D0DB640F06DA1756BF26FCB76DA588273FA42D88F0FA4501B063BFD9 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/35HwerBgRuCz7Tmu63__cQ/zh-cn_image_0000002800685892.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB676E0D0DB640F06DA1756BF26FCB76DA588273FA42D88F0FA4501B063BFD9 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/35HwerBgRuCz7Tmu63__cQ/zh-cn_image_0000002800685892.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB676E0D0DB640F06DA1756BF26FCB76DA588273FA42D88F0FA4501B063BFD9 "单击放大")|

### 相机硬件信息

本章节介绍三折叠的相机硬件信息。以Mate XTs和Mate XT 2的相机为例：各形态下均配置一个前置相机和一个后置相机。

|产品名称|设备形态|相机硬件信息||示意图|
|:------------|:----------|:----------|----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XTs**|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/G32WnBxgRk67zVk87vBIIw/zh-cn_image_0000002800685874.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=656E1E96AB0F5D67810E4D9D7C644FCC8B8135CADF5FEDC2B156F2A3EF91427C "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/G32WnBxgRk67zVk87vBIIw/zh-cn_image_0000002800685874.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=656E1E96AB0F5D67810E4D9D7C644FCC8B8135CADF5FEDC2B156F2A3EF91427C "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/G32WnBxgRk67zVk87vBIIw/zh-cn_image_0000002800685874.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=656E1E96AB0F5D67810E4D9D7C644FCC8B8135CADF5FEDC2B156F2A3EF91427C "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/G32WnBxgRk67zVk87vBIIw/zh-cn_image_0000002800685874.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=656E1E96AB0F5D67810E4D9D7C644FCC8B8135CADF5FEDC2B156F2A3EF91427C "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sd_wp-YWQgeAcgXNbzkrVQ/zh-cn_image_0000002800525954.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C9BA05EDAAE7540E4319ED60A7CA991B125BAB81F4378D4D60F3E8BD4C7990 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sd_wp-YWQgeAcgXNbzkrVQ/zh-cn_image_0000002800525954.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C9BA05EDAAE7540E4319ED60A7CA991B125BAB81F4378D4D60F3E8BD4C7990 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sd_wp-YWQgeAcgXNbzkrVQ/zh-cn_image_0000002800525954.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C9BA05EDAAE7540E4319ED60A7CA991B125BAB81F4378D4D60F3E8BD4C7990 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/sd_wp-YWQgeAcgXNbzkrVQ/zh-cn_image_0000002800525954.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C9BA05EDAAE7540E4319ED60A7CA991B125BAB81F4378D4D60F3E8BD4C7990 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/EQKv-k-MT7i019knlNbqCA/zh-cn_image_0000002800685902.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03A672DE0A6327FF223DEEDEDDCE887D6A038EC8930B4F29E54F93FD24DCD82 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/EQKv-k-MT7i019knlNbqCA/zh-cn_image_0000002800685902.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03A672DE0A6327FF223DEEDEDDCE887D6A038EC8930B4F29E54F93FD24DCD82 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/EQKv-k-MT7i019knlNbqCA/zh-cn_image_0000002800685902.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03A672DE0A6327FF223DEEDEDDCE887D6A038EC8930B4F29E54F93FD24DCD82 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/EQKv-k-MT7i019knlNbqCA/zh-cn_image_0000002800685902.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=A03A672DE0A6327FF223DEEDEDDCE887D6A038EC8930B4F29E54F93FD24DCD82 "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/mwEgfXmATVeZG_A48B-ZOw/zh-cn_image_0000002800525940.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=401BE5D134D247B5B487B114B39B32C28ED5F6FB5FA60CEE8487032FB6642E5C "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/mwEgfXmATVeZG_A48B-ZOw/zh-cn_image_0000002800525940.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=401BE5D134D247B5B487B114B39B32C28ED5F6FB5FA60CEE8487032FB6642E5C "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/mwEgfXmATVeZG_A48B-ZOw/zh-cn_image_0000002800525940.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=401BE5D134D247B5B487B114B39B32C28ED5F6FB5FA60CEE8487032FB6642E5C "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/mwEgfXmATVeZG_A48B-ZOw/zh-cn_image_0000002800525940.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=401BE5D134D247B5B487B114B39B32C28ED5F6FB5FA60CEE8487032FB6642E5C "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/r1ax1gqlTkm7WPptG8SE3g/zh-cn_image_0000002829085793.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F5DBD5B6FB26A10D1A1C083D75EA320D327FEC147FC62250D749248BBE6F75 "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/r1ax1gqlTkm7WPptG8SE3g/zh-cn_image_0000002829085793.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F5DBD5B6FB26A10D1A1C083D75EA320D327FEC147FC62250D749248BBE6F75 "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/r1ax1gqlTkm7WPptG8SE3g/zh-cn_image_0000002829085793.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F5DBD5B6FB26A10D1A1C083D75EA320D327FEC147FC62250D749248BBE6F75 "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/r1ax1gqlTkm7WPptG8SE3g/zh-cn_image_0000002829085793.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=10F5DBD5B6FB26A10D1A1C083D75EA320D327FEC147FC62250D749248BBE6F75 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Lfe8te2_RE2okJvbWLN7Ng/zh-cn_image_0000002829205763.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0657CF14A881322AC3B124A91747A2FF4157F88F2D34CAFFFA217412205E4C94 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Lfe8te2_RE2okJvbWLN7Ng/zh-cn_image_0000002829205763.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0657CF14A881322AC3B124A91747A2FF4157F88F2D34CAFFFA217412205E4C94 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Lfe8te2_RE2okJvbWLN7Ng/zh-cn_image_0000002829205763.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0657CF14A881322AC3B124A91747A2FF4157F88F2D34CAFFFA217412205E4C94 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Lfe8te2_RE2okJvbWLN7Ng/zh-cn_image_0000002829205763.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0657CF14A881322AC3B124A91747A2FF4157F88F2D34CAFFFA217412205E4C94 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5hELlDk4Tb-We3Wd48RViA/zh-cn_image_0000002800685890.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD438CE2AFAFEDC830729F937DC3588CFE23F79DF812E7ABF743E44AE0B0EF40 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5hELlDk4Tb-We3Wd48RViA/zh-cn_image_0000002800685890.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD438CE2AFAFEDC830729F937DC3588CFE23F79DF812E7ABF743E44AE0B0EF40 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5hELlDk4Tb-We3Wd48RViA/zh-cn_image_0000002800685890.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD438CE2AFAFEDC830729F937DC3588CFE23F79DF812E7ABF743E44AE0B0EF40 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/5hELlDk4Tb-We3Wd48RViA/zh-cn_image_0000002800685890.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD438CE2AFAFEDC830729F937DC3588CFE23F79DF812E7ABF743E44AE0B0EF40 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/_J4lgywcQ_yLtq8wcOZJ3A/zh-cn_image_0000002829085805.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC02CE26AE4C9F5582873AFD4626F36B38D26214F69CD35533470CFA6555291 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/_J4lgywcQ_yLtq8wcOZJ3A/zh-cn_image_0000002829085805.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC02CE26AE4C9F5582873AFD4626F36B38D26214F69CD35533470CFA6555291 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/_J4lgywcQ_yLtq8wcOZJ3A/zh-cn_image_0000002829085805.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC02CE26AE4C9F5582873AFD4626F36B38D26214F69CD35533470CFA6555291 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/_J4lgywcQ_yLtq8wcOZJ3A/zh-cn_image_0000002829085805.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCC02CE26AE4C9F5582873AFD4626F36B38D26214F69CD35533470CFA6555291 "单击放大")|

相机预览流旋转角度=(镜头安装角度+屏幕旋转角度)%360，在设备状态改变后（如横竖屏旋转）需要重置相机预览流，更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。
> 说明
>
> Mate XTs的双屏态（M态）及Mate XT 2的RM态下，前置相机功能可用，但由于设备开合角度和用户位置的限制，成像效果或使用体验可能不理想，因此不推荐在该状态下使用前置相机。

### 设备折叠能力

三折叠屏拥有9种折叠状态，在不同折叠状态下展现出不同的特性；可将其理解为左右两块双折叠屏组合而成，左右两块折叠屏各自包含3种折叠状态（折叠态/展开态/半折态），整体即为3×3=9种折叠状态。

通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。通过[display.getFoldDisplayMode()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfolddisplaymode10)接口可获取折叠设备当前的屏幕显示模式，返回结果可参考[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)。下表以Mate XTs产品为例，展示了三折叠的折叠状态和属性。

|[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)|[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)|效果图|
|:-----------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FOLD_STATUS_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/-HCSop9lQEe90FeZSGTD-w/zh-cn_image_0000002800685900.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=7442B79AF6EC51E5EFC3B881FCC5DB682537FF0FD67C360DB744FD1074B08204 "单击放大")|
|FOLD_STATUS_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/5q7SAPQoTFi1aNDK6iGMQA/zh-cn_image_0000002829085817.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=47556ABA63032347AC37D139DC76F07FA46D232556F4840098D06189BA8E4E03 "单击放大")|
|FOLD_STATUS_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/zGPu44PeRAOYAzn07FIXdQ/zh-cn_image_0000002800685884.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=35B89EFB0FC9BE84C848F23AA16902B8BE66B36C9A9997CC5EB7F6F2E5D6BFC1 "单击放大")|
|FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/FW2M4jIcQDSyUv7Myl_mWA/zh-cn_image_0000002829085811.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=300795C01F1BB633F3503FE62B30C5EC7B572BACB0070701D3A0D9A34D76EC4B "单击放大")|
|FOLD_STATUS_EXPANDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/rWDm5M9ZS1G6sz278pCvaw/zh-cn_image_0000002800685910.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89561584F63A6316F5522D988041A794A387A84A01EDB656B8862DDCD462D66 "单击放大")|
|FOLD_STATUS_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/AP92F65_SDe4wwrnJ1cXKA/zh-cn_image_0000002829085801.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCF8A59DF164984B64F5EC321078A492B8D318B7738EBB0512E3FF4AE716D933 "单击放大")|
|FOLD_STATUS_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/S1w65VLuSs6tGaVYOBl9_A/zh-cn_image_0000002829085803.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE2A3DBF61994306AAB509BB62A47B1CC6ED6EF85DED60A007533E2B7C4CF58A "单击放大")|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/zoBkI6sAQeuld4VcobY5SA/zh-cn_image_0000002829085829.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A9D925A651AA9AC34799212D340CBE075E7D81749E40772BD68F4D89B873547 "单击放大")|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/OLowIiBPQ_Sr-X7xRHtKNA/zh-cn_image_0000002800525942.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEDD36ACB2A5B7418DB0809AF1B3920A66AF7B211ED8F3DE5CA5C54F30EDEC4B "单击放大")|

> 说明
>
> * 布局适配应优先基于响应式断点，而非设备折叠状态。统一通过横纵向[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)判断页面布局，确保在不同屏幕状态下实现一致的响应式表现。切勿直接以设备折叠状态作为布局判断依据，避免因设备差异导致显示异常（如Pura X的FOLD_STATUS_EXPANDED状态对应的是展开态，为直板机布局；而三折叠的FOLD_STATUS_EXPANDED状态对应的是双屏态，应为大方形屏布局）。
> * 仅悬停态等特殊场景可针对性优化，此类场景可借助折叠状态实现专属布局设计，效果可参考[典型悬停适配案例](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141#section12307164615117)。

## 创新与体验提升

### 交互跟手

三折叠的双屏态和三屏态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双屏态和三屏态下的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹窗和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿** ：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/cMWE8RUSSd-kjEjbyjT8FA/zh-cn_image_0000002800525930.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DF5067A74C9D111018F63AA492B4418881F8E64207649E2963CBC562859ABCD "单击放大")

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框** ：为了减少用户操作路径过长的情况，在双屏态和三屏态可通过跟手弹窗进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/xRubHfHCSNG1aJ4ND6-h3w/zh-cn_image_0000002800685916.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=863B79A154D65D15C6612274946F162D14FB83948D2AF9C820CD1C06A72E0D14 "单击放大")

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态** ：在单屏态，半模态窗口通常从屏幕底部弹出；在双屏态，建议窗口居中显示；而在三屏态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手弹窗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/vDnMYeQfTmWqRohQHfngOw/zh-cn_image_0000002800525944.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD24656C999717B2AFDCB06D8A7023DEDC5FDFF7571DEB2B72B5A2AC47F777AC "单击放大")

### 悬停态适配

Mate XT系列在双屏态下可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/-boZyOPgRqS1xrBUG7g5nQ/zh-cn_image_0000002829205751.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE487860902FB756481B72DE75558FAA29C34DB9E56DB6ADDEEB0AE856E8D3F2 "单击放大")
> 说明
>
> 由于硬件形态存在差异，Mate XT 2不支持悬停态。

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如三折叠设备在单屏态、双屏态和三屏态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section16541144511135)章节。

### 悬浮组件

三折叠设备具备单屏、双屏、三屏三种形态，借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配双屏态和三屏态的分区操作，同时保障单屏、双屏、三屏形态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/nwQBm7_tQ-iVL5QKJbdRFw/zh-cn_image_0000002800685882.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=997B574C057B7674A84116AFF20240B5B6FD963B1B566F29BA4251B0B7B78E22 "单击放大")

### 视频自适应沉浸

三折叠设备具备单屏、双屏、三屏三种形态，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section1452572513130)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Q7iyyg5fQdaCqgWNRy1ODA/zh-cn_image_0000002829085827.gif?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=C244B4BF73D46FA28C6CFBA6526C955014E619C2E33529D1CA4B7442A572F0AF "单击放大")

### 手写笔适配

三折叠的交互方式主要为触控屏，常见的操作有点击、双击、长按、拖拽等，应用可根据这些操作进行功能适配，详情可参考[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)。

Mate XTs及Mate XT 2产品搭载手写笔，支持无感连接与低延迟传输，开盒即用，适用于全局批注、提笔速记及按键遥控等功能场景，实现流畅自然的书写与交互体验。系统提供的[Pen Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pen-introduction)能力，可助力开发者灵活接入手写套件、全局取色、一笔成形等接口，提升书写交互的扩展性与创作效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/cFGnLQQcSNKD2rQKTjcBVw/zh-cn_image_0000002829205753.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8F952BC506FA7DE6225DC7C707A9C7AEA17ADADF458F88452EC739E0DAD802 "单击放大")

### 键鼠适配

除触控屏交互外，三折叠还支持外接键鼠进行交互。以Mate XTs产品为例，键鼠交互事件的适配应包含：

* 鼠标悬浮效果：三折叠设备中，应用内可交互UI组件建议适配鼠标悬浮效果。开发方案请参考[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#section088812013815)进行适配。
* 键盘快捷键：应用需支持常用快捷键响应，提升用户操作效率。开发方案请参考[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#section088812013815)进行适配。

> 说明
>
> 外接键盘时，系统默认提供ESC按键事件，若应用未监听ESC事件，则返回上一页。onKeyEvent事件是默认冒泡的，在其回调方法中，若按键事件已完成处理，建议返回true完成事件消费，避免事件继续向上冒泡，造成上层节点重复响应，导致按键事件被触发多次。

### 焦点导航

三折叠设备接入键盘与应用程序进行间接交互时，建议将页面中可操作元素设置为可获焦状态，并配置获焦视觉效果，清晰指示当前焦点位置，以保证交互体验。开发方案请参考[焦点事件](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#section168661941154220)。
> 说明
>
> 通常情况下，三折叠设备以触控交互为主，可通过[交互归一](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction#section088812013815)完成基础适配；当外接键鼠时，可额外适配鼠标悬浮效果、键盘快捷键及焦点导航，完善多输入方式的操作体验。

### 全景多窗

[全景多窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/multi-window-intro#全景多窗)旨在帮助用户高效处理多个任务。通过全景多窗，用户可以突破物理屏幕局限，在同一屏幕内并行运行多款应用，实现应用间快捷切换，提升操作效率。以Mate XTs产品为例，该产品三屏态横屏状态下拥有更大的显示视野，具备更强的信息展示与内容承载能力。可依托全景多窗能力，充分利用大屏空间优势，最高支持三个窗口同屏并行运行，助力用户一边浏览资讯、一边编辑内容、一边沟通办公，多任务同步处理、互不冲突，实现办公、娱乐、日常操作一站式协同。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/eTfKm6CCQ6enOWUrk4oobQ/zh-cn_image_0000002800685914.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FAE7EF46C6CEB6F4BB6DA3CE366E294EDE483CD8237A92CB37279E020A705FE "单击放大")

## 设备常见适配问题

### 截断/留白

**平板布局正常，但是三折叠G态布局异常**

问题描述：应用页面在平板上显示正常，但在三折叠G态下出现图片过大、字体偏大、画面拉伸/压缩、界面留白等布局异常。

可能原因：开发者使用"deviceType === tablet"作为lg断点布局的判断条件，仅适配了平板设备，导致三折叠三屏态无法匹配正确布局，出现显示异常。

解决方案：UX布局应依据窗口尺寸与窗口形状判断，而非物理设备类型。同一套UX布局需在不同设备的相同尺寸窗口下保持一致：三折叠三屏态与平板布局保持一致，双屏态与双折叠展开态布局保持一致，单屏态与直板机布局保持一致。建议使用断点方案替代设备形态接口，实现统一的UX布局判断逻辑，详细说明可参考[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)。
> 说明
>
> 三折叠不同折叠状态下展示的页面布局，统一使用一多横向断点进行判断。下列方式不推荐作为判断UX布局的条件：
>
> 1. deviceInfo.deviceType：通过设备类型区分UX布局，会导致同一种UX布局无法实现一次开发、多设备适配。
> 2. display.isFoldable、display.getFoldStatus、display.getFoldDisplayMode等折叠状态接口：该类接口无法区分双折叠、小折叠、阔折叠与三折叠设备，扩展性较差。多数折叠屏开合过程中出现的布局异常，均是直接以折叠状态、折叠显示模式作为布局判断条件所致；不同折叠屏即便处于同一折叠状态，屏幕实际属性差异较大，若共用一套布局易引发显示问题。

**展开态应用启动页面未铺满屏幕，出现异常布局**

问题描述：在折叠屏展开态启动应用时，应用的启动页面未铺满整个屏幕，出现白屏区域或者启动页被截断。

可能原因：应用未配置增强启动页。

解决方案：应用需要[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)，配置后启动页面中的背景、图片和图标等资源能根据窗口大小自适应填充，保证启动页面在不同设备形态上正常显示，配置中各标签的说明可参考[startWindow标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#startwindow标签)。

### 异常旋转

**三折叠G态仅支持竖屏，无法旋转**

问题描述：三折叠设备在G态下，页面仅支持竖屏展示，无法旋转。

可能原因：开发者通过判断双折叠设备的折叠状态为FoldStatus.FOLD_STATUS_EXPANDED（展开态）时开启旋转支持，其余状态默认竖屏；但三折叠G态对应的折叠状态为FoldStatus.FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED，与双折叠判定逻辑不匹配，因此无法触发旋转，仅能竖屏显示。

解决方案：应用可使用[跟随桌面的旋转策略](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-window-direction#section3434202623320)，通过修改module.json5配置文件中的orientation属性为FOLLOW_DESKTOP解决该问题。

**折叠开合过程导致屏幕显示方向变化**

问题描述：三折叠设备在默认使用、未主动旋转屏幕的情况下，进行折叠开合操作时，屏幕显示方向会自动发生改变。

可能原因：三折叠设备在不同折叠形态下，即便屏幕旋转角度一致，系统对显示方向的定义也存在差异。

解决方案：开发时需留意三折叠不同折叠状态下默认显示方向的差异，避免因方向判断错误，而引发页面布局或功能异常。

|**三折叠屏幕折叠状态**|单屏态(F态)|双屏态(M态)|三屏态(G态)|
|:-------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**效果图(充电口朝下)**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/Nekno-RxTga4y4Smewvxhw/zh-cn_image_0000002800685888.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD2113565204555B3316476EA0ECC5A973ED4E1F74E0138A1C62D434B514E5A6 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/XpvCFNHJROi6aB12SdRnOg/zh-cn_image_0000002829085815.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=067657B54C6CD8D03C4BBDD2D854C28A653EF54D5772FF33ED8FA9C9E9C3D602 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/X4Ygnh84R2ihsSYOmYKBlQ/zh-cn_image_0000002829205769.png?HW-CC-KV=V1&HW-CC-Date=20261207T043206Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0A3065309E8C1C9714683627F36112C346B08C7ECE80BE0CCD44F79B2969506 "单击放大")|
|**屏幕旋转角度([Display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#display).rotation)**|0|0|0|
|**屏幕显示方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))**|PORTRAIT竖屏|PORTRAIT竖屏|LANDSCAPE_INVERTED反向横屏|

