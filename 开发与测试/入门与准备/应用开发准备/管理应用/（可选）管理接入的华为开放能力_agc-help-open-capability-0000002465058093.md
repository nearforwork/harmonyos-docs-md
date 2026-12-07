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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Mu7I23zgTp-6IyfbADtgcQ/zh-cn_image_0000002812742725.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=21A451AF52E137C008AD562DB111C12C01AD680DDA15958AB431B735B372B4BC "点击放大")

## 申请开启

若开放能力不可勾选，表示该能力暂未完全开放，需要申请通过才可开启。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，点击"开放能力管理"页签。
3. 在"选择应用"下拉框选择需开启开放能力的应用/元服务，首先进入"我的申请"页面，若有申请过的开放能力，在此展示最后一次申请记录/草稿。 说明
   > * 支持对申请过的开放能力按状态筛选。
   > * 在草稿态，您可以编辑或删除草稿。在审核驳回状态，您可以查看驳回原因或重新申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/PX-iFPDZSEmA4sajqqCJrg/zh-cn_image_0000002783623096.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B02935DAD5CA991516AAFD4D8F11AD05B2A5C9FC57A67C6E23B616F89458979)
4. 点击"开放能力申请"，进入"开放能力申请"页面，开启所需的开放能力。**以下仅举例描述大体配置过程，详细能力的配置请参考对应开放能力的开发指导。** 说明
   >
   > 申请界面和使用场景因开放能力的不同而存在差异，请以实际展示为准。
   1. 以数字盾服务为例，点击对应能力的"申请"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/9UpCNWcQQiqc0kxKXuWb1g/zh-cn_image_0000002812862613.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B3CEC521DFAE2B455439EA87439999D27922CDB0B1A8533DFD14FB6BFF4BB17 "点击放大")

   2. 如弹出"申请规则"提示框，表示当前开放能力存在一定约束限制条件。若确认已满足所有条件，点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/71LfoPEFQbmqx-lil6zS-w/zh-cn_image_0000002783463166.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=346897CF9CB0043DBE2B29434F43AB33DF56DBBF51D775EC8A7823F0437BC553)

   3. 在"新建业务申请"窗口填写申请原因，必要时可上传附件，然后点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/0BL8F3VQS1CIVoz5FgzIbw/zh-cn_image_0000002812742727.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5613E0FEF40275D5066F9EF123873149F76A79C8731B74A7670C1598AFD0526 "点击放大")

      若申请信息未填写完成，可点击"保存草稿"，提示您"草稿保存成功"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/JJGL4VwxQHSefubK2CiBSA/zh-cn_image_0000002783623098.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1697150CAB08DED0718C6A83757702397433D10D17696A20B1B0525C4801A46F "点击放大")

      在"我的申请"界面，您可以编辑或删除草稿。点击"编辑"进入上次未填写完成的申请界面，在此页面您可以继续保存草稿或提交申请。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/Xz5loCiJTR-5-D8rRa4mDQ/zh-cn_image_0000002812862615.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=83CC15E413EDDAC2EA2F015B5811526784A079FBA8BDB24F209B34EAA85449BD)
   4. 进入互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/WQ2hlGDvTDKcklQfuEw4lA/zh-cn_image_0000002783463170.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D217164A220B1872C106330FB8918C4C5E9C8AC1AF729802086687DE463F2F5)

      返回"我的申请"页面，申请状态变为"审核中"。各能力的审批时长已展示在申请页面，请您耐心等待。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/TSietw6UQjGb2MKxnuEclg/zh-cn_image_0000002812742729.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FF4F3987763CEDC81C614684C6A9D21A9FB9068D47A0342CEB87FA5DFDB6DB5 "点击放大")

      申请审批通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。
      * 申请状态变为"已通过"，同时对应的能力开关会为您自动开启。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/sc4FIZAzSZ-iaJWvzG4dKw/zh-cn_image_0000002783623100.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C378EC3A4D7CF62DB05334D8909BD18B7409AE4D44414EF32A3279A44535ABA "点击放大")
      * 在"我的申请"页面，也可看到状态列变为"审核通过"。代表您已开启对应的能力。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/aMcPcYwtS92Ve4iklejEQw/zh-cn_image_0000002812862617.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB2CE9F8BD1320719CF86E9A9E02D1A7D2E57441C2666127191DEEE999C3C13 "点击放大")

      > 说明
      > * 后续如需关闭开放能力，可取消勾选对应的能力开关，点击"保存"。一次操作的能力开关不得超过10个。修改能力开关状态后，请务必重新下载Profile。
      > * 若开放能力包含主能力和子能力，需参考以上步骤分别申请主能力和子能力。以华为账号服务为例，"华为账号"为主能力，其下包含"获取收货地址"等多个子能力。当前HarmonyOS 开发者中心已默认为应用/元服务开启"华为账号"主能力，子能力则需分别自行申请开启。

