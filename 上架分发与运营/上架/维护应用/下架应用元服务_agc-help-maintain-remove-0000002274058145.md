# 下架应用/元服务

如果您当前在架的应用版本存在问题需要下架，或是不想再上架当前应用，您可以申请从华为应用市场下架该应用。应用下架后，用户将无法从华为应用市场搜索到该应用，此时应用会进入草稿状态。如果您想重新上架应用，可以直接在此草稿状态的应用版本基础上编辑、修改，然后重新发布。
> 说明
>
> 下架应用仍会占据包名，只有[删除应用/元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-delete-0000002271413701)才会释放包名。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/f7amMu1ESYmPAneZhrim4Q/zh-cn_image_0000002719089168.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CBF2DB47A30A0AC8D4BC1E41415A119AC000A4677F31A8CFD8BB1447DA0E080)

## 前提条件

您想要下架的应用版本在HarmonyOS 开发者中心中为在架状态，其他状态下的应用版本不支持下架操作。

## 提交下架申请

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，进入"应用管理"页面。
2. 在左上角的应用列表中筛选您的应用。
3. 左侧菜单栏选择"分发 > 应用上架 > 版本信息"。
4. 点击待下架的版本，进入版本信息页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/qiG6vglrRMOh7ngffVLoig/zh-cn_image_0000002765468935.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B560A37B15299851A71FB9B740EA7214B48C1A8F8A0833F86F61FB32DBD975FD "点击放大")

5. 点击右上角的"申请下架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/FlQbSQS2SfCg9LYuA2nBeQ/zh-cn_image_0000002735949496.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C255C8B2283512C93875DAEA02D61E90B233D855143421E3AFE929AA45FFE08 "点击放大")

6. 在弹出对话框中填写下架原因、备注（可选）后，点击"确认"。
   * 分阶段发布（7天内自动更新）版本 说明
     >
     > 下架分阶段发布（7天内自动更新）版本的申请审核通过后，将无任何在架版本供用户下载，请您谨慎操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/3jQEd9h8TlO2957LqUMVOQ/zh-cn_image_0000002718929238.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=82C9A969B2F73595EA62290CFDC362952340CBB37DC8411E6286347ED08634A2)
   * 非分阶段发布（7天内自动更新）版本 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/I562c4f1Tg2z5AFNOdR6uw/zh-cn_image_0000002719089180.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB3777A41F9FF5844192C4FBD50F8F86B97CDB685EF9AF7503F11503104C7955)

7. 针对游戏应用，点击"申请下架"后，在弹出对话框中填写下架原因，并选择是否停服。
   * 如果"是否停服"参数您选择"否"，请输入客服联系方式以及不停服原因，点击"确认"完成游戏下架申请。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/5oC0tx-YRJedv6UE4fvpUA/zh-cn_image_0000002765483585.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=660AE530CB3B66A68B02EFA01C36E40A760963B53EF99A05A3AA331B716562B4)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/KLPF7Bj_StizEGZhnG5x7g/zh-cn_image_0000002738186512.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=91C1BD7F948BB2A729F3FB1B8C33B1044AB74EB0A72A8A2F35CFA33DC97770FC)
8. 应用下架申请提交成功后，应用状态更新为"下架处理中"，华为方会在提交审核后的1-2个工作日内处理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mMm7z4VNQEuxr5e7UYsr8A/zh-cn_image_0000002765309919.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9B1D4ED4489F0FCD9BECEED0313AD3DF7DFC7F8042401613586C788BE67645E "点击放大")

   审核通过后，应用状态将变为"被开发者下架"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/AXEAFbQZQ7WMxD5DpzbVig/zh-cn_image_0000002765469813.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE203E5A72F9CD0F50543D03A7879122410B872B163EF5E744F2809775A27A9A "点击放大")

在下架申请审核通过前，您还可以执行"催审"或"撤销下架申请"操作。

## 催审

1. 在版本信息页面，点击右上方的"催审"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/w1IAHL9pQL6zmXW0pxj2Sg/zh-cn_image_0000002735950368.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0E794016334A32D05BB06BEE2628020CB40EF32FFF4C8A56F6F1882D2C72208 "点击放大")


2. 在弹出对话框中，点击"确认"。

## 撤销下架申请

1. 在版本信息页面，点击右上方的"撤销下架申请"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/SeJu2MSFSWWTk06cg7rCeQ/zh-cn_image_0000002735790476.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C9E493D79506F018BACE5A32F45F4914AE38C5E4451757C42FB9750F918FBD "点击放大")

2. 在弹出对话框中，点击"确认"。

## 重新上架应用

若您想重新上架已下架的应用，您可以在填写应用信息和版本信息后，点击"提交审核"申请重新上架应用。待审核通过后，应用将重新上架。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/7fZcaLC0T3W_ooKct_r9zw/zh-cn_image_0000002765309923.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5DD38AFEBAC10870A6B10C2E0DA3AE08FC64EE49C2B9992580914501301D308 "点击放大")

## 撤销待上架应用

若您的应用已经通过审核，但未到指定上架时间，此时应用处于"待上架"状态。您不想再上架该应用，您可以点击"撤销上架"，撤销上架操作不需要人工审核。

1. 在版本信息页面，点击右上方的"撤销上架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/M2F-UsmZRB2e32b2hjwHBg/zh-cn_image_0000002765472271.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=47BFF5AEFB02C361CB35CBDA0465DD18F92A3BE553CB4E7C4F52FD3D556A2467 "点击放大")

2. 在弹出对话框中，点击"确认"。 说明
   >
   > 如果撤销上架的应用再次申请上架，需要重新提交审核，请确认后再进行撤销操作。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/eNXZGftSTPGwY3sOqYURsA/zh-cn_image_0000002719089154.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=65AA9AFC73F4A6FE7DA7CBA0D08592E19FBC0F3686F854159BBEE5AC80C144D8)

3. 撤销上架操作提交成功后，应用状态更新为"已撤销上架"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/Tv3-HqQOTA225Zob5qGupQ/zh-cn_image_0000002765473189.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3EDD436B5BCB7DB1AD2432246E95C5176A0DA68EA45C4C59AD2EEB8B291AEB "点击放大")

## 重新上架已撤销上架应用

应用撤销上架后，会进入"已撤销上架"状态。您可以直接在此应用版本基础上编辑、修改，然后点击"提交审核"申请重新上架应用。待审核通过后，应用将重新上架。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/pTPXwOL6SsCLdJx1Ch75dQ/zh-cn_image_0000002735953738.png?HW-CC-KV=V1&HW-CC-Date=20261127T094630Z&HW-CC-Expire=31536000000&HW-CC-Sign=04D40F6EA76954C813D7E78EE3647270523A456CBFD206191ADE8891871A91FF "点击放大")
