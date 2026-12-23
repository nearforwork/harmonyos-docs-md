# 管理标准版应用和定制版应用

标准版应用：标准版应用通过统一的应用架构实现标准化与灵活性的统一，在应用市场公开上架，面向公众用户分发。

定制版应用：在标准版基础上进行功能、界面或业务流程的定制开发，将定制内容独立打包，形成定制版应用单独上架。

标准版应用和定制版应用建立关联后，定制版应用可直接复用标准版应用已审核通过的ACL权限，无需重复提交权限申请。

本文档介绍如何在HarmonyOS 开发者中心申请成为标准版应用和关联标准版应用，标准版应用如何管理定制版应用。

如果您的应用为非标准版应用，要将当前应用申请成为标准版应用，请参见[申请成为标准版应用](#section10603165515915)。

如果您的应用为非标准版应用且未关联标准版应用，要将当前应用关联标准版应用成为定制版应用，请参见[申请关联标准版应用](#section1060495517917)。

标准版应用若要管理定制版应用，请参见[标准版应用管理定制版应用](#section960415518915)。 注意
>
> * 标准版应用和定制版应用仅支持企业开发者申请和使用。
> * 仅支持已上架的HarmonyOS应用申请成为标准版应用。
> * 标准版应用下架后，定制版已继承的标准版ACL权限，将无法使用。

## 申请成为标准版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要申请的HarmonyOS应用名称进入"应用详情"页。 说明
   >
   > 将应用申请为标准版应用后，该应用可被定制版应用关联，同时不能再作为定制版与其他应用建立关联。
4. 点击"标准版应用"右侧的"申请"，即可进入互动中心申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/jWJj-iJiTo24YyR7ns4fOg/zh-cn_image_0000002789636900.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=56892FF6CABDA8649B6EAACD1D0EDA57DE634B1244DB86FB38CDCD5130F40E01)

5. 在"新建业务申请-申请成为标准版应用"页面，填写完成所需信息后点击"提交"。
   * 申请原因：必填，不超过512个字符。部分权限的申请原因需按模板填写或有特定要求，请严格按界面提示填写。
   * 上传附件：选填，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/W88E7Tl9S-qYlgCnj9ITRQ/zh-cn_image_0000002789796832.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7258E2BBFD637175FEE59655160E199EB1F540557B4A5D686936EBBCCBAE334)

6. 在互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/bwZ4qpAXQ8eysIgVloxdtQ/zh-cn_image_0000002789636904.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=610D21D750D4A5A9CCF4A267E2000358EBD5B8A8833E034A28E6600405407415 "单击放大")

7. 审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"标准版应用"一栏右侧的按钮选中为"是"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/rJZFZMrnSE2CRZw2CuinCQ/zh-cn_image_0000002818836297.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB4A09B83A030DA2C467556096F859837336F01C69E0D65959EF7BADACB96060)

## 申请关联标准版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要申请的HarmonyOS应用名称进入"应用详情"页。 说明
   > * 一个定制版应用只能申请关联一个标准版应用，关联成功后，您可以在"ACL权限申请"页面，看到已继承的ACL权限状态为已通过。
   > * 标准版应用ACL权限更新后，定制版应用迭代将自动继承最新的ACL权限。
4. 点击"关联标准版应用"右侧的"申请"，即可进入互动中心的申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/tv6TdDNMQcGLfHfyuPD-XA/zh-cn_image_0000002789636898.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=A24B6D84829F460FE9C85C86B944166B2E3933AC896FB7F2F586BA463583FE9F)

5. 在"新建业务申请-申请关联标准版应用"页面，填写相关信息，标准版APP ID、申请原因为必填项，可选择上传1个附件，再点击"提交"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/LwceYeoJTzaRxmRL_l6hoA/zh-cn_image_0000002789796828.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A080E98F5AD9C6F689DE577819DDD7CA9629CD5E451546E4778F15EEB555318 "单击放大")

6. 在互动中心页面，可看到申请已提交的消息。
   * 若您与要关联的标准版应用的开发者在同一个团队下，会收到如下消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/tbhUBwHKS46bXAvOeHkxNg/zh-cn_image_0000002811474494.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBF14B5480289C3197FE4CF96E863BF0157716F0C2F3402289425B90207AFC6C "单击放大")

   * 若您与要关联的标准版应用的开发者不在同一个团队下，会收到如下消息，您需等待标准版开发者审批同意后，才能继续关联。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/iAe3preWREO3ydUm0RwhQg/zh-cn_image_0000002840860147.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=847B33DF11BE7D0AD6B2CFDDCF887F51A609A2B43BFA2281ED4E7B5A22D2B332)

     标准版开发者审批同意后，您会收到如下消息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/xJwp7N0STVCdxpU84l5z4A/zh-cn_image_0000002811477822.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=17244922C5C3B3208886BACB7B1B2E0365994979A75D821892C9C4988429226A)
7. 系统审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"关联标准版应用"右侧会显示关联的标准版应用的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/e2XSD0d9Tt6kXhVUuXVQsw/zh-cn_image_0000002789796836.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A98D2A772243970361A250FA6DB77FF581BC63AAAF72A84685C3E97238D88D)

## 标准版应用管理定制版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要处理的HarmonyOS应用名称进入"应用详情"页。 注意
   >
   > 标准版应用解除与定制版之间的关联后，定制版已继承的标准版ACL权限，将无法使用。
4. 点击"标准版应用"右侧的"管理"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/eNSK5BcpQ8Sr98ES33zOzw/zh-cn_image_0000002818956207.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=19C58A4BF4EE7B308932CB11255619767800EB9299111B38D9A865F284D09055)

   1. 在弹出的"管理定制版应用"弹窗中，可查看定制版应用信息，包含应用ID，应用名称、开发者ID、开发者名称、关联时间等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/14wTIN2fSOG_a77LP4weiQ/zh-cn_image_0000002818836285.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AA7C5B3D5495FF182FE7B0D636EAD175A5394AC9DEA91084E3D6719ABE5DB5A "单击放大")

   2. 点击"解除"按钮，填写解除原因，即可解除标准版应用和定制版应用之间的关联。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/RRL1FesiQ_6X6Mp5JQUY1Q/zh-cn_image_0000002818956219.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CAC0A84525E1D6CEE5BA88C3BB6013673AE6B4A111331437EACB98133A2E54C "单击放大")

