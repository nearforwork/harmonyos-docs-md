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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/eATvDsebSBiBB9dI84pvmQ/zh-cn_image_0000002825440567.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9C9900C6029F7BAE8D17A72D9A557158E2FED829D18D2A6CFF98C83E60622F6)手机；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/oRT3uNeLQ82NoL-IJTPfPQ/zh-cn_image_0000002797080556.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E6B7575805F2B0639C9955A27C5E3760CEBDCE8F1BC2ED60EB4D3FEBDFE07EE) 平板；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/dfFdBQfBS2GmhKxn_6sRlQ/zh-cn_image_0000002796920618.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=895C38E25B86D173A80A0413515776B099AEE08D53A9FC346FED5F365FDECFE5) 大屏；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/H2VCYZzDRICBLNuCRY9IQg/zh-cn_image_0000002825360551.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D84FBCB27A0B785509799702C6E25046524197C5325E3321A13F138203D55C)PC/2in1；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/PNRl0HTbRSON21sQMjcEvQ/zh-cn_image_0000002825440569.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E472D507BB7B47C85867F795F6DF7367AD447697E86AEF30CFE50199EC2E12) 智能表；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/_ba8O_zCTcaccZBi8XYbWw/zh-cn_image_0000002797080558.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=5930A672238A857DEB9C2BB18C687C10E1F9F7924FFB79338DFADAF7C8080B15) 运动表；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/SLSB52L8QKqVT4BAIwhpTA/zh-cn_image_0000002796920620.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=162A898DB08B7203C6A904685B0247471FF866800928DEC371D373030A5DFC57) 车机

1. 版本信息仅显示各个设备端当前在架版本和新提交版本；
2. 单个设备类型下同一时刻仅有一个待提交版本；
3. 新上架版本号一定高于已发布版本号；
4. 版本号后跟随显示该版本支持的设备类型；
5. 当新版本支持设备多于或等同于历史版本支持设备时，新版本审核通过，历史版本自动下架；
   * 版本1.0.0 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/zmVtownuSXeNWNc7-HHFjQ/zh-cn_image_0000002825360553.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6FA4700F5DDB2886FB01A36E829AD5E87748265807CA576AA32A8F27887C269)


   * 版本1.0.1 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/d3CbshYuSpSGiBr3A7JC8A/zh-cn_image_0000002825440571.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CEC5DF54DA29AFA400B85C7877936D8DCD2A629062E8BF842FA6C82E01BF2C9)

6. 当新版本支持设备与历史版本支持设备无交集时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/gc1Ip1btSAex-19goLaY9A/zh-cn_image_0000002797080560.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7459A5DCFD09411ECB5A7F0B231BA57EE1B7FCFA88C98E417ED0B94D66B12EA)

7. 当新版本支持设备与历史版本支持设备有交集但未完全覆盖时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/tdV3tmvgSoGEKD2rPdFe_g/zh-cn_image_0000002796920622.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E30CEBAFE491F2404D67F7E3A7D1C76B9F6879487E1AB83942332C23D5D8225)

## 软件版本

1. 软件版本选取列表页面新增支持设备，展示您的版本包支持设备图标（设备图标从**module.json5** 的deviceTypes字段处获取）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/P_zerYc5QmqwqTdTpxsKfg/zh-cn_image_0000002825360555.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C657A2A52B4705C0AA7FEA8624E31554944FB77E81771FAD1E86EF830741A86)
2. 软件版本列表会展示选取版本包的支持设备图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/u0a-VNiKTs2WCykXW-TRPA/zh-cn_image_0000002825440573.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E9076113A3051CD6B246B5AE99304852C070E744EF198B2F6878A12AB9EB9A)

## 分阶段发布（七天内自动更新）

分阶段发布（7天内自动更新）支持发布HarmonyOS应用（按设备类型灵活发布），您可以正常提交[分阶段发布（7天内自动更新）](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-phased-release-7day-0000002279615726?docScope=all)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/WeWp0H9hTxa1t0vp8_Mqwg/zh-cn_image_0000002797080562.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CAC2E57B227B7791369CF123D7858F7E950213640200E110BECC462075C4D48)

**FAQ**

1. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本有设备交集，拦截该版本，提示："xx，xx设备类型下存在尚未全网发布的分阶段版本，提交新的分阶段发布版本会覆盖分阶段版本，是否继续提交？"。您可以选择忽略并继续提交，已存在的分阶段发布（7天内自动更新）版本会被新版本覆盖下架；您可以选择取消回到版本提交页面重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/DYAM_smBRsejIMG_VuI4Nw/zh-cn_image_0000002796920624.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D014D7EF108376113E6B9F868F3A7AFA3FADD5B791A2160F59416884A3608E7)

2. 待提交的新版本所支持的设备类型包含已经存在的分阶段发布（7天内自动更新）版本所有设备类型，版本可以提交。
3. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本无设备交集，版本可以提交。

## 非公开发布

非公开发布支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[非公开发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-non-public-release-0000002278016482?docScope=all)。

**FAQ**

非公开发布转公开发布的校验：

1. 如果您需要全网转非公开发布，会弹出以下提示框。允许全网版本转非公开，但全网版本转非公开后，历史版本不可恢复，具体提示文案如下: "全网在架应用转非公开发布后，已安装用户将不再能够恢复历史兼容版本，是否继续？"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hW8H0Sy3Sz22MIFo2tqroQ/zh-cn_image_0000002825360557.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=A97B052DED4C87828A8A0AFF2470055DC16789631840D9A39BA0DD361A896958 "点击放大")

2. 全网发布转非公开发布时，新版本需全量覆盖历史在架版本的设备类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/HOhhAH4fRPKwM5Akn3PnxQ/zh-cn_image_0000002797080564.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=79A352EE31CEF51537934066758C4140BE913BCCD9F7F54D0590951736240A6F)

## 测试版本列表

### 邀请测试

邀请测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[邀请测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-invite-test-overview-0000002287701773?docScope=all)。

**FAQ**

1. 邀请测试版本提交时，包体支持的设备类型范围，不能超出"应用信息" 中的"支持设备"所勾选的范围和邀请测试版本本身包体支持的设备类型（手机/平板/PC/智能表）的交集。如果超出，版本提交校验不通过。 如果包体设备类型不超出"手机/平板/PC/智能表"，但未在应用信息中勾选，选包后下方提示："邀请测试软件包中支持的设备类型应不超出应用信息中"支持设备" 选中的设备类型。如因业务需要，在包体中新增设备类型，请在应用信息页同步选中新增的设备类型"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/JavZwtf9RA-zXSlv6y8E7g/zh-cn_image_0000002796920626.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC551D19A9DF8F5F50E1DA79D53927A987DE76FA240C65C36C29335D064BF531)
2. 测试版本的"语言"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

### 公开测试

公开测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[公开测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-public-test-overview-0000002259136294?docScope=all)。

**FAQ**

1. 存在公开测试版本， 发布正式版本选包，审核通过并上架后系统会对公开测试版本进行下架。 提示： 此软件包与发布中的公开测试包版本相同或者版本更高，目支持设备类型重合，此版本上架后，系统将自动下架公开测试版本1.0.0（1000000）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/5NuNIXoyR4S6r2GP6o2Y-g/zh-cn_image_0000002825360559.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=464C255CB9D1FA1E8B1CF7658CBED1C4D7FC7FBD68C1FCB4BDBF74DB85E085E5)
2. 公开测试素材"应用介绍截图"，"推荐图片"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

