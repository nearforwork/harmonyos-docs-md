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
|**Mate XT**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/X9sP0ryCSfC976R0jwfjJA/zh-cn_image_0000002807107720.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA7FC587BA507F385208484BFC48532EEBB537FD0BBAB674A96B93CD89D223F5 "单击放大")|
|**Mate XT 2**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/5i24XCupTd6E3NK_Nq38cw/zh-cn_image_0000002835547423.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9215F2B18F47B9B75F3205823E8C78C7B47DC21EA28EB3487702D5B664B00EA "单击放大")|

> 说明
>
> 本文聚焦于三折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

### 屏幕规格信息

本章节以Mate XTs和Mate XT 2的常用屏幕形态为例，介绍三折叠的屏幕规格信息：

|产品名称|设备形态|屏幕规格信息(宽*高)|示意图|
|:----------------|:----------|:---------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XTs**|单屏态（F）(竖向)|分辨率(vp)(向下取整)：350*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zt-0g4LUSv-sG7sCxaTElw/zh-cn_image_0000002806947800.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F58981233532F5AA83C2B4C63C22B5F591D1AA9E4F0A387F1B65519B0664E77 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|分辨率(px)：1008*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zt-0g4LUSv-sG7sCxaTElw/zh-cn_image_0000002806947800.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F58981233532F5AA83C2B4C63C22B5F591D1AA9E4F0A387F1B65519B0664E77 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/zt-0g4LUSv-sG7sCxaTElw/zh-cn_image_0000002806947800.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F58981233532F5AA83C2B4C63C22B5F591D1AA9E4F0A387F1B65519B0664E77 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|分辨率(vp)(向下取整)：712*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/ytuCOTqoSeKI0oFcRjHqXQ/zh-cn_image_0000002835387473.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F74C411A48C88E3C27E17D0EEB3F6F85D94D6485AF63EF531594C1C22A652F "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/ytuCOTqoSeKI0oFcRjHqXQ/zh-cn_image_0000002835387473.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F74C411A48C88E3C27E17D0EEB3F6F85D94D6485AF63EF531594C1C22A652F "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/ytuCOTqoSeKI0oFcRjHqXQ/zh-cn_image_0000002835387473.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F74C411A48C88E3C27E17D0EEB3F6F85D94D6485AF63EF531594C1C22A652F "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|分辨率(vp)(向下取整)：1107*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/iqAtSCM1SgahllEE6_-rDw/zh-cn_image_0000002835387453.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=14986795089FBDFC92BF567AD9B6A88B655D4C1E85E7ABD77545583C90D83C0B "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/iqAtSCM1SgahllEE6_-rDw/zh-cn_image_0000002835387453.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=14986795089FBDFC92BF567AD9B6A88B655D4C1E85E7ABD77545583C90D83C0B "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/iqAtSCM1SgahllEE6_-rDw/zh-cn_image_0000002835387453.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=14986795089FBDFC92BF567AD9B6A88B655D4C1E85E7ABD77545583C90D83C0B "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|分辨率(vp)(向下取整)：380*814|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/2wT1VM1qRjy9HVMGCzOYbA/zh-cn_image_0000002806947830.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C73972BD4C205174E5B1DE62F1863F3194E1ED0FD6988CDE4443F7B85E4590F8 "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|分辨率(px)：1140*2442|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/2wT1VM1qRjy9HVMGCzOYbA/zh-cn_image_0000002806947830.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C73972BD4C205174E5B1DE62F1863F3194E1ED0FD6988CDE4443F7B85E4590F8 "单击放大")|
|**Mate XT** **2**|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/2wT1VM1qRjy9HVMGCzOYbA/zh-cn_image_0000002806947830.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C73972BD4C205174E5B1DE62F1863F3194E1ED0FD6988CDE4443F7B85E4590F8 "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|分辨率(vp)(向下取整)：378*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/VH1zSMSnQCGfhL4wtRoRMg/zh-cn_image_0000002806947814.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB2A8AA68BA53004F1A0805E4CDC066551350CE516B83E78C4FB9BE595E71223 "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|分辨率(px)：1136*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/VH1zSMSnQCGfhL4wtRoRMg/zh-cn_image_0000002806947814.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB2A8AA68BA53004F1A0805E4CDC066551350CE516B83E78C4FB9BE595E71223 "单击放大")|
|**Mate XT** **2**|单屏态（N）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/VH1zSMSnQCGfhL4wtRoRMg/zh-cn_image_0000002806947814.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB2A8AA68BA53004F1A0805E4CDC066551350CE516B83E78C4FB9BE595E71223 "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|分辨率(vp)(向下取整)：709*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/8Mz6OIoXQriHW5ifSnJREw/zh-cn_image_0000002807107694.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF30ECA0AD9EEA6A90BD4D9AB5A972D3591BA2EE14BB985B3D7853E7002D24E8 "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|分辨率(px)：2128*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/8Mz6OIoXQriHW5ifSnJREw/zh-cn_image_0000002807107694.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF30ECA0AD9EEA6A90BD4D9AB5A972D3591BA2EE14BB985B3D7853E7002D24E8 "单击放大")|
|**Mate XT** **2**|双屏态（LM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/8Mz6OIoXQriHW5ifSnJREw/zh-cn_image_0000002807107694.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF30ECA0AD9EEA6A90BD4D9AB5A972D3591BA2EE14BB985B3D7853E7002D24E8 "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|分辨率(vp)(向下取整)：682*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Sl-Gl0WMSN-VHCw5X20NEg/zh-cn_image_0000002807107704.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C548C95BD898A6C7BD0F32132E7B6AAF40EBF5005D331DDB6DB07F3E168678 "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Sl-Gl0WMSN-VHCw5X20NEg/zh-cn_image_0000002807107704.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C548C95BD898A6C7BD0F32132E7B6AAF40EBF5005D331DDB6DB07F3E168678 "单击放大")|
|**Mate XT** **2**|双屏态（RM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Sl-Gl0WMSN-VHCw5X20NEg/zh-cn_image_0000002807107704.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C548C95BD898A6C7BD0F32132E7B6AAF40EBF5005D331DDB6DB07F3E168678 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|分辨率(vp)(向下取整)：1061*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/orEcIsjzRyuhfXWYk-2eUQ/zh-cn_image_0000002835387483.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=315897C57100BC02A530BC28E54BCDCD716EA88F49882DD7A0946F1911232148 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/orEcIsjzRyuhfXWYk-2eUQ/zh-cn_image_0000002835387483.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=315897C57100BC02A530BC28E54BCDCD716EA88F49882DD7A0946F1911232148 "单击放大")|
|**Mate XT** **2**|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/orEcIsjzRyuhfXWYk-2eUQ/zh-cn_image_0000002835387483.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=315897C57100BC02A530BC28E54BCDCD716EA88F49882DD7A0946F1911232148 "单击放大")|

### 相机硬件信息

本章节介绍三折叠的相机硬件信息。以Mate XTs和Mate XT 2的相机为例：各形态下均配置一个前置相机和一个后置相机。

|产品名称|设备形态|相机硬件信息||示意图|
|:------------|:----------|:----------|----|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**Mate XTs**|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/17IJ4P3JQzmE0ITdDjd5eQ/zh-cn_image_0000002835547451.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A9FE384EC73049D914474EC335109C9A9F0E0A778E5BA61F27476A08FAADA5 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/17IJ4P3JQzmE0ITdDjd5eQ/zh-cn_image_0000002835547451.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A9FE384EC73049D914474EC335109C9A9F0E0A778E5BA61F27476A08FAADA5 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/17IJ4P3JQzmE0ITdDjd5eQ/zh-cn_image_0000002835547451.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A9FE384EC73049D914474EC335109C9A9F0E0A778E5BA61F27476A08FAADA5 "单击放大")|
|**Mate XTs**|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/17IJ4P3JQzmE0ITdDjd5eQ/zh-cn_image_0000002835547451.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A9FE384EC73049D914474EC335109C9A9F0E0A778E5BA61F27476A08FAADA5 "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eagwV8AlTS-58fz0zJCfIQ/zh-cn_image_0000002807107726.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1DB101FC081AC47356BB73B134A2A77CB0D80F688FF8443640FE897520269C "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eagwV8AlTS-58fz0zJCfIQ/zh-cn_image_0000002807107726.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1DB101FC081AC47356BB73B134A2A77CB0D80F688FF8443640FE897520269C "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eagwV8AlTS-58fz0zJCfIQ/zh-cn_image_0000002807107726.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1DB101FC081AC47356BB73B134A2A77CB0D80F688FF8443640FE897520269C "单击放大")|
|**Mate XTs**|双屏态（M）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/eagwV8AlTS-58fz0zJCfIQ/zh-cn_image_0000002807107726.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A1DB101FC081AC47356BB73B134A2A77CB0D80F688FF8443640FE897520269C "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/YlpyrTjsQVaGm9v-FA10YA/zh-cn_image_0000002835387497.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D14FD4236E67E805FF5036FD8D5620B8AC1CC8567CA035D532A4F072E7CF38 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/YlpyrTjsQVaGm9v-FA10YA/zh-cn_image_0000002835387497.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D14FD4236E67E805FF5036FD8D5620B8AC1CC8567CA035D532A4F072E7CF38 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/YlpyrTjsQVaGm9v-FA10YA/zh-cn_image_0000002835387497.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D14FD4236E67E805FF5036FD8D5620B8AC1CC8567CA035D532A4F072E7CF38 "单击放大")|
|**Mate XTs**|三屏态（G）(横向）|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/YlpyrTjsQVaGm9v-FA10YA/zh-cn_image_0000002835387497.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D14FD4236E67E805FF5036FD8D5620B8AC1CC8567CA035D532A4F072E7CF38 "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/oyPSvN9ET02Whh1M2X8MLQ/zh-cn_image_0000002835547467.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BAE6C88AEB40E8C6554200502A6BF035BF48D1ADCE7090F4A77FF9E3D6DDBF "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/oyPSvN9ET02Whh1M2X8MLQ/zh-cn_image_0000002835547467.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BAE6C88AEB40E8C6554200502A6BF035BF48D1ADCE7090F4A77FF9E3D6DDBF "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/oyPSvN9ET02Whh1M2X8MLQ/zh-cn_image_0000002835547467.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BAE6C88AEB40E8C6554200502A6BF035BF48D1ADCE7090F4A77FF9E3D6DDBF "单击放大")|
|**Mate XT 2**|单屏态（F）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/oyPSvN9ET02Whh1M2X8MLQ/zh-cn_image_0000002835547467.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BAE6C88AEB40E8C6554200502A6BF035BF48D1ADCE7090F4A77FF9E3D6DDBF "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Q0rNIxqyQOepyZlxRNUjWg/zh-cn_image_0000002835387491.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C2A8354DE1575DCC0280368E2CD1F5FCF7EFD4095466783E46E9C13DF6B91C "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Q0rNIxqyQOepyZlxRNUjWg/zh-cn_image_0000002835387491.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C2A8354DE1575DCC0280368E2CD1F5FCF7EFD4095466783E46E9C13DF6B91C "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Q0rNIxqyQOepyZlxRNUjWg/zh-cn_image_0000002835387491.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C2A8354DE1575DCC0280368E2CD1F5FCF7EFD4095466783E46E9C13DF6B91C "单击放大")|
|**Mate XT 2**|单屏态（N）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/Q0rNIxqyQOepyZlxRNUjWg/zh-cn_image_0000002835387491.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C2A8354DE1575DCC0280368E2CD1F5FCF7EFD4095466783E46E9C13DF6B91C "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/KXcFcl4tTb-Vk_nh_OjWAg/zh-cn_image_0000002806947826.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17836F5103C24E003DD8B9B0EBBDC75C13DF1B66CC651B29A1B25992FD523643 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/KXcFcl4tTb-Vk_nh_OjWAg/zh-cn_image_0000002806947826.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17836F5103C24E003DD8B9B0EBBDC75C13DF1B66CC651B29A1B25992FD523643 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/KXcFcl4tTb-Vk_nh_OjWAg/zh-cn_image_0000002806947826.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17836F5103C24E003DD8B9B0EBBDC75C13DF1B66CC651B29A1B25992FD523643 "单击放大")|
|**Mate XT 2**|双屏态（LM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/KXcFcl4tTb-Vk_nh_OjWAg/zh-cn_image_0000002806947826.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=17836F5103C24E003DD8B9B0EBBDC75C13DF1B66CC651B29A1B25992FD523643 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Q9e5WPvTSmqjbtL4N01npg/zh-cn_image_0000002806947790.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C72D4CACEF8338EB7747F91728506B328CD3C6FE313EC40B5F99F048562552 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Q9e5WPvTSmqjbtL4N01npg/zh-cn_image_0000002806947790.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C72D4CACEF8338EB7747F91728506B328CD3C6FE313EC40B5F99F048562552 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Q9e5WPvTSmqjbtL4N01npg/zh-cn_image_0000002806947790.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C72D4CACEF8338EB7747F91728506B328CD3C6FE313EC40B5F99F048562552 "单击放大")|
|**Mate XT 2**|双屏态（RM）(竖向)|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Q9e5WPvTSmqjbtL4N01npg/zh-cn_image_0000002806947790.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C72D4CACEF8338EB7747F91728506B328CD3C6FE313EC40B5F99F048562552 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/YMsiqKCVRKygvkCGCgs10A/zh-cn_image_0000002835387461.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=375083393EECD53B3F089B7DECC3DA8DC5B6AA5C94523EE51C410316C9E6A112 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|后置相机预览流旋转角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/YMsiqKCVRKygvkCGCgs10A/zh-cn_image_0000002835387461.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=375083393EECD53B3F089B7DECC3DA8DC5B6AA5C94523EE51C410316C9E6A112 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/YMsiqKCVRKygvkCGCgs10A/zh-cn_image_0000002835387461.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=375083393EECD53B3F089B7DECC3DA8DC5B6AA5C94523EE51C410316C9E6A112 "单击放大")|
|**Mate XT 2**|三屏态（G）(横向）|前置相机预览流旋转角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/YMsiqKCVRKygvkCGCgs10A/zh-cn_image_0000002835387461.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=375083393EECD53B3F089B7DECC3DA8DC5B6AA5C94523EE51C410316C9E6A112 "单击放大")|

相机预览流旋转角度=(镜头安装角度+屏幕旋转角度)%360，在设备状态改变后（如横竖屏旋转）需要重置相机预览流，更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。
> 说明
>
> Mate XTs的双屏态（M态）及Mate XT 2的RM态下，前置相机功能可用，但由于设备开合角度和用户位置的限制，成像效果或使用体验可能不理想，因此不推荐在该状态下使用前置相机。

### 设备折叠能力

三折叠屏拥有9种折叠状态，在不同折叠状态下展现出不同的特性；可将其理解为左右两块双折叠屏组合而成，左右两块折叠屏各自包含3种折叠状态（折叠态/展开态/半折态），整体即为3×3=9种折叠状态。

通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。通过[display.getFoldDisplayMode()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfolddisplaymode10)接口可获取折叠设备当前的屏幕显示模式，返回结果可参考[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)。下表以Mate XTs产品为例，展示了三折叠的折叠状态和属性。

|[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)|[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)|效果图|
|:-----------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FOLD_STATUS_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/xjT7XjUuQRuyLxieSkWHJQ/zh-cn_image_0000002835387485.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B39F336369908C48DD32112DDB6541881DE17164CE79B99C36227DE94FDA9F61 "单击放大")|
|FOLD_STATUS_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/FLEJRZrmSOSNT5xXWzeIHQ/zh-cn_image_0000002835387465.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEAC6928E687A73E0EA5CC2FC88247CAF19216802786CB0AF962E62002CE2E12 "单击放大")|
|FOLD_STATUS_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/2XwZ5b2WRQKs5d21dnzrdQ/zh-cn_image_0000002807107742.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=113FE99B539394B1E55AC8C8028FD707D896A2344B20E448C3BA39C4C8E5CA4F "单击放大")|
|FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/6gGVCOvLSduJlby3ieEqxg/zh-cn_image_0000002806947806.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=29F3726D081E5C5B0D6EBE897A5B0F9E8B67332802047E6C625FCB3BBC9BEAC2 "单击放大")|
|FOLD_STATUS_EXPANDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/hu4Sou_5S3GFaldy3l4cDA/zh-cn_image_0000002807107712.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E3C3A5609AA8FD88AD094653B70346CBF6A303806F9583B5F8EAAC358683824 "单击放大")|
|FOLD_STATUS_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/7skxjsrtSUK_bqSg7umuNw/zh-cn_image_0000002807107692.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0E0DC10834DDAA56F90541702F0C127118E6AD903599085A0C4495CEB2D9B84 "单击放大")|
|FOLD_STATUS_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/MnU4yJAaT0G9LCJ5yd-3nA/zh-cn_image_0000002835387467.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD91CFADFE47308BE4F6EE1786B2553B5F3722364444F97D27711037C018E433 "单击放大")|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/dw2US0mYTCC-KlSxEP-W0Q/zh-cn_image_0000002806947782.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAACB8620DAA639C140FCAC3C3DCF150282F3B751B18053178E037665787F0F8 "单击放大")|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/bAggzNrTTyS_f81BRBUsEw/zh-cn_image_0000002806947774.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8A34152285AE43C24EC159F35106979DBEEC37B2C7998E296CCA8694F0F01B3 "单击放大")|

> 说明
>
> * 布局适配应优先基于响应式断点，而非设备折叠状态。统一通过横纵向[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)判断页面布局，确保在不同屏幕状态下实现一致的响应式表现。切勿直接以设备折叠状态作为布局判断依据，避免因设备差异导致显示异常（如Pura X的FOLD_STATUS_EXPANDED状态对应的是展开态，为直板机布局；而三折叠的FOLD_STATUS_EXPANDED状态对应的是双屏态，应为大方形屏布局）。
> * 仅悬停态等特殊场景可针对性优化，此类场景可借助折叠状态实现专属布局设计，效果可参考[典型悬停适配案例](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141#section12307164615117)。

## 创新与体验提升

### 交互跟手

三折叠的双屏态和三屏态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双屏态和三屏态下的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹窗和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿** ：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/zkUVrfnhQWunb3xYmjFzew/zh-cn_image_0000002835547445.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EBADAC705AC6983DA98544E580BCF5D466B94B12694B7B9917C1EADCE4C6013 "单击放大")

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框** ：为了减少用户操作路径过长的情况，在双屏态和三屏态可通过跟手弹窗进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/4DkB6soDS-KRvuov9N6IVw/zh-cn_image_0000002835547419.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1376F8E5BA0029A99C4000CBBF9147FE3D778A1B3E124395FC26623946350BB1 "单击放大")

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态** ：在单屏态，半模态窗口通常从屏幕底部弹出；在双屏态，建议窗口居中显示；而在三屏态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手弹窗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/k3WQwO4VTZWo8GX_9YcAaQ/zh-cn_image_0000002835387449.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E2398EA0064114BC625B229974579C8E10B99AF06EFD264139A8F1493BAB87 "单击放大")

### 悬停态适配

Mate XT系列在双屏态下可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/GP62TmgeSsS9Pi7lLcaLTg/zh-cn_image_0000002835547429.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F18D17743A5C400D09C324AA39E6465C58E76962CD8485DA2E1CAF768EDFA53 "单击放大")
> 说明
>
> 由于硬件形态存在差异，Mate XT 2不支持悬停态。

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如三折叠设备在单屏态、双屏态和三屏态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section16541144511135)章节。

### 悬浮组件

三折叠设备具备单屏、双屏、三屏三种形态，借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配双屏态和三屏态的分区操作，同时保障单屏、双屏、三屏形态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/X3JMCmHCQLmEs6t4MygkBA/zh-cn_image_0000002835387487.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E6106BE12E1C2FF0767ECD46E99746EA996EB6D044E3EA19EDB1C4050D803BF "单击放大")

### 视频自适应沉浸

三折叠设备具备单屏、双屏、三屏三种形态，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#section1452572513130)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/9vIKE1y2QPuHruhNuQ7KdQ/zh-cn_image_0000002835387481.gif?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C308EAA0EDB434BFBA528D8B3D14CC80471D543315A020C16E385C4759EB3EFB "单击放大")

### 手写笔适配

三折叠的交互方式主要为触控屏，常见的操作有点击、双击、长按、拖拽等，应用可根据这些操作进行功能适配，详情可参考[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)。

Mate XTs及Mate XT 2产品搭载手写笔，支持无感连接与低延迟传输，开盒即用，适用于全局批注、提笔速记及按键遥控等功能场景，实现流畅自然的书写与交互体验。系统提供的[Pen Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pen-introduction)能力，可助力开发者灵活接入手写套件、全局取色、一笔成形等接口，提升书写交互的扩展性与创作效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/zL6jvr8cTeW8ZO9AtOID4A/zh-cn_image_0000002806947794.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D766CE6F6510897EF76DEA1435FA4F92879F0C00AA143349B7C6703AA39065F "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/JhZg1U0tQ6-hfzRwDTnaRw/zh-cn_image_0000002806947798.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=11BAFFFF2934EAA13A3B6114AF267CD1C9370765F5C2143923D726C418ED3DCC "单击放大")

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
|:-------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**效果图(充电口朝下)**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/FlCa_mh-QvCgerWyjwjq3g/zh-cn_image_0000002835387459.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE883F3ED2A21DAECE75538B655E9D02CF9CCA1918DC332B7F5DCEB242878604 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/KNJcTMPVSYuaGVSYJfy29g/zh-cn_image_0000002806947818.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=177358E218551BB8886C4B19E6A1F0AB53C6AEB1BB89A9A40510CEE8EA06A855 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/26GksEJkTZWbtfb_b3dBFg/zh-cn_image_0000002806947784.png?HW-CC-KV=V1&HW-CC-Date=20261215T110835Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA1F55968F67FEF561214E0C0C1CA2E8A2CC22B479BC0FF52EE08D09EDA7C80A "单击放大")|
|**屏幕旋转角度([Display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#display).rotation)**|0|0|0|
|**屏幕显示方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))**|PORTRAIT竖屏|PORTRAIT竖屏|LANDSCAPE_INVERTED反向横屏|

