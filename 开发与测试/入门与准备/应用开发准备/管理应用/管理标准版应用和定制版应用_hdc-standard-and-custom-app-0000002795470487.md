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
4. 点击"标准版应用"右侧的"申请"，即可进入互动中心申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/jWJj-iJiTo24YyR7ns4fOg/zh-cn_image_0000002789636900.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E35E3358397FD119A6680FEBC88398C43133B0182A590990E6A4AE71479224F)

5. 在"新建业务申请-申请成为标准版应用"页面，填写完成所需信息后点击"提交"。
   * 申请原因：必填，不超过512个字符。部分权限的申请原因需按模板填写或有特定要求，请严格按界面提示填写。
   * 上传附件：选填，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/W88E7Tl9S-qYlgCnj9ITRQ/zh-cn_image_0000002789796832.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C585424A2E5BF6847A0CC6A75BBACF637A19A6351A52E714ACEE4A6B6F0FF8A)

6. 在互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/bwZ4qpAXQ8eysIgVloxdtQ/zh-cn_image_0000002789636904.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F3D15433C17113C3E57AAB8D2A8DFD77D39657531FC8104A414EB500C074F1D "单击放大")

7. 审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"标准版应用"一栏右侧的按钮选中为"是"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/rJZFZMrnSE2CRZw2CuinCQ/zh-cn_image_0000002818836297.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=46064D0FF4481F9BD4B013B0C196B4788722AE7945F5AB69CC8C14360F360F98)

## 申请关联标准版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要申请的HarmonyOS应用名称进入"应用详情"页。 说明
   > * 一个定制版应用只能申请关联一个标准版应用，关联成功后，您可以在"ACL权限申请"页面，看到已继承的ACL权限状态为已通过。
   > * 标准版应用ACL权限更新后，定制版应用迭代将自动继承最新的ACL权限。
4. 点击"关联标准版应用"右侧的"申请"，即可进入互动中心的申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/tv6TdDNMQcGLfHfyuPD-XA/zh-cn_image_0000002789636898.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=92684D26869B8878D68BFF26A218482ED4C3ABACC648880E1A0124A9785CF223)

5. 在"新建业务申请-申请关联标准版应用"页面，填写相关信息，标准版APP ID、申请原因为必填项，可选择上传1个附件，再点击"提交"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/LwceYeoJTzaRxmRL_l6hoA/zh-cn_image_0000002789796828.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7DA8C580A2B1D5AFA79EAA56DEFA670DF0BAB1F67E63232D5F7F664EDA015A8 "单击放大")

6. 在互动中心页面，可看到申请已提交的消息。
   * 若您与要关联的标准版应用的开发者在同一个团队下，会收到如下消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/tbhUBwHKS46bXAvOeHkxNg/zh-cn_image_0000002811474494.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D630485F4FD035E2EE2E7507FE7CBF65D157637C536861A6604A51CC18E275E "单击放大")

   * 若您与要关联的标准版应用的开发者不在同一个团队下，会收到如下消息，您需等待标准版开发者审批同意后，才能继续关联。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/iAe3preWREO3ydUm0RwhQg/zh-cn_image_0000002840860147.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6C8DF20819DB1E4683A7CFFB50779C2B73EE27579BF943582BFB7C30C4B600)

     标准版开发者审批同意后，您会收到如下消息。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/xJwp7N0STVCdxpU84l5z4A/zh-cn_image_0000002811477822.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=427535CB2979C70138870443157B97D9625234B7D94656643F0B96078D59B797)
7. 系统审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"关联标准版应用"右侧会显示关联的标准版应用的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/e2XSD0d9Tt6kXhVUuXVQsw/zh-cn_image_0000002789796836.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C263D29125C232E56360006FDE9020AF63A222C21C8FED0A333D3C2D708A85CA)

## 标准版应用管理定制版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要处理的HarmonyOS应用名称进入"应用详情"页。 注意
   >
   > 标准版应用解除与定制版之间的关联后，定制版已继承的标准版ACL权限，将无法使用。
4. 点击"标准版应用"右侧的"管理"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/eNSK5BcpQ8Sr98ES33zOzw/zh-cn_image_0000002818956207.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7169FC21CA600814477A8CCD8D04128A6CD94729072A0BE76E7E3C09DFA18182)

   1. 在弹出的"管理定制版应用"弹窗中，可查看定制版应用信息，包含应用ID，应用名称、开发者ID、开发者名称、关联时间等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/14wTIN2fSOG_a77LP4weiQ/zh-cn_image_0000002818836285.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=1470183E84EF8DC810ACAF84BE4BB94E5C7C93F2558225BB328FDF458232408B "单击放大")

   2. 点击"解除"按钮，填写解除原因，即可解除标准版应用和定制版应用之间的关联。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/RRL1FesiQ_6X6Mp5JQUY1Q/zh-cn_image_0000002818956219.png?HW-CC-KV=V1&HW-CC-Date=20261229T023630Z&HW-CC-Expire=31536000000&HW-CC-Sign=85307DED5DFE87A60A3F3194F858D73D3F9A3E56A535B00D4CFDE4E75442378A "单击放大")

