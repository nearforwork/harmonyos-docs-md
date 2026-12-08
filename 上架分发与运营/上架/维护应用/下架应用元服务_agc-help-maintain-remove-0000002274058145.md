# 下架应用/元服务

如果您当前在架的应用版本存在问题需要下架，或是不想再上架当前应用，您可以申请从华为应用市场下架该应用。应用下架后，用户将无法从华为应用市场搜索到该应用，此时应用会进入草稿状态。如果您想重新上架应用，可以直接在此草稿状态的应用版本基础上编辑、修改，然后重新发布。
> 说明
>
> 下架应用仍会占据包名，只有[删除应用/元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-delete-0000002271413701)才会释放包名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/f7amMu1ESYmPAneZhrim4Q/zh-cn_image_0000002719089168.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD476B148D868457AC1C00E17BD081569C89A1E7AF117A35ADC90F274FF83CD8)

## 前提条件

您想要下架的应用版本在HarmonyOS 开发者中心中为在架状态，其他状态下的应用版本不支持下架操作。

## 提交下架申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 在左上角的应用列表中筛选您的应用。
3. 左侧菜单栏选择"分发 > 应用上架 > 版本信息"。
4. 点击待下架的版本，进入版本信息页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/qiG6vglrRMOh7ngffVLoig/zh-cn_image_0000002765468935.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=545F15B754E82571E0CEDB5271E3B78ED1D14FBC02393FCD8483A79E9CAC297E "点击放大")

5. 点击右上角的"申请下架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/FlQbSQS2SfCg9LYuA2nBeQ/zh-cn_image_0000002735949496.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=08E6DE93F935D26CE10C15668F0573A1A0C7F5AA4E1617F2EC7BA5C4212A70E3 "点击放大")

6. 在弹出对话框中填写下架原因、备注（可选）后，点击"确认"。
   * 分阶段发布（7天内自动更新）版本 说明
     >
     > 下架分阶段发布（7天内自动更新）版本的申请审核通过后，将无任何在架版本供用户下载，请您谨慎操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/3jQEd9h8TlO2957LqUMVOQ/zh-cn_image_0000002718929238.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3487E5F191A14FC38B6A2817C45640A8B7EE4C61DB6DA580BF23A6EA6B6A8256)
   * 非分阶段发布（7天内自动更新）版本 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/I562c4f1Tg2z5AFNOdR6uw/zh-cn_image_0000002719089180.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C4ACE8CE57364B961B948CF482D70E27C987F8E39D8AF08C65598D392A6A6CD)

7. 针对游戏应用，点击"申请下架"后，在弹出对话框中填写下架原因，并选择是否停服。
   * 如果"是否停服"参数您选择"否"，请输入客服联系方式以及不停服原因，点击"确认"完成游戏下架申请。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/5oC0tx-YRJedv6UE4fvpUA/zh-cn_image_0000002765483585.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=8841E5E7EB402C0DAC3BAD9971016001F58F020D66E2F60FB5D9C021A6F02F62)

   * 如果"是否停服"参数您选择"是"，请填写下方相关信息，包括关闭服务器时间、发布停服公告时间等。填写完成后，点击"确认"完成游戏下架申请。 说明
     >
     > 当游戏停服时，为保证用户体验，请：
     >
     > 1. 在游戏关服前至少60天发布停服公告通知玩家，并同时申请游戏下架；
     >
     > 2. 在游戏关服前至少30天关闭充值，为玩家预留消耗充值的时间；
     >
     > 3. 关闭注册时间必须早于关闭服务器时间；
     >
     > 4. 用户补偿策略仅支持：
     > * 道具转移：仅支持贵公司旗下其他当前华为在架游戏（需提供具体可选游戏名称）和具体转移策略。
     > * 游戏内补偿：具体礼包内容或道具名称/数量。
     > * 退款：需提供具体退款方式和策略。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/KLPF7Bj_StizEGZhnG5x7g/zh-cn_image_0000002738186512.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B91063DB1D9A285A5817663147221E4B21131B7C4A631DEF0C9C1789225E4F00)
8. 应用下架申请提交成功后，应用状态更新为"下架处理中"，华为方会在提交审核后的1-2个工作日内处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mMm7z4VNQEuxr5e7UYsr8A/zh-cn_image_0000002765309919.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC302EEC1FA8D74CCD4E8B6A082485D29294422817DEAE92954B76A1CF627763 "点击放大")

   审核通过后，应用状态将变为"被开发者下架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/AXEAFbQZQ7WMxD5DpzbVig/zh-cn_image_0000002765469813.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=22778D02F978836543E979B50BD40638F5433B5D33849C8AFC289D2EECE5B2B7 "点击放大")

在下架申请审核通过前，您还可以执行"催审"或"撤销下架申请"操作。

## 催审

1. 在版本信息页面，点击右上方的"催审"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/w1IAHL9pQL6zmXW0pxj2Sg/zh-cn_image_0000002735950368.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D4F0133CD98BFF98A3544F30A1EBA61442842A18EC8FC0D445E1F39EF6A9705 "点击放大")


2. 在弹出对话框中，点击"确认"。

## 撤销下架申请

1. 在版本信息页面，点击右上方的"撤销下架申请"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/SeJu2MSFSWWTk06cg7rCeQ/zh-cn_image_0000002735790476.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=59BD0365D3603646A1ACA391F78332FA62734DD27719A8D695DA1F386B5D4126 "点击放大")

2. 在弹出对话框中，点击"确认"。

## 重新上架应用

若您想重新上架已下架的应用，您可以在填写应用信息和版本信息后，点击"提交审核"申请重新上架应用。待审核通过后，应用将重新上架。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/7fZcaLC0T3W_ooKct_r9zw/zh-cn_image_0000002765309923.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDE73A90F25BB92833FAC38FD4948322C1831D52E09AADA50D0FEEE1B5E121E1 "点击放大")

## 撤销待上架应用

若您的应用已经通过审核，但未到指定上架时间，此时应用处于"待上架"状态。您不想再上架该应用，您可以点击"撤销上架"，撤销上架操作不需要人工审核。

1. 在版本信息页面，点击右上方的"撤销上架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/M2F-UsmZRB2e32b2hjwHBg/zh-cn_image_0000002765472271.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B8DAE3CFA53454BAD5601291541826819653967290FA4217D1FED88E12E3B0 "点击放大")

2. 在弹出对话框中，点击"确认"。 说明
   >
   > 如果撤销上架的应用再次申请上架，需要重新提交审核，请确认后再进行撤销操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/eNXZGftSTPGwY3sOqYURsA/zh-cn_image_0000002719089154.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA6613A9EA538DDD0D1BA4B46EBBB86A3FD7592F9C75DF527C10D16E28416AB1)

3. 撤销上架操作提交成功后，应用状态更新为"已撤销上架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Tv3-HqQOTA225Zob5qGupQ/zh-cn_image_0000002765473189.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7A9829CB06CA97D1E1F7248678A57C79D8C7B87669934C284A77EECDFDB5C8E "点击放大")

## 重新上架已撤销上架应用

应用撤销上架后，会进入"已撤销上架"状态。您可以直接在此应用版本基础上编辑、修改，然后点击"提交审核"申请重新上架应用。待审核通过后，应用将重新上架。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/pTPXwOL6SsCLdJx1Ch75dQ/zh-cn_image_0000002735953738.png?HW-CC-KV=V1&HW-CC-Date=20261208T054230Z&HW-CC-Expire=31536000000&HW-CC-Sign=24DB13D96E3895226AA8984FE6C67B5D6DA32F2E72A4C83CDF991A262871260F "点击放大")
