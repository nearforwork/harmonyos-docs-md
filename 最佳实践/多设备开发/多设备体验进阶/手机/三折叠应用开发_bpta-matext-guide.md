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
|**Mate XT**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KeEZPNebS0GaMqRv7Ap2WA/zh-cn_image_0000002838651049.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E423C92C5505D1A7E59621B5C827BDAE159AECC36408C83AA6C7F7414DD23776)|
|**Mate XT 2**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/QQJkDlnnQWWHR5kwOM4c5A/zh-cn_image_0000002838771059.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB856429A42BD0253C1651868280E3713A86132459CC5C2D490F1E795F6D7617)|

> 说明
>
> 本文聚焦于三折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

### 屏幕规格信息

本章节以Mate XTs和Mate XT 2的常用屏幕形态为例，介绍三折叠的屏幕规格信息：

|产品名称|设备形态|屏幕规格信息(宽*高)|示意图|
|:--------|:----------|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|分辨率(vp)(向下取整)：350*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/PNQRcAdGQBGJ0djiXbZ_Vw/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2401A6C82FFC3BB5C8E747C6242FE2718FEB98C73E28D261D8658F28189AF862)|
|Mate XTs|单屏态（F）(竖向)|分辨率(px)：1008*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/4_r1ocr-SKy8pNUNLx6o9w/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AD0DC309B101971D844AE530AF7ED27A01DD51B09D2B34F4C7B5EAAEAAA24D7)|
|Mate XTs|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/cHWGbEfQTEWNvGUADL0_Iw/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA9D06E4C76DC7E11C5A1E9A804A6B6EDF1891A56D7273579AE8F26EEA486821)|
|Mate XTs|双屏态（M）(竖向)|分辨率(vp)(向下取整)：712*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/9SYNNmbcRwW53aqIYcMMPg/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF73BD2068CCBEA88DE561342F128915A512E7A7C0F68AD50146A2A48641AB0)|
|Mate XTs|双屏态（M）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/L5ipLqY8RR2ITGuJFleJqg/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=56AF0CEE31AB5B89B52D06E0B4AF1D9221C0F7DB4AAA3A7A60BF04FDEA46630E)|
|Mate XTs|双屏态（M）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/3pFqgaouTLa4MrJANiqDmA/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A71FC895429BC41228D8928E06FEB19ADDEFAE6A833143BF23F8E36EDBBC8D36)|
|Mate XTs|三屏态（G）(横向）|分辨率(vp)(向下取整)：1107*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/hWXozSbgSgqlQXV2ZwwUCg/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7914E5C4AB78CF8EE6769E5075B99C43DEF9507D89BFA641683D12AACB6F659)|
|Mate XTs|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/TCgm2HzQQ0WuCuWBDPZCoA/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E86472ECB945A75E5048032BECC89ADD8E6DAA5A2813CFE88A6E256C54D22DB0)|
|Mate XTs|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/FqKJajyORZymTLPJMYAkwg/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=47137316D1CAAA7B305FCA9D33757D9E6BAB71124C230B4E1089771E08BC4DD1)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(vp)(向下取整)：380*814|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/9Hxd7lFyRY-YnAedQdOeVg/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF313E3529995E0EAE258D71BC727D141725582C96DE1374E4F03B861706EBFA)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(px)：1140*2442|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/mLabj5ukS1iFSv6f-LWacA/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD872DFBFCA604F8FA4281683E1CC136F051BE39E5EEB271AC377B047DDA173A)|
|Mate XT 2|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/g3kMnVYvRbOt0wHlSbTcUg/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=677663E71F481642179612EE50C9956DA3726E10A20B7812C7CD8E62F64D0487)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(vp)(向下取整)：378*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/MDNOhlIiRFCtk27j3c6tCw/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B54194F5272BB7327CADFE72012C2B50D236946D9CBBDB23A7FAD49F63B40CF)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(px)：1136*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/8-ZFxGIOSReVN-ubL4ldYw/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E61C6606F09B0463E5910312A1B31DE97C52DAC48188B617936833DADC5E2EB)|
|Mate XT 2|单屏态（N）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ueOxZYwGRzqclZDmE0QLGQ/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6819236D9C4D8E4C73556317B447344C95B04BE382096521DF52AE3B238510D)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(vp)(向下取整)：709*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Vu1PeUtIRJ2jbvnd52hgNw/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACBCBB12FC4654BB7EDB65A1F9D30840B7AEE94B5C82A853BA282C75206C7DA5)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(px)：2128*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/fEI3aju6TRmnTKv7gPLpmg/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=80BEDAD8C5908154435B343C49304837A30DB63EA803E782DEAE214C88C3471D)|
|Mate XT 2|双屏态（LM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/IAKChxicQheW-4krXHcAFw/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=90555F97E434194A65414CFFBD9C2AED6FDA9EAB519B4A41A24D32A4CA3D8AE0)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(vp)(向下取整)：682*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/ajRKb0swQmG9L5Dg0sn4Eg/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE05DE4DCAC8424FD327EE5167290BCAC392EC2F3F92261396CC2C4AD416E10)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/W-O7GX_TS-Gec-Fdy3c1bA/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4912BB984A7D6DB3BAA8C30A7E33FA43C86164DF56931DA7532FDF5FD366D2)|
|Mate XT 2|双屏态（RM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Ufc7JTToRtWB8QIWE9f9JQ/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3CCBEC1648BA644BE8BD690F73D4A0AD31B1A4307FE54E571EA6A83BED0F73D)|
|Mate XT 2|三屏态（G）(横向）|分辨率(vp)(向下取整)：1061*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/91MCUthLQNCWOJAMki7APw/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB121BC0E9A754E668499CDEBD63CAE2843B618B53ED6C6D3BD978BD5819BEB)|
|Mate XT 2|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/tOwasslfRqetCxZhiV7lkg/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5127371AB3E422E9A5EDC47251E8C7DF3D95E363358388EE6E0EC8C2A6871F40)|
|Mate XT 2|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/eW11Q_RGRXGmbu04Rd6bJg/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=01B4C79010150CA3CB13F79453866640F4923F80CB3808F7B6B8862BC1455DA5)|

### 相机硬件信息

本章节介绍三折叠的相机硬件信息。以Mate XTs和Mate XT 2的相机为例：各形态下均配置一个前置相机和一个后置相机。

|产品名称|设备形态|相机硬件信息|相机硬件信息|示意图|
|:--------|:----------|:---------|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/wyLXHoyZT0KZGWx5uEypwQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0CB3F63525D97F4CF91B31BF4D57EE7A8037984C60AE78A41B2E90A3982B229)|
|Mate XTs|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/e8LqlZyST0SsoLcBA_IgDQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEEE4F0F2AF3A8E89C2E45468FEA05B5B96B6EB9068DCF349D06A87AE3B1EAD3)|
|Mate XTs|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/8WSuv_eJQtGsXeTjCGluwQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=949563F607BC591C3D94B229CD1C881F99146CD3566BE0CF5F93024C8A7C4D98)|
|Mate XTs|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/TtXiL1mWTNuq_NfId3OajQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=137E0CB6CCDA1A8FC9F9401D7CDD78284BD352B3371C5834F35277D5A3B8C5B3)|
|Mate XTs|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/UwjCx7m2Sh2XeWNTmEx-sA/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C895EE0A919FDFA2FAEA86B0662B694EC6BF760694D9C2858977D28BE1E2D7AB)|
|Mate XTs|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/0UViLUpzSHWA_2rWwaqA2A/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCB7CA2785CFB9D682B2F8F36599D78A51E8670B70807008172E5CD0C2617B34)|
|Mate XTs|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/gt-_pVeCRFCIMd7hPM3BDQ/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6276A7938B2E6D5056FA547BB5A045C208D72BC07BB566F610D6E1A4C9EEEB2)|
|Mate XTs|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/XXDBzfkUR9Csb8-kkxmcFw/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=80F2F518D93E24398FAFB11BE3890764DAA8F307E7967810D405145DFA508670)|
|Mate XTs|三屏态（G）(横向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/A5Np1-mIS1KYtRAxQeDhRQ/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8FEEC57D809EFC35B80AF04275050374F1B44D72908AF41126EB7502AB05CB)|
|Mate XTs|三屏态（G）(横向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/7GXpX4r4RbGLOpD_etdVBw/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C41EF4FE0D142037CE7A3D3CF2D03B334B2D220B0DE83949E4975D99793C6CCD)|
|Mate XTs|三屏态（G）(横向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/cRDmsMVuRvmJDG0zk35IRA/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D900B01B9F29F67CB0FC1807B4200D4C605989EADC68C6EDD978940D487A5E90)|
|Mate XTs|三屏态（G）(横向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_8XSeqMyTPKzG2obry_ZcA/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE28E38D052E2BDE6742909134DD44C50445517359F678E763C103C7BD3E99CB)|
|Mate XT 2|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/6HHIedrTSmyLdchOJ6k5Jg/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=08982387FF7E6F202E5183E5EC2B5C96654034DD6ACCB3AD9BA504D748CB270C)|
|Mate XT 2|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/MHtQtNz_RKCXirvNVY0o6A/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=92AB402D688F92F40FCE3489F3F1811B19D40F82B492B6C1DEB20327EE33077C)|
|Mate XT 2|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4mqm6-lFRaaKCTgNGqheAA/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0E6FDFB819A32548CD2F31BE7F9CC27B0D3B02C860DBA268A413D23E802B21)|
|Mate XT 2|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/75XaYt5UTzCtTn9lxfkoPg/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3E1596182B7E9BB0685280CF0F5E6FAA7A473DA1997DB464DA90BAB82906A91)|
|Mate XT 2|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/aS-TIdTJTIaVA0CEu12SRg/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=25221A530667AE766D447DF23967E71E8F8D5A7EFD6F4F749A063FF79A5775EE)|
|Mate XT 2|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/8cdk_pFjT7mRgf-V6BBngg/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=04518A29226E7A01862E26468627649CC120809BCB89BDF2D039242F05350B16)|
|Mate XT 2|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/4Ua8L2LBQF--5uYiuyuofQ/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EBAA4E295D44A95C7089710DE021D8D0D3C9B32A3698C0445F274B7C49BA51C)|
|Mate XT 2|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/wwchr4gZRlmrMOZ_DuTe-w/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2F043009265D49CBE55AE916C6DEB9395E65D8E755ACA63E4D61FB902A25A99)|
|Mate XT 2|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ai_u2xBOQQizH9zVMi9DQQ/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=397E4CD27E83D651C48D7F174171E6A9D737F05590ACAFBED1C63F0F679ED06E)|
|Mate XT 2|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/MFEBVc2kT9qn6W_vhEGuuQ/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=858DFDF9A160A7AE21EA3BD3D97C7D47CB60985757CE47FFBED59069365D8D41)|
|Mate XT 2|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/pJU3PCMjR5ipfkB1Swqe6A/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E9D3042627DB6D8777F70C7CC4842D65EFA7B1F8139E7769412EE7A5FBDA18C)|
|Mate XT 2|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/REbUPU-9Si6vSoDnIHOE2Q/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5227B149B6562DBF4DD6F9402CCB880299E88947138E260F05BE10997EB76B01)|
|Mate XT 2|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Bi5blEp-Tvu6v69O8K_EzA/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AD006B6A549993DDA54D6285EBBCF5EE4F65C5EF15CCE5E5E9DE5583B301E00)|
|Mate XT 2|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/DdAjHnjTRHCobyooDnsh2A/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=93250C5823685CA7A7650DB10F094DB4CE9C1AD04E023B2FD91B148DFBD079F2)|
|Mate XT 2|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/n0ugvB1JSryfyU-AXikB_g/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF5CB4FBAB88BF679C020666ADDAD3392A5067D21FAEB160C1A690A2DF474AD)|
|Mate XT 2|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/6LnA3scMSRyDZXLWfvEpzg/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1F2494E33DBD1A39AA24ED51C3D69A46D54AA19439D69825BE432F77E0ABF9C)|
|Mate XT 2|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/3_mCJs9VQPOe8SSOXm7iJA/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4D43B4F9C46A4D3D8EC51E3C9AB52C65337C67C8EAF7576CD035A53BB82E45E)|
|Mate XT 2|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/uZxVC9CQSo6xi6yovEpNZw/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=651043740051B3C3A9567FCEF9B017F18D1D29698A4F7CB5603095C47A581681)|
|Mate XT 2|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/6D6kvADbSmWIijXASIHD4A/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE73EE2A321E57AC6D9B5419E20BB16951C56A69C10CFAE4A60C167C1FBF455D)|
|Mate XT 2|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Qc8C1NnPQs-praikirChtg/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BB03C98DB1946177971263A86538106F23F88BF75400A8D5BFA39405D958280)|

相机预览流旋转角度=(镜头安装角度+屏幕旋转角度)%360，在设备状态改变后（如横竖屏旋转）需要重置相机预览流，更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。
> 说明
>
> Mate XTs的双屏态（M态）及Mate XT 2的RM态下，前置相机功能可用，但由于设备开合角度和用户位置的限制，成像效果或使用体验可能不理想，因此不推荐在该状态下使用前置相机。

### 设备折叠能力

三折叠屏拥有9种折叠状态，在不同折叠状态下展现出不同的特性；可将其理解为左右两块双折叠屏组合而成，左右两块折叠屏各自包含3种折叠状态（折叠态/展开态/半折态），整体即为3×3=9种折叠状态。

通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。通过[display.getFoldDisplayMode()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfolddisplaymode10)接口可获取折叠设备当前的屏幕显示模式，返回结果可参考[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)。下表以Mate XTs产品为例，展示了三折叠的折叠状态和属性。

|[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)|[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)|效果图|
|:-----------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FOLD_STATUS_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Lu-3tLXHTim9uGVdYh16-Q/zh-cn_image_0000002810651138.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=511BA7391759336F0F9F632FFD6202F489CDA46D04D482DD4C4D46A7246FE0FA)|
|FOLD_STATUS_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/_sJwF1KdRsS2ZlNtAXhMOw/zh-cn_image_0000002810491136.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=857B68DCD24BE85DF75BA9CBF9F1505B512469D98BE5322346D38AE86D1B6204)|
|FOLD_STATUS_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/PkbvHRgpTpqSuu2bVYGeEA/zh-cn_image_0000002838651059.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D1BD0F9C348DBEBE768956C4593F08B4D1D3F098ADFE7EC97497F3733079959)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/mTaxjOlgSCi7DzCdaiXUtw/zh-cn_image_0000002838771071.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9734CFA04E59518D3306E3B02D7F758BDF20FC21D9F6AE78462153D1A4FD930)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/kX8nPho1QpK-8hh3fpxhHA/zh-cn_image_0000002810651140.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=02ED907FC94FF512D5C6D8A0C5C29C31BA484599AF695D5662D1C02DFDEE1747)|
|FOLD_STATUS_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/NNTjuP56Skmt9VJbqLznHA/zh-cn_image_0000002810491138.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B7FF3359B40DFA8365966B9D6EC9145E73E8D2F81BCBA8A9F5F5D36EDFE1395)|
|FOLD_STATUS_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/3NYN4IMjRRqcFQ2sIxswdQ/zh-cn_image_0000002838651061.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F43B01D24A140E7ADE84E72AC52999B1DDB9AFC3910BE8FCB40EA3D9F845B9)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/OOYM0d3-QI2s6z-9a72zGg/zh-cn_image_0000002838771073.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C5A2C043181067D902B79E024C78A3928EDEF087D420545A2072430C6290E97)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/JeMi40kjScGf7-bCZDLz8g/zh-cn_image_0000002810651142.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF0FC3398D8F4428BDB4C76837069974E33C7E2C6DFD0FC4697E843B3B72778)|

> 说明
>
> * 布局适配应优先基于响应式断点，而非设备折叠状态。统一通过横纵向[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#断点)判断页面布局，确保在不同屏幕状态下实现一致的响应式表现。切勿直接以设备折叠状态作为布局判断依据，避免因设备差异导致显示异常（如Pura X的FOLD_STATUS_EXPANDED状态对应的是展开态，为直板机布局；而三折叠的FOLD_STATUS_EXPANDED状态对应的是双屏态，应为大方形屏布局）。
>
> * 仅悬停态等特殊场景可针对性优化，此类场景可借助折叠状态实现专属布局设计，效果可参考[典型悬停适配案例](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141#section12307164615117)。

## 创新与体验提升

### 交互跟手

三折叠的双屏态和三屏态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双屏态和三屏态下的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹窗和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿**：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/WpzjxWcwRim6AxYnXrR3YA/zh-cn_image_0000002810491140.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C732FF831DA6F4F8BA439AE1B5B12415C4911CE28811FEA68DCEC6E35280DAA4)

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框**：为了减少用户操作路径过长的情况，在双屏态和三屏态可通过跟手弹窗进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/QPTntaMpTUagmsm_RA1hFA/zh-cn_image_0000002838651063.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D870987ACC734F3ED5E31B3A9656F90BFFFE2031839816AA3FC88318903078D)

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态**：在单屏态，半模态窗口通常从屏幕底部弹出；在双屏态，建议窗口居中显示；而在三屏态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手弹窗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/x2q0KZtPQMK7gvD2kO0r4g/zh-cn_image_0000002838771075.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BF28638FA51626163C2CAE41EC454609EEBF6D69B14FE57C4F1DEB0D5433F83)

### 悬停态适配

Mate XT系列在双屏态下可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ogvmri8oTRieQhzr3gc2Hw/zh-cn_image_0000002810651144.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=02B65FEEDC7E5A64D5BDE94B742A94C732792FBEB6637A4BEE5B911A53410176)
> 说明
>
> 由于硬件形态存在差异，Mate XT 2不支持悬停态。

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如三折叠设备在单屏态、双屏态和三屏态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#开合连续)章节。

### 悬浮组件

三折叠设备具备单屏、双屏、三屏三种形态，借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配双屏态和三屏态的分区操作，同时保障单屏、双屏、三屏形态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/bBUYIS3jRO-pr6KeH5OZZg/zh-cn_image_0000002810491142.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F8E87201A2B94D0B2C22CEE85DA77A0478DE57F22A8697BE427294BDB0D23CD)

### 视频自适应沉浸

三折叠设备具备单屏、双屏、三屏三种形态，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#视频适配不同尺寸屏幕)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/qe7YvxZ6QwyQ7p1BmGUhdQ/zh-cn_image_0000002838651065.gif?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=692D9CF4A07C143B3C43B40812B518F0856C4A912D37DF14ABB587FE660AF80C)

### 手写笔适配

三折叠的交互方式主要为触控屏，常见的操作有点击、双击、长按、拖拽等，应用可根据这些操作进行功能适配，详情可参考[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)。

Mate XTs及Mate XT 2产品搭载手写笔，支持无感连接与低延迟传输，开盒即用，适用于全局批注、提笔速记及按键遥控等功能场景，实现流畅自然的书写与交互体验。系统提供的[Pen Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pen-introduction)能力，可助力开发者灵活接入手写套件、全局取色、一笔成形等接口，提升书写交互的扩展性与创作效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/gxWBfRA1QU2yLh7msqfU7A/zh-cn_image_0000002838771077.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A46CB1C5992E39BC102AB1331EA3C2D6E48B707E5ED852F933B9095A6CD4B9A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/XC2R7U9aSMaTqY3wi4_Bhw/zh-cn_image_0000002810651146.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=3069673146CEB0608BF9A225398F0335964FC343F71679BBC719B974B3ECBD80)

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
> 2. display.isFoldable、display.getFoldStatus、display.getFoldDisplayMode等折叠状态接口：该类接口无法区分双折叠、小折叠、阔折叠与三折叠设备，扩展性较差。多数折叠屏开合过程中出现的布局异常，均是直接以折叠状态、折叠显示模式作为布局判断条件所致；不同折叠屏即便处于同一折叠状态，屏幕实际属性差异较大，若共用一套布局易引发显示问题。

**展开态应用启动页面未铺满屏幕，出现异常布局**

问题描述：在折叠屏展开态启动应用时，应用的启动页面未铺满整个屏幕，出现白屏区域或者启动页被截断。

可能原因：应用未配置增强启动页。

解决方案：应用需要[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)，配置后启动页面中的背景、图片和图标等资源能根据窗口大小自适应填充，保证启动页面在不同设备形态上正常显示，配置中各标签的说明可参考[startWindow标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#startwindow标签)。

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
|:-------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|**效果图(充电口朝下)**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/JK6ouBJST2Sth2Uo1x-NTg/zh-cn_image_0000002810491146.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC41BD3843E0B580BDA967C42BBDD025F0332C6E745DD97A916F06B97822B17)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VW9_dq1FRJidKjvf1-LyyQ/zh-cn_image_0000002838651067.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=F98CA4A2D6F57E53B40B89F915214D75221D9583246C00A98595955F4944F33A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/B1kFKw2qTNGJyjmJiT3t7A/zh-cn_image_0000002838771079.png?HW-CC-KV=V1&HW-CC-Date=20261221T123430Z&HW-CC-Expire=31536000000&HW-CC-Sign=189F9FB93CF992757541670221F55F6302B5809DAF6AEC467600E06EB0DFE348)|
|**屏幕旋转角度([Display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#display).rotation)**|0|0|0|
|**屏幕显示方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))**|PORTRAIT竖屏|PORTRAIT竖屏|LANDSCAPE_INVERTED反向横屏|

