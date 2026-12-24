# 自定义转化事件

**开发者角色的合作伙伴在转化事件管理页面可以做如下操作**：

新增、修改、删除、查看自定义转化事件。

新增、修改、删除自定义转化事件时，相应的操作会被运营人员在后台审核通过或驳回，仅被审核通过的自定义转化事件才能生效。

## 新增

1. 在左侧点击转化事件管理菜单栏，进入自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/WD6OOYGoRSu7ih0Qx_Xajg/zh-cn_image_0000002812745904.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ABC43E790F9134BA25D3E7C26055E344E03FEEF506B2E027C6A8CC54B38FB5C)
2. 点击右上角"新增"按钮，进入新增自定义转化事件页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/3U4iEhtDQC2KPgxVtlnCLw/zh-cn_image_0000002840745749.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE7D4B4A0F8743C1299B6175E26F245CA55F41924311D80AFD314CB98E4E6D2B)
3. 填写"转化事件名称"、"转化事件编码"、"含义说明"信息，点击"确认"按钮后会生成一条状态是"新建待审核"的自定义转化事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/xX8YDcvDQ2S_zh2scEUnNg/zh-cn_image_0000002840625759.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=E31E4EB0F285EE1ECC88B7ACE2B613001C8D4FFCA30328F996A95BDC142E6F44)

> 说明
>
> * 转化事件编码范围只能为[501, 600]。
>
> * 转化事件名称或转化事件编码不能重复。

## 修改

1. 点击处于已生效或者驳回状态的自定义转化事件列表右侧"编辑"按钮：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/9TX4WaOHRKGlN1QXM0VkfA/zh-cn_image_0000002812585902.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=331D152C04BCA3E62A4B7ED3D4B8299FC38A7FCCF7270659FD7E7B14C48B7C89)
2. 进入编辑页面，修改"转化事件名称"、"转化事件编码"、"含义说明"信息后点击"确认"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/xRAPvND8TQ6tK-FV3lxgJQ/zh-cn_image_0000002812745906.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=97379A9B78301B2504A44EB1956AE2E47ADED919910AF5FD55830EE157FAB8ED)
3. 修改后的数据状态为"修改待审核"或者"新建待审核"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/K__XzhnUQuaN7N6237mk0w/zh-cn_image_0000002840745751.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD1935F23ED33B593E8119C3AAB1315981955D06FB2F249BD40C9F0B6E3D1763)

"修改待审核"状态的自定义转化事件被审核通过后才能生效，如果被驳回，则维持修改之前的转化事件名称和转化事件编码值。
> 说明
>
> * 修改后的转化事件名称或转化事件编码不能与已生效或者审核中的转化事件名称或转化事件编码重复。
>
> * 对驳回状态的自定义转化事件进行编辑修改，修改后的状态为"新建待审核"。

## 删除

点击列表右侧的"删除"按钮，并在弹出框中点击"确认"。

状态为"已驳回"的自定义转化事件可以直接删除。

状态为"生效"的自定义转化事件，点击"确认"后该条自定义转化事件的状态由"生效"变为"删除待审核"。

删除待审核的自定义转化事件需要审核人员审核通过后，才会被删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/IuXgruiDQPq3qmKZ_qHNAA/zh-cn_image_0000002840625761.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=C62C03FB92D7746A24B4CD4E3EA20AC01128588FA95172FE06ED93ADCBC46780)

## 查看

点击左侧转化事件管理菜单栏，进入自定义转化事件页面查看自定义转化事件信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/IxNDeluaRi2K57sE0XrIfg/zh-cn_image_0000002812585904.png?HW-CC-KV=V1&HW-CC-Date=20261221T083059Z&HW-CC-Expire=31536000000&HW-CC-Sign=A762408D4574C18BD028BC8025367A69CC1AAA5B9A99DAD48426B83A3E750960)

