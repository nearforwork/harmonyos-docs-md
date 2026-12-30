# 发布HarmonyOS应用（按设备类型上架）

> 注意
>
> 我们正在逐步为各个应用开放发布HarmonyOS应用（按设备类型上架）。如果您希望体验此能力，但您的应用尚未被覆盖，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/?channel=ICS0000)与我们联系。
>
> 工单"问题分类"请选择"上架与运营-应用市场-应用发布"，并在"问题描述"中提供您的开发者名称、开发者ID、应用名称、APP ID。

如果您已经具备该能力，您可以直接[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506?docScope=all)，此时您就可以按设备类型提交多版本应用。

按设备类型解耦上架应用时，支持设备从module.json5的deviceTypes字段处获取，如需修改支持设备，请修改包体该字段并重新提交。

版本信息页面新增版本支持设备图标展示。

## 版本信息列表

新增设备类型图标

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hApbbeL8T_27M3OQwMTp-A/zh-cn_image_0000002806677422.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=089942E411CB817C85107CB5A0E6F8BD35FD49D1151403B40FC7766AD356AA76)手机；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/MvKPa-u2Q5Stm5s3mz5q8g/zh-cn_image_0000002806517486.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BFA2EABB2B8E916656826D557A6B437F59B9F58AD335AC5FC4BBCBB4333339F) 平板；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/62BwKkLYTVu3N81aLZTyxw/zh-cn_image_0000002806677424.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C9BCF33890754B35B770471A593B05ECB069C59BAB9C17F21566EC614BA1A5) 大屏；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/JKw2EuPOROq9B_cREQwT7A/zh-cn_image_0000002806517468.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D85750C3BC658D6CADEEB74C8B1554D240FD0C263BB16CFD21FFFA040BF0D183)PC/2in1；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/4tWyYY7EQS6gnH_8YysP4A/zh-cn_image_0000002806517494.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=019B78728E3B070BC6C892395ABFDD2FB4DDE3778C2B3EC06F96983BE74E7B6E) 智能表；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/CCzHLLLCRkS_TL1Y-Tz59w/zh-cn_image_0000002806677400.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=26406701602645FCA31F4682D2956BC0B94C11393F788A92F55DFDC06F325C88) 车机

1. 版本信息仅显示各个设备端当前在架版本和新提交版本；
2. 单个设备类型下同一时刻仅有一个待提交版本；
3. 新上架版本号一定高于已发布版本号；
4. 版本号后跟随显示该版本支持的设备类型；
5. 当新版本支持设备多于或等同于历史版本支持设备时，新版本审核通过，历史版本自动下架；
   * 版本1.0.0 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/_KIZoWU3QUGHEIz28pwMmQ/zh-cn_image_0000002819064686.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E4C83CD20EDC362F4162FD653BA140B4855F2DA7C74BB5D53CACBED050375B4)


   * 版本1.0.1 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/arEiYvAeQPWy_Gl6VokLCw/zh-cn_image_0000002847264383.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE05E2CBBEBC6918B9DBE3568745082D6305ABDD08A355731ED12FFE16AC1059)

6. 设备类型包含运动手表的应用暂不支持，请等待后续开放；
7. 当新版本支持设备与历史版本支持设备无交集时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/t4nq4aPsTimrUR2ENPsBmA/zh-cn_image_0000002834877127.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C1B9865DA9B38D29DB2698764545B49BA130522B138CBFEA450B8FB95F9344)

8. 当新版本支持设备与历史版本支持设备有交集但未完全覆盖时，新版本审核通过后，历史版本与新版本均在架。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/_YsHr1qKTQyevw18VCUaTw/zh-cn_image_0000002834877131.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCEF18871E44E188BA2A3101E3DE2861EE3E8E3E04901F3599D2218EB73EE256)

## 软件版本

1. 软件版本选取列表页面新增支持设备展示，展示您的版本包支持设备图标（支持设备从**module.json5** 的deviceTypes字段处获取）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/MVhFjGIkT-WG6_7fv_pITQ/zh-cn_image_0000002806677418.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AD99B5BE826E663D79F19E71D9CF46A445C2E07C34E2D1B31F0596188CB02AE)
2. 软件版本列表会展示选取版本包的支持设备图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/EHTP4vtNQPKYo6sYgzLhlQ/zh-cn_image_0000002834877137.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A8DB5D00AE3E864E847D776FF3073BF8880B51DB40E700BABF19B49926265B4)

## 分阶段发布（七天内自动更新）

分阶段发布（7天内自动更新）支持发布HarmonyOS应用（按设备类型灵活发布），您可以正常提交[分阶段发布（7天内自动更新）](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-phased-release-7day-0000002279615726?docScope=all)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/FWfpY1tVR2WRXLIaeK7ADA/zh-cn_image_0000002834877133.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=82EE2DD9A3D0B9F1FE368093EE4215B35D0BD0FCABCA364FCC61D8147E5DA963)

**FAQ**

1. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本有设备交集，拦截该版本，提示："xx，xx设备类型下存在尚未全网发布的分阶段版本，提交新的分阶段发布版本会覆盖分阶段版本，是否继续提交？"。您可以选择忽略并继续提交，已存在的分阶段发布（7天内自动更新）版本会被新版本覆盖下架；您可以选择取消回到版本提交页面重新配置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/GdbdhBgxR0qPyu7l9ZdaYg/zh-cn_image_0000002834837157.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4D7F5E48D303CD03DA3F5534D32E21C82FE9D75ED1C4917B948C531A216DEA)

2. 待提交的新版本所支持的设备类型包含已经存在的分阶段发布（7天内自动更新）版本所有设备类型，版本可以提交。
3. 待提交的新版本和已经存在的分阶段发布（7天内自动更新）版本无设备交集，版本可以提交。

## 非公开发布

非公开发布支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[非公开发布应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-non-public-release-0000002278016482?docScope=all)。

**FAQ**

非公开发布转公开发布的校验：

1. 如果您需要全网转非公开发布，会弹出以下提示框。允许全网版本转非公开，但全网版本转非公开后，历史版本不可恢复，具体提示文案如下: "全网在架应用转非公开发布后，已安装用户将不再能够恢复历史兼容版本，是否继续？"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/ydX7TG0ARhuPjA3aaCq6eQ/zh-cn_image_0000002834837165.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=98AE4D64620E081D6EAD943E7809F8720C9443689B7636A0E86C79A37AD36532 "单击放大")

2. 全网发布转非公开发布时，新版本需全量覆盖历史在架版本的设备类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Zze7gDgyQViPjwjiyE_Etg/zh-cn_image_0000002834877141.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CDAEF1C282AFD3BF1D76F6DB3B16F35B0C22DACE2FD8207F5E738AD2C809FF8)

## 测试版本列表

### 邀请测试

邀请测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[邀请测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-invite-test-overview-0000002287701773?docScope=all)。

**FAQ**

1. 邀请测试版本提交时，包体支持的设备类型范围，不能超出"应用信息" 中的"支持设备"所勾选的范围和邀请测试版本本身包体支持的设备类型（手机/平板/PC/智能表）的交集。如果超出，版本提交校验不通过。 如果包体设备类型不超出"手机/平板/PC/智能表"，但未在应用信息中勾选，选包后下方提示："邀请测试软件包中支持的设备类型应不超出应用信息中"支持设备" 选中的设备类型。如因业务需要，在包体中新增设备类型，请在应用信息页同步选中新增的设备类型"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/N0_JfTCCTOOzbtZkKpw6yQ/zh-cn_image_0000002834877145.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BFDAB9676EE5F7E116CCEA26F072283432130E572507284DFD33E2C2FEE6CEB)
2. 测试版本的"语言"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

### 公开测试

公开测试支持发布HarmonyOS应用（按设备类型上架），您可以正常提交[公开测试](https://developer.huawei.com/consumer/cn/doc/app/agc-help-public-test-overview-0000002259136294?docScope=all)。

**FAQ**

1. 存在公开测试版本， 发布正式版本选包，审核通过并上架后系统会对公开测试版本进行下架。 提示： 此软件包与发布中的公开测试包版本相同或者版本更高，目支持设备类型重合，此版本上架后，系统将自动下架公开测试版本1.0.0（1000000）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/nzENQE6URLu7HNWZ5YgmSQ/zh-cn_image_0000002834837171.png?HW-CC-KV=V1&HW-CC-Date=20261229T110230Z&HW-CC-Expire=31536000000&HW-CC-Sign=299D4345B273CB51615273B1D2301B5FB6ECDCE6EA1585B4F5A5393F5C7059AA)
2. 公开测试素材"应用介绍截图"，"推荐图片"，"应用图标"会按照您全网版本中对应最新设备的版本继承。

