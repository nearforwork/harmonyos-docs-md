# 发布HarmonyOS应用（按设备类型上架）

> 注意
>
> 我们正在逐步为各个应用开放发布HarmonyOS应用（按设备类型上架）。如果您希望体验此能力，但您的应用尚未被覆盖，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/?channel=ICS0000)与我们联系。
>
> 工单"问题分类"请选择"上架与运营-应用市场-应用发布"，并在"问题描述"中提供您的开发者名称、开发者ID、应用名称、APP ID。

如果您已经具备该能力，您可以直接[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506?docScope=all)，此时您就可以按设备类型提交多版本应用。

版本信息页面新增版本支持设备图标展示。

## 版本信息列表

新增设备类型图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/eATvDsebSBiBB9dI84pvmQ/zh-cn_image_0000002825440567.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6E6D1D9B064BE6A2E9FFE17908B6D218AC5FF6B4D884652B3406E2DCB29DAA)手机；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/oRT3uNeLQ82NoL-IJTPfPQ/zh-cn_image_0000002797080556.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=57CA6BC152B096E35F8402FB0630892BC23746F5FED8F211CBD783521F148AAF) 平板；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/dfFdBQfBS2GmhKxn_6sRlQ/zh-cn_image_0000002796920618.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=54CF70D2DCA5690C79D66DA4F66881F20AA1F5C1748309D61C42484E5DE1A209) 大屏；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/H2VCYZzDRICBLNuCRY9IQg/zh-cn_image_0000002825360551.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=578438166429136ACF8075B1E68B29DB2DC2326FF973D9E1E0C4CBD95DD5C558)PC/2in1；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/PNRl0HTbRSON21sQMjcEvQ/zh-cn_image_0000002825440569.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2850EE4D313A4BB76FB12BA0FAA14032030BBFBAAF4286C461CE26E0AC2C3118) 智能表；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/_ba8O_zCTcaccZBi8XYbWw/zh-cn_image_0000002797080558.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=528EF38534DE9FAA891EB65166F96AF59410E386801942F9279290C6963028BE) 运动表；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/SLSB52L8QKqVT4BAIwhpTA/zh-cn_image_0000002796920620.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E40C8D7EEBF0CF0B10D3AE3652727B5B45B40F9BCEBAC2FB5301D9AC9F7EA68) 车机

1. 版本信息仅显示各个设备端当前在架版本和新提交版本；
2. 单个设备类型下同一时刻仅有一个待提交版本；
3. 新上架版本号一定高于已发布版本号；
4. 版本号后跟随显示该版本支持的设备类型；
5. 当新版本支持设备多于或等同于历史版本支持设备时，新版本审核通过，历史版本自动下架；
   * 版本1.0.0 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/zmVtownuSXeNWNc7-HHFjQ/zh-cn_image_0000002825360553.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E27B7683B40CFC7FA63BD3E1038A0F04579095D9BF09C70550D8F9008B50A6E)


   * 版本1.0.1 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/d3CbshYuSpSGiBr3A7JC8A/zh-cn_image_0000002825440571.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=AADB689F1CC4F07B082300B697E2B5D8E37E7E610C49C8410121D56E13A293E1)

6. 当新版本支持设备与历史版本支持设备无交集时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/gc1Ip1btSAex-19goLaY9A/zh-cn_image_0000002797080560.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4096DE5C48A43304F6972F8AE97D4666840FD2707A99F83C6E322EB81C39E758)

7. 当新版本支持设备与历史版本支持设备有交集但未完全覆盖时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/tdV3tmvgSoGEKD2rPdFe_g/zh-cn_image_0000002796920622.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D1E41FB1A89FE41CB74283229ED3D13190DC0C34ECB30F2957BBDC9196469FC)

## 软件版本

1. 软件版本选取列表页面新增支持设备，展示您的版本包支持设备图标（设备图标从**module.json5** 的deviceTypes字段处获取）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/P_zerYc5QmqwqTdTpxsKfg/zh-cn_image_0000002825360555.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA03B40F7C34021A9532A91C78650DB97C443D47F796361D6F755D0ACFF20C7A)
2. 软件版本列表会展示选取版本包的支持设备图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/u0a-VNiKTs2WCykXW-TRPA/zh-cn_image_0000002825440573.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EEEE81E5305C85594D6ED029088F7030C19B79EE81CA7983B0892C6DD08693C)

## 分阶段发布（七天内自动更新）

分阶段发布（7天内自动更新）支持发布HarmonyOS应用（按设备类型灵活发布），您可以正常提交[分阶段发布（7天内自动更新）](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-phased-release-7day-0000002279615726?docScope=all)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/WeWp0H9hTxa1t0vp8_Mqwg/zh-cn_image_0000002797080562.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=91B3DEE251FD229EA4B70F41F4CB2EF2CECD2CA08E153A2414CFBCFFE2576218)

**FAQ**

1. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本有设备交集，拦截该版本，提示："xx，xx设备类型下存在尚未全网发布的分阶段版本，提交新的分阶段发布版本会覆盖分阶段版本，是否继续提交？"。您可以选择忽略并继续提交，已存在的分阶段发布（7天内自动更新）版本会被新版本覆盖下架；您可以选择取消回到版本提交页面重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/DYAM_smBRsejIMG_VuI4Nw/zh-cn_image_0000002796920624.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=946352C2924DA330613205E0806D4C019497C41038EF3CCF0E77F4C335CE6979)

2. 待提交的新版本所支持的设备类型包含已经存在的分阶段发布（7天内自动更新）版本所有设备类型，版本可以提交。
3. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本无设备交集，版本可以提交。

## 非公开发布

非公开发布支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[非公开发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-non-public-release-0000002278016482?docScope=all)。

**FAQ**

非公开发布转公开发布的校验：

1. 如果您需要全网转非公开发布，会弹出以下提示框。允许全网版本转非公开，但全网版本转非公开后，历史版本不可恢复，具体提示文案如下: "全网在架应用转非公开发布后，已安装用户将不再能够恢复历史兼容版本，是否继续？"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hW8H0Sy3Sz22MIFo2tqroQ/zh-cn_image_0000002825360557.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB82F24199987117435E1878F9225C04EB873E93BACF0BA3AC94E6BC6111C8BC "点击放大")

2. 全网发布转非公开发布时，新版本需全量覆盖历史在架版本的设备类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/HOhhAH4fRPKwM5Akn3PnxQ/zh-cn_image_0000002797080564.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD09CB6BCE896C135DE82D0FB1A8CBB4E18D792FCC1CBBEA9357753DF1A619C)

## 测试版本列表

### 邀请测试

邀请测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[邀请测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-invite-test-overview-0000002287701773?docScope=all)。

**FAQ**

1. 邀请测试版本提交时，包体支持的设备类型范围，不能超出"应用信息" 中的"支持设备"所勾选的范围和邀请测试版本本身包体支持的设备类型（手机/平板/PC/智能表）的交集。如果超出，版本提交校验不通过。 如果包体设备类型不超出"手机/平板/PC/智能表"，但未在应用信息中勾选，选包后下方提示："邀请测试软件包中支持的设备类型应不超出应用信息中"支持设备" 选中的设备类型。如因业务需要，在包体中新增设备类型，请在应用信息页同步选中新增的设备类型"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/JavZwtf9RA-zXSlv6y8E7g/zh-cn_image_0000002796920626.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F8A8021B671CB11CEDEBD8AAB6101B9BD659DC284DE1C1B8CB66F89B5FEF5E)
2. 测试版本的"语言"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

### 公开测试

公开测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[公开测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-public-test-overview-0000002259136294?docScope=all)。

**FAQ**

1. 存在公开测试版本， 发布正式版本选包，审核通过并上架后系统会对公开测试版本进行下架。 提示： 此软件包与发布中的公开测试包版本相同或者版本更高，目支持设备类型重合，此版本上架后，系统将自动下架公开测试版本1.0.0（1000000）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/5NuNIXoyR4S6r2GP6o2Y-g/zh-cn_image_0000002825360559.png?HW-CC-KV=V1&HW-CC-Date=20261216T063630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F160FA0CD9155A227DC718B136443682DCF55C3333A4CCD9CC630AB95023CEF)
2. 公开测试素材"应用介绍截图"，"推荐图片"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

