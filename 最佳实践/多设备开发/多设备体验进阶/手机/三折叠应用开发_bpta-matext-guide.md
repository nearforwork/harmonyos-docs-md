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
|**Mate XT**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KeEZPNebS0GaMqRv7Ap2WA/zh-cn_image_0000002838651049.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA2E86D517CDCD54816969FCD87239AC77E6AE51AF8448C0BC839A8A5DD75D80)|
|**Mate XT 2**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/QQJkDlnnQWWHR5kwOM4c5A/zh-cn_image_0000002838771059.jpg?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=229D2E89FAB129C483FF049209D65EA0AF72E11BF0D6712324F68073F05CFEC5)|

> 说明
>
> 本文聚焦于三折叠应用的体验提升开发指导。如需多设备开发的基础通用能力指导，请参考"[一次开发，多端部署概览](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview)"系列文章。

## 产品硬件说明

### 屏幕规格信息

本章节以Mate XTs和Mate XT 2的常用屏幕形态为例，介绍三折叠的屏幕规格信息：

|产品名称|设备形态|屏幕规格信息(宽*高)|示意图|
|:--------|:----------|:---------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|分辨率(vp)(向下取整)：350*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/PNQRcAdGQBGJ0djiXbZ_Vw/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB1E2F1599F29377A1744BA03B2AB8A2DDE26D7F372AAC04A2C6494629938CD1)|
|Mate XTs|单屏态（F）(竖向)|分辨率(px)：1008*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/4_r1ocr-SKy8pNUNLx6o9w/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8A3860E820194E5CAC4DE47D0EEB3B31D2EE51514A949E93E92E638D390A19F)|
|Mate XTs|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/cHWGbEfQTEWNvGUADL0_Iw/zh-cn_image_0000002810651130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADA57F5A6535D44EC8D20EFEEAE343D5A86D7BF58DE205786C1E74E0C47E1AB9)|
|Mate XTs|双屏态（M）(竖向)|分辨率(vp)(向下取整)：712*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/9SYNNmbcRwW53aqIYcMMPg/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=38F8545E4D59380DFB5C35F6F63C8048EB35AF32E220481A5388B0CC24125A51)|
|Mate XTs|双屏态（M）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/L5ipLqY8RR2ITGuJFleJqg/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F037C054A16194FBDC98E7B695D96E2F1BB44841D2AD7B90016FDBB4D2C861F)|
|Mate XTs|双屏态（M）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/3pFqgaouTLa4MrJANiqDmA/zh-cn_image_0000002810491128.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=03B6DDBCBE17FEACB8299A2D9DF533F5D08010FE0F69E2DF55A7E15685B339D9)|
|Mate XTs|三屏态（G）(横向）|分辨率(vp)(向下取整)：1107*776|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/hWXozSbgSgqlQXV2ZwwUCg/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E70666574B1CD319CB79C3906BAEF88A29BA012AE6DADBE47FD4F5B27905DCC)|
|Mate XTs|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/TCgm2HzQQ0WuCuWBDPZCoA/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=265112044C77284F242307B97B22A9EF3471419EDED3414602579B389133BB37)|
|Mate XTs|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/FqKJajyORZymTLPJMYAkwg/zh-cn_image_0000002838651051.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A74861E053CA569CA2BC279FF4BCA4E13386BC0E9C52C6E74D664BA333FB854)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(vp)(向下取整)：380*814|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/9Hxd7lFyRY-YnAedQdOeVg/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC27C7E3DB163C3D9DC8B12CC7A8F8181AEC2ABEDDEE464D6BD38D6FD0C1EB44)|
|Mate XT 2|单屏态（F）(竖向)|分辨率(px)：1140*2442|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/mLabj5ukS1iFSv6f-LWacA/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=32739C14F4D76B6C328922480099D18BD5DA036EB704B0C4D6C3313B30A480A8)|
|Mate XT 2|单屏态（F）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/g3kMnVYvRbOt0wHlSbTcUg/zh-cn_image_0000002838771061.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8017B630E1EE2EF1F1FDA75A88B4C36C9FF462700F9ACD2E03771259AEE0A2EB)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(vp)(向下取整)：378*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/MDNOhlIiRFCtk27j3c6tCw/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9131F06D17E7A13CA6F7B5FF5C913D25A128C461BD5FF0A6720F748A9082ADA4)|
|Mate XT 2|单屏态（N）(竖向)|分辨率(px)：1136*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/8-ZFxGIOSReVN-ubL4ldYw/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4727FE4F9C5F55A4C716B295CE91C5C210C37EA4829F1A8EB7373F42E8FF35AA)|
|Mate XT 2|单屏态（N）(竖向)|横纵断点(横向*纵向)：sm*lg|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/ueOxZYwGRzqclZDmE0QLGQ/zh-cn_image_0000002810651132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=70F2E6BCBB0C78537793E22EAF0D58C103453EC303B56845564B81800E9DA368)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(vp)(向下取整)：709*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Vu1PeUtIRJ2jbvnd52hgNw/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DD5DC576744F5B48166C6CFCC470E83F66F907E224A10704C9F2ED3708A202C)|
|Mate XT 2|双屏态（LM）(竖向)|分辨率(px)：2128*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/fEI3aju6TRmnTKv7gPLpmg/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C65CC3ED4BCDDEFF3D8FA6F676C0E39C0CFE0A632EC765C1D7DED710ED633BCB)|
|Mate XT 2|双屏态（LM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/IAKChxicQheW-4krXHcAFw/zh-cn_image_0000002810491130.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD258D53F2974BE3918C6A5648DA8CDCE8663BEC8E6D836F9D014A939EEDD293)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(vp)(向下取整)：682*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/ajRKb0swQmG9L5Dg0sn4Eg/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6249D31A5E106CE8F9D83A71B1C14054A813B21C0D624E34A79F11B25B4321A2)|
|Mate XT 2|双屏态（RM）(竖向)|分辨率(px)：2048*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/W-O7GX_TS-Gec-Fdy3c1bA/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D50F4B11402BC121BF259D41DBC914A308EFCCEE42E34D7D36C3F1E1D9287C8)|
|Mate XT 2|双屏态（RM）(竖向)|横纵断点(横向*纵向)：md*md|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Ufc7JTToRtWB8QIWE9f9JQ/zh-cn_image_0000002838651053.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=436346CE64CD21E2B703A32D41D1FA2FE37FB8D1F37254941F3D69C4F35D9472)|
|Mate XT 2|三屏态（G）(横向）|分辨率(vp)(向下取整)：1061*744|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/91MCUthLQNCWOJAMki7APw/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C3303F8AF732C420F6DBA8482CA906EBE12F9F245A13298279A1A4C0822F36)|
|Mate XT 2|三屏态（G）(横向）|分辨率(px)：3184*2232|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/tOwasslfRqetCxZhiV7lkg/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B675D43E96E4F1BCBEF415A13C197C9B5585CA04904C8ED92397CD677609AE2D)|
|Mate XT 2|三屏态（G）(横向）|横纵断点(横向*纵向)：lg*sm|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/eW11Q_RGRXGmbu04Rd6bJg/zh-cn_image_0000002838771065.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6E9034FA09E58C03A090DBE8FD7A4172DD964DA294E31921411AD50E74F50FF)|

### 相机硬件信息

本章节介绍三折叠的相机硬件信息。以Mate XTs和Mate XT 2的相机为例：各形态下均配置一个前置相机和一个后置相机。

|产品名称|设备形态|相机硬件信息|相机硬件信息|示意图|
|:--------|:----------|:---------|:-----|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Mate XTs|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/wyLXHoyZT0KZGWx5uEypwQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A33C6D1DA9664D071716FE4D46D02B1EB2265FB43FCC78B80DEA0F4FC0F1AE4F)|
|Mate XTs|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/e8LqlZyST0SsoLcBA_IgDQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=847FA22DB773EF261BDE6B4D191763445F267107FB1FD3CCA1E407F8A9786748)|
|Mate XTs|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/8WSuv_eJQtGsXeTjCGluwQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4715A7DD99F9AD058662EB1F2E3C1474C4BE96D9690E3A29D551F2DC4F4C7372)|
|Mate XTs|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/TtXiL1mWTNuq_NfId3OajQ/zh-cn_image_0000002810651134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF80FE4699C33A2FB1CC9752CA471F54E108B886FC2C6127BB88828373A13B65)|
|Mate XTs|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/UwjCx7m2Sh2XeWNTmEx-sA/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=72753FBEC14E2AA845286F0A3CB77E85AC2B8B5B1A96D71907F78DCE451DA95A)|
|Mate XTs|双屏态（M）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/0UViLUpzSHWA_2rWwaqA2A/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=66268F08E409C462CCAAAE6E3B53E39662F3C3A866F56F422B46F976147D9BBC)|
|Mate XTs|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/gt-_pVeCRFCIMd7hPM3BDQ/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBCBBE8CBA6A83C36B4B104C8D00C27A9FA6DCD01343362A992F89B3E77696E3)|
|Mate XTs|双屏态（M）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/XXDBzfkUR9Csb8-kkxmcFw/zh-cn_image_0000002810491132.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F852AD5D585469051FE45D5069EC836C492CE243947B8351613E8AE750155A24)|
|Mate XTs|三屏态（G）(横向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/A5Np1-mIS1KYtRAxQeDhRQ/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=494D81FB2301ACC5C499B0E2D60D7BACCE7E1F30CBDE6AB9472A895AC808F82B)|
|Mate XTs|三屏态（G）(横向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/7GXpX4r4RbGLOpD_etdVBw/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=91F222E283355DE19D37F9929E289E5EBBE1874FDC0701F3C75DAADEEC44AF0D)|
|Mate XTs|三屏态（G）(横向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/cRDmsMVuRvmJDG0zk35IRA/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5F098077B4FFACD4915706D38B565D8385DDAFD7A667B5F9092AAD557984941)|
|Mate XTs|三屏态（G）(横向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_8XSeqMyTPKzG2obry_ZcA/zh-cn_image_0000002838651055.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=27A1E5C0EFC958FBE2F31228D47CD3097910329A7C4026BCFC7618C3BB1B3E72)|
|Mate XT 2|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/6HHIedrTSmyLdchOJ6k5Jg/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA10B3F0521E732D4F49428777A64242A2A76F067493C9C06C4661155734CB6F)|
|Mate XT 2|单屏态（F）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/MHtQtNz_RKCXirvNVY0o6A/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8CA63EA10D3180F101DAB38A4F92301DDE0D9061ED6F61031A205FFD04D7450)|
|Mate XT 2|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/4mqm6-lFRaaKCTgNGqheAA/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=692966ED9AC2FE069104AFC1ECC07177B18FC9AF4597FFC9FEF20A93DB6ADA2D)|
|Mate XT 2|单屏态（F）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/75XaYt5UTzCtTn9lxfkoPg/zh-cn_image_0000002838771067.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EB210D8716A6116F9CE9EBD3D616984C6E71E509F51CE1F50F01FBF54A614E6)|
|Mate XT 2|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/aS-TIdTJTIaVA0CEu12SRg/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5934B802F87874D9B24BBADA7884775B8FC4C4EE05E32D6944578BC58C9DAB3)|
|Mate XT 2|单屏态（N）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/8cdk_pFjT7mRgf-V6BBngg/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCBA47F1C357844A1E132BC04A849B4E49438D199C87908761D5F6C64ECBFEA4)|
|Mate XT 2|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/4Ua8L2LBQF--5uYiuyuofQ/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5549EFAD2BF45AE92CE1E8069B2398F9F9146DA079B5B8356F53375E551BDC2)|
|Mate XT 2|单屏态（N）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/wwchr4gZRlmrMOZ_DuTe-w/zh-cn_image_0000002810651136.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7D1C1C548B8DE12FCFE227478E28341DD40D7B6F8C03762905654B22085051C)|
|Mate XT 2|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ai_u2xBOQQizH9zVMi9DQQ/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A58AFADF15AFCD920BDBBB347A3ED1CBC050461A033A05D5536EEB5ACABEDFF)|
|Mate XT 2|双屏态（LM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/MFEBVc2kT9qn6W_vhEGuuQ/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=58754F4B0934FC85336050AEE23D5853AF07D9C351B5658F7350A9285AC57ED0)|
|Mate XT 2|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/pJU3PCMjR5ipfkB1Swqe6A/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F540235238653160E755CD21D924ED58FB04751D44F87B56C164EA04FBFBCC10)|
|Mate XT 2|双屏态（LM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/REbUPU-9Si6vSoDnIHOE2Q/zh-cn_image_0000002810491134.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F61F8D5A85D6163F6D2F015773EA5904459250ABFDF43C66E5D8E9B49E8E891)|
|Mate XT 2|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/Bi5blEp-Tvu6v69O8K_EzA/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF0D73A219F163933C742F920002CD09F209D33C3BBB6D03B3E75B7342D19FC3)|
|Mate XT 2|双屏态（RM）(竖向)|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/DdAjHnjTRHCobyooDnsh2A/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=88DF0E025C4AF5AD6FBA7BE598F1D8B3882EB5F152FF790E8332822A72EC2061)|
|Mate XT 2|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/n0ugvB1JSryfyU-AXikB_g/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70FF238920655B2E431BC331D9A9BBC18265CCE5E64988EF145CAE5F6D137D7)|
|Mate XT 2|双屏态（RM）(竖向)|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/6LnA3scMSRyDZXLWfvEpzg/zh-cn_image_0000002838651057.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9E6EB79CF23DFB42CB68B33E4FC5D80700D9B74B842F36E8308152C53D4F88)|
|Mate XT 2|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/3_mCJs9VQPOe8SSOXm7iJA/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B93379F22A74C961034934C5AEDF45D8CA06590CDDBE6DBD16D4786683AC9B)|
|Mate XT 2|三屏态（G）(横向）|后置相机安装镜头角度|90度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/uZxVC9CQSo6xi6yovEpNZw/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=027F5128D127CF44BAF5BA267826FE21697DC5F5958DFD1F5EBC8890B8539186)|
|Mate XT 2|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/6D6kvADbSmWIijXASIHD4A/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=94C82CAEAF63976A11638BF0FA28380AF9423ECBF2F8DACD43D8A85E8A0A06CC)|
|Mate XT 2|三屏态（G）(横向）|前置相机安装镜头角度|270度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Qc8C1NnPQs-praikirChtg/zh-cn_image_0000002838771069.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3683A815C711EFA2814D159AAB21EB181F5B3F17C1E3B077274EB1CC9BC76DA3)|

相机预览流旋转角度=(镜头安装角度+屏幕旋转角度)%360，在设备状态改变后（如横竖屏旋转）需要重置相机预览流，更多相机硬件差异和开发详情可参考[相机硬件差异](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-camera)。
> 说明
>
> Mate XTs的双屏态（M态）及Mate XT 2的RM态下，前置相机功能可用，但由于设备开合角度和用户位置的限制，成像效果或使用体验可能不理想，因此不推荐在该状态下使用前置相机。

### 设备折叠能力

三折叠屏拥有9种折叠状态，在不同折叠状态下展现出不同的特性；可将其理解为左右两块双折叠屏组合而成，左右两块折叠屏各自包含3种折叠状态（折叠态/展开态/半折态），整体即为3×3=9种折叠状态。

通过[display.getFoldStatus()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfoldstatus10)接口可获取折叠设备当前的折叠状态，返回结果可参考[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)。通过[display.getFoldDisplayMode()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#displaygetfolddisplaymode10)接口可获取折叠设备当前的屏幕显示模式，返回结果可参考[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)。下表以Mate XTs产品为例，展示了三折叠的折叠状态和属性。

|[FoldStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#foldstatus10)|[FoldDisplayMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#folddisplaymode10)|效果图|
|:-----------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|FOLD_STATUS_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Lu-3tLXHTim9uGVdYh16-Q/zh-cn_image_0000002810651138.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF34BE80F715783AC41E35A3D65C5AB065F684B9BB849262150E78FC3A6CBB4A)|
|FOLD_STATUS_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/_sJwF1KdRsS2ZlNtAXhMOw/zh-cn_image_0000002810491136.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED6D248CB3B176564DE950CD6543C50B8223DB4F927147483F3306C6D7EC2D52)|
|FOLD_STATUS_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/PkbvHRgpTpqSuu2bVYGeEA/zh-cn_image_0000002838651059.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=C40527935E14255D2F487CB08C256E76F3A138121B664289F68FE116221071D6)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/mTaxjOlgSCi7DzCdaiXUtw/zh-cn_image_0000002838771071.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E24EDA41783B09B79C0FB52C5A7564005BC0082796F0AA189028D75EEE4221EC)|
|FOLD_STATUS_EXPANDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/kX8nPho1QpK-8hh3fpxhHA/zh-cn_image_0000002810651140.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D99E0598929FBC066C445AA8EC6EF161D396F728800D212932B8273331A42E7D)|
|FOLD_STATUS_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/NNTjuP56Skmt9VJbqLznHA/zh-cn_image_0000002810491138.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82966FBF381F5BE696508AA618A7267A6A8AC4FD67AB6E0389D0C25752D602A)|
|FOLD_STATUS_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_MAIN|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/3NYN4IMjRRqcFQ2sIxswdQ/zh-cn_image_0000002838651061.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F9D131FC8C87CEACF1DD4ED17F70AD027F237C44F7FBA8B853B707EF5EB6EB)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_EXPANDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/OOYM0d3-QI2s6z-9a72zGg/zh-cn_image_0000002838771073.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B7259F615B1D5E1400F5F6864BCDC1C2A2E546DE123A9E03211B638BEC2E131)|
|FOLD_STATUS_HALF_FOLDED_WITH_SECOND_HALF_FOLDED|FOLD_DISPLAY_MODE_FULL|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/JeMi40kjScGf7-bCZDLz8g/zh-cn_image_0000002810651142.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=3ECAD8D271731DF047DC07A8D0B692FC8346FE26BD8D7205408FB07AFD6973EA)|

> 说明
>
> * 布局适配应优先基于响应式断点，而非设备折叠状态。统一通过横纵向[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#断点)判断页面布局，确保在不同屏幕状态下实现一致的响应式表现。切勿直接以设备折叠状态作为布局判断依据，避免因设备差异导致显示异常（如Pura X的FOLD_STATUS_EXPANDED状态对应的是展开态，为直板机布局；而三折叠的FOLD_STATUS_EXPANDED状态对应的是双屏态，应为大方形屏布局）。
>
> * 仅悬停态等特殊场景可针对性优化，此类场景可借助折叠状态实现专属布局设计，效果可参考[典型悬停适配案例](https://developer.huawei.com/consumer/cn/doc/design-guides/foldable-0000002352875141#section12307164615117)。

## 创新与体验提升

### 交互跟手

三折叠的双屏态和三屏态拥有更宽广的显示视野，信息承载量更大，用户可操作范围也更广。为进一步提升双屏态和三屏态下的使用体验，建议适配系统全新交互能力，通过接入智感握姿、跟手弹窗和跟手半模态等新特性，让用户操作更快捷、高效。

1. **智感握姿**：系统提供感知用户当前握持手信息的能力，应用可依据获取的手部信息，自适应调整核心交互组件的显示位置，有效提升用户单手操作便捷性。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/WpzjxWcwRim6AxYnXrR3YA/zh-cn_image_0000002810491140.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1368233DEA6D5284AE21E19B9449C19F987945EC32761082D11C461AAE4DE88C)

   通过订阅握持手状态变化感知事件[motion.on('holdingHandChanged')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-awareness-motion#motiononholdinghandchanged-20)，获取到握持手信息后，更改组件的显示位置。
2. **跟手弹框**：为了减少用户操作路径过长的情况，在双屏态和三屏态可通过跟手弹窗进行展示，弹出框的弹出位置离手更近，以便用户能够快速操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/QPTntaMpTUagmsm_RA1hFA/zh-cn_image_0000002838651063.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=911A6AE748B7B0BD10200CA5D1D97A47DF7F98A9E18B8EDEA01575F41C74D007)

   构建UI布局时，可通过条件表达式判断：当横向断点为sm时，使用普通居中弹框；否则，使用跟手弹框[PopoverDialog](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-dialog#popoverdialog14)，提升大屏设备的操作效率。
3. **跟手半模态**：在单屏态，半模态窗口通常从屏幕底部弹出；在双屏态，建议窗口居中显示；而在三屏态，可以考虑跟手半模态窗口或者居中半模态窗口显示，具体根据业务需要选择。

   使用[bindSheet](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#bindsheet)绑定半模态转场时，设置半模态属性preferType为[SheetType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-sheet-transition#sheettype11枚举说明).POPUP。设置该属性后，窗口宽度小于600vp的设备将默认显示底部弹窗，其他设备则自动适配为跟手弹窗。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/x2q0KZtPQMK7gvD2kO0r4g/zh-cn_image_0000002838771075.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=38334458807037EEB150318E5633F435CD5B5B7B58CD1A112AE28D18169A9E4F)

### 悬停态适配

Mate XT系列在双屏态下可切换至悬停态。悬停态支持设备平稳放置于桌面，实现免手持体验，常用于视频通话、视频播放、拍照、听歌等不需要频繁交互的场景。这种状态下，应用需要对中间折痕区域进行避让，并对上下两个界面进行悬停态布局适配。悬停态的实现方案可参考[折叠屏悬停态](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-folded-hover)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/ogvmri8oTRieQhzr3gc2Hw/zh-cn_image_0000002810651144.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=94CB6E0141472C65A3D0AE4427280D2481AAF1A6393C00B0E56E8B595D33FE5B)
> 说明
>
> 由于硬件形态存在差异，Mate XT 2不支持悬停态。

### 开合适配

开合连续指应用在屏幕形态与窗口状态切换时，保持页面内容连贯，延续任务进度与运行状态。支持用户快速接续切换前的操作，打造流畅的切换体验。例如三折叠设备在单屏态、双屏态和三屏态之间切换时，应用页面内容保持不变、状态无缝接续，保障使用体验不受影响。具体实现方案，可参考[开合连续](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#开合连续)章节。

### 悬浮组件

三折叠设备具备单屏、双屏、三屏三种形态，借助[HdsTabs (底部页签)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs)组件的[barFloatingStyle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#barfloatingstyle)属性实现悬浮导航栏，可适配各类形态切换场景，充分释放屏幕可视区域；通过悬浮材质参数[SystemMaterialParams](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#systemmaterialparams)配置透明磨砂材质效果，提升界面通透感，适配沉浸式浏览体验。搭配[HdsTabsMiniBar](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs#hdstabsminibar)可扩展迷你标签栏，拓展多维度快捷入口，适配双屏态和三屏态的分区操作，同时保障单屏、双屏、三屏形态下交互逻辑统一，降低用户切换成本，有效提升操作效率与使用体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/bBUYIS3jRO-pr6KeH5OZZg/zh-cn_image_0000002810491142.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2D3DE1A79B6C5C04F30EE9BC1549FE8ECFFB81FF6E7834EC5452A23FEF1F22)

### 视频自适应沉浸

三折叠设备具备单屏、双屏、三屏三种形态，为避免视频播放画面在形态切换时出现拉伸、裁剪、显示比例错乱等问题，可采用自适应沉浸全屏播放方案，精简界面元素、减少视觉干扰，让用户聚焦视频画面，充分利用大屏开阔视野，有效提升观看体验。具体实现方案，可参考[视频适配不同尺寸屏幕](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-screen-diff#视频适配不同尺寸屏幕)章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/qe7YvxZ6QwyQ7p1BmGUhdQ/zh-cn_image_0000002838651065.gif?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=458BA170B89C2D3853B280D0367C72BC63FBB9A8281A906FCE89189423060912)

### 手写笔适配

三折叠的交互方式主要为触控屏，常见的操作有点击、双击、长按、拖拽等，应用可根据这些操作进行功能适配，详情可参考[多设备交互](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-interaction)。

Mate XTs及Mate XT 2产品搭载手写笔，支持无感连接与低延迟传输，开盒即用，适用于全局批注、提笔速记及按键遥控等功能场景，实现流畅自然的书写与交互体验。系统提供的[Pen Kit](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pen-introduction)能力，可助力开发者灵活接入手写套件、全局取色、一笔成形等接口，提升书写交互的扩展性与创作效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/gxWBfRA1QU2yLh7msqfU7A/zh-cn_image_0000002838771077.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=4679B63287194500D1CFE1FED7FE974DD172CFF97C6BA950F7213ED2C9F4D915)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/XC2R7U9aSMaTqY3wi4_Bhw/zh-cn_image_0000002810651146.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=174E5B0BE23F6178D76BD8628D8A026A8723F23F3241421B86D49A64048CFB28)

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
|**效果图(充电口朝下)**|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/JK6ouBJST2Sth2Uo1x-NTg/zh-cn_image_0000002810491146.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A406D99E1978B21D68675252A060CC29DCFBC3B01308B245819C55CEF9F9893C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VW9_dq1FRJidKjvf1-LyyQ/zh-cn_image_0000002838651067.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A6897966F8FDC7D32E84AE926D302A190D720D9A8FE7372F355BCEF964D441E)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/B1kFKw2qTNGJyjmJiT3t7A/zh-cn_image_0000002838771079.png?HW-CC-KV=V1&HW-CC-Date=20261218T073834Z&HW-CC-Expire=31536000000&HW-CC-Sign=365B17D305A6AB8CE2E457B85E022AB516EB8028FC5BF0A32726EAF1F61A89F9)|
|**屏幕旋转角度([Display](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#display).rotation)**|0|0|0|
|**屏幕显示方向([Orientation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-display#orientation10))**|PORTRAIT竖屏|PORTRAIT竖屏|LANDSCAPE_INVERTED反向横屏|

