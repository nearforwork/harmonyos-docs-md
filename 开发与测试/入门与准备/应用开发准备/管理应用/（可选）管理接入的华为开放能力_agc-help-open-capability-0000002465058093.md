# （可选）管理接入的华为开放能力

华为为HarmonyOS应用/元服务提供了众多开放能力，您可以选择接入，从而增加应用/元服务的能力。

在使用这些开放能力前，您需要开启相关能力。当前有两种方式：

* [直接开启](#section44791114105612)：若开放能力支持勾选，表示该能力可直接开启，无需申请。
* [申请开启](#section208821122172717)：若开放能力不可勾选，表示该能力暂未完全开放，需要申请通过才可开启。

> 说明
>
> * 配置的开放能力信息会写入Profile，建议您在申请Profile前完成所需开放能力的配置。如果您在申请Profile后修改了开放能力配置，原有Profile将失效，并且不可用于上架，请重新下载Profile。
> * 当前"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"页与"应用管理 > 基础信息 > 开放能力管理"页均支持开启开放能力，本文仅以在"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"页操作为例。

## 直接开启

若开放能力支持勾选，表示该能力可直接开启，无需申请。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，点击"开放能力管理"页签。
3. 在"选择应用"下拉框选择需开启开放能力的应用/元服务，首先进入"我的申请"页面，若有申请过的开放能力，在此展示最后一次申请记录/草稿。
4. 点击"开放能力申请"，进入"开放能力申请"页面，在"能力开关"栏勾选需要开启的开放能力开关（以AI问答联网增强服务为例），点击右上角"保存"即可。 支持多选，一次操作（勾选或者取消勾选）的能力开关不得超过10个。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Mu7I23zgTp-6IyfbADtgcQ/zh-cn_image_0000002812742725.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7723C7F443805014FA2C2E709F465F8881E7CB143EDF47A117A2078691856985 "点击放大")

## 申请开启

若开放能力不可勾选，表示该能力暂未完全开放，需要申请通过才可开启。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，点击"开放能力管理"页签。
3. 在"选择应用"下拉框选择需开启开放能力的应用/元服务，首先进入"我的申请"页面，若有申请过的开放能力，在此展示最后一次申请记录/草稿。 说明
   > * 支持对申请过的开放能力按状态筛选。
   > * 在草稿态，您可以编辑或删除草稿。在审核驳回状态，您可以查看驳回原因或重新申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/PX-iFPDZSEmA4sajqqCJrg/zh-cn_image_0000002783623096.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5D07BD76FB36212919760BE22046C4D6CFDD2AFE0F21C0C6FEA2B0A99EC8B2C)
4. 点击"开放能力申请"，进入"开放能力申请"页面，开启所需的开放能力。**以下仅举例描述大体配置过程，详细能力的配置请参考对应开放能力的开发指导。** 说明
   >
   > 申请界面和使用场景因开放能力的不同而存在差异，请以实际展示为准。
   1. 以数字盾服务为例，点击对应能力的"申请"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/9UpCNWcQQiqc0kxKXuWb1g/zh-cn_image_0000002812862613.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ABF20E6937DFF3D1038E7C5A484AF04BE84E0180BD43DDE416AE4BEB6976638 "点击放大")

   2. 如弹出"申请规则"提示框，表示当前开放能力存在一定约束限制条件。若确认已满足所有条件，点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/71LfoPEFQbmqx-lil6zS-w/zh-cn_image_0000002783463166.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=4992796B3BE8FC33481F523E92C44976E8BEBFA6358FE0CF3AC4BD9623F77407)

   3. 在"新建业务申请"窗口填写申请原因，必要时可上传附件，然后点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/0BL8F3VQS1CIVoz5FgzIbw/zh-cn_image_0000002812742727.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C087AE7930D2CB0068C95A1DB95B554728A7710F4F800C2F4387A994670DFCC "点击放大")

      若申请信息未填写完成，可点击"保存草稿"，提示您"草稿保存成功"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/JJGL4VwxQHSefubK2CiBSA/zh-cn_image_0000002783623098.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=228263C60780DB7E8841662D163E7D3B111CEC94A96E5FF749E4CC52AB1A352B "点击放大")

      在"我的申请"界面，您可以编辑或删除草稿。点击"编辑"进入上次未填写完成的申请界面，在此页面您可以继续保存草稿或提交申请。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/Xz5loCiJTR-5-D8rRa4mDQ/zh-cn_image_0000002812862615.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=23B3DAC5D738B4D195698A9F5FECEC673FFB6EB6872CBFB4B14E99C24996CB20)
   4. 进入互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/WQ2hlGDvTDKcklQfuEw4lA/zh-cn_image_0000002783463170.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=21774D9073134CAD3F250B924D9329EA522731BB5DBA5E41C14DD4B90C8801BD)

      返回"我的申请"页面，申请状态变为"审核中"。各能力的审批时长已展示在申请页面，请您耐心等待。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/TSietw6UQjGb2MKxnuEclg/zh-cn_image_0000002812742729.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAB134147BCBA5BC91A3C40FBC03BA0481BD145007EFB10186655AD8890F2616 "点击放大")

      申请审批通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。
      * 申请状态变为"已通过"，同时对应的能力开关会为您自动开启。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/sc4FIZAzSZ-iaJWvzG4dKw/zh-cn_image_0000002783623100.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D27ACC2539FE01F1B46B6B9543859B4D1B66A61AE343E6DE13626EC9BA091F "点击放大")
      * 在"我的申请"页面，也可看到状态列变为"审核通过"。代表您已开启对应的能力。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/aMcPcYwtS92Ve4iklejEQw/zh-cn_image_0000002812862617.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B7837F33C4765ABC887B9B2BFA03DAF9EAF4F5C43842F802BF56AEA977B71F9 "点击放大")

      > 说明
      > * 后续如需关闭开放能力，可取消勾选对应的能力开关，点击"保存"。一次操作的能力开关不得超过10个。修改能力开关状态后，请务必重新下载Profile。
      > * 若开放能力包含主能力和子能力，需参考以上步骤分别申请主能力和子能力。以华为账号服务为例，"华为账号"为主能力，其下包含"获取收货地址"等多个子能力。当前HarmonyOS 开发者中心已默认为应用/元服务开启"华为账号"主能力，子能力则需分别自行申请开启。

