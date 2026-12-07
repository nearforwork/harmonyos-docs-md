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
4. 点击"标准版应用"右侧的"申请"，即可进入互动中心申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/kGV32ixySSaI76gO_y4ouQ/zh-cn_image_0000002789636900.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC07130A799E9CD235502818137BA678158DDB88E63FAA672A046FD509B3F073)

5. 在"新建业务申请-申请成为标准版应用"页面，填写完成所需信息后点击"提交"。
   * 申请原因：必填，不超过512个字符。部分权限的申请原因需按模板填写或有特定要求，请严格按界面提示填写。
   * 上传附件：选填，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/FbouecEySnmRsjJmGTatIQ/zh-cn_image_0000002789796832.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=B88DE7585AD79F761BFC2BDD7F17E41259E71C557AF40448657419C6FF547A3E)

6. 在互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/UmeKPbb8R_Ku_Noy-3Uj5w/zh-cn_image_0000002789636904.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=968499737A45605795CD7F06F4EA34FB494DA63C1CFE915087C3B83D39DBA278 "点击放大")

7. 审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"标准版应用"一栏右侧的按钮选中为"是"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/eSUMyupNTBWsCVD1r0IGhQ/zh-cn_image_0000002818836297.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=37A7DB26B813CB744B309AA416B863482B92C093F7AD770A3611AAF438623278)

## 申请关联标准版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要申请的HarmonyOS应用名称进入"应用详情"页。 说明
   > * 一个定制版应用只能申请关联一个标准版应用，关联成功后，您可以在"ACL权限申请"页面，看到已继承的ACL权限状态为已通过。
   > * 标准版应用ACL权限更新后，定制版应用迭代将自动继承最新的ACL权限。
4. 点击"关联标准版应用"右侧的"申请"，即可进入互动中心的申请页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/LEZ5XWjdS9aMt8mSNGZoDg/zh-cn_image_0000002789636898.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C997EBF6393B2572E714E088E35A005340E3B91EA2B3AB439CD3DAE5C2585055)

5. 在"新建业务申请-申请关联标准版应用"页面，填写相关信息，标准版APP ID、申请原因为必填项，可选择上传1个附件，再点击"提交"按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/W4nKk-p8Q3CXyDKcg-Y-GA/zh-cn_image_0000002789796828.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=96636CFC5B103B35CBAE88DFBA937C8BF5052C8EAC2F8C9C11C404AF6F983F01 "点击放大")

6. 在互动中心页面，可看到申请已提交的消息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/d3YofOXkTAuPVUzg3sVOuA/zh-cn_image_0000002818956215.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=386C76848600C5C89E252C599051022AC99274E3762E46A7FF2299DADAE3BA12 "点击放大")

7. 审核通过后，互动中心会发送通知消息给您，同时您也会收到邮件通知。在应用详情页，"关联标准版应用"右侧会显示关联的标准版应用的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/VsjteGDzTW-vCyVd4N3W6A/zh-cn_image_0000002789796836.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D0B4EE88610D73C07DE07A3A940F4E7DDD198B71DD0AC28048B34F6B8FF07F)

## 标准版应用管理定制版应用

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID列表"页。
3. 点击要处理的HarmonyOS应用名称进入"应用详情"页。 注意
   >
   > 标准版应用解除与定制版之间的关联后，定制版已继承的标准版ACL权限，将无法使用。
4. 点击"标准版应用"右侧的"管理"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/nreZsAUOQpuOGY-EPos2Kg/zh-cn_image_0000002818956207.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C39A42337D15BC37C8E3D5E5D1188AC6CFD1789D74C6CF55982BAD207D9FB9D)

   1. 在弹出的"管理定制版应用"弹窗中，可查看定制版应用信息，包含应用ID，应用名称、开发者ID、开发者名称、关联时间等信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/0A_CnpUURH-TKnG62Bk1Qg/zh-cn_image_0000002818836285.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1E06A0098A28C447A1B6DD3D69B48B533284AA2AC17B8F7A458E852A1E508A "点击放大")

   2. 点击"解除"按钮，填写解除原因，即可解除标准版应用和定制版应用之间的关联。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/V38iQpD5TtiuYrqs4wra9w/zh-cn_image_0000002818956219.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=020692C007BE0BBFC03AFD469546179FDE2E5E53BCA8CEC4B73EAD689BAAAC87 "点击放大")

