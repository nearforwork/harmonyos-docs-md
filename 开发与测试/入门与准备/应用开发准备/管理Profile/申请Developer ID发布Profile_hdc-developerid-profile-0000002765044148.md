# 申请Developer ID发布Profile

在发布本地安装应用时，您需要使用Developer ID发布证书和Developer ID发布Profile手动签名后，才能编译构建正式发布包。请参考本文档申请并下载Developer ID发布Profile。
> 说明
>
> * 一个应用最多可申请100个Profile文件。
>
>
> * 使用Developer ID Profile的软件包不允许提交上架华为应用市场。

## 前提条件

* 已[申请Developer ID证书](https://developer.huawei.com/consumer/cn/doc/app/hdc-developerid-cert-0000002794640291)。
* 已[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)
* （如需使用ACL权限）已[申请并获取ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。
* 当前账号角色已[获取"访问发布类Profile"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/d9JWW8ImRKG6PqAB9PzI1A/zh-cn_image_0000002789796090.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D551D74BD5B82D0C7BB3EEE205918A143336803C1600D65968F678A511FCAC7)
3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/rOZ3SuUCRd6MHjopk2U5gg/zh-cn_image_0000002789635612.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7C6AE668C300B4574A6ED129EFB5B9C28F1263565F7C3ACC6FF8CE727C208B1)

   |参数|说明|
   |:--------|:----------------------------------------------------------|
   |应用名称|选择需要申请Profile的应用名称，需选择已开通DeveloperID证书权限的应用才可创建相关类型Profile。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"Developer ID"。|
   |选择证书|点击"选择"，选择Developer ID发布证书。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏，选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/MiJXq61YSYm7pbh0L0aKWg/zh-cn_image_0000002789635604.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D99B8CC844D85F3DE367AB6D724F22795D10C9561A3412F29DE7B014939B5B5)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/OzadIh9-RteClH5fecPS8w/zh-cn_image_0000002789795538.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=50E80DC772E82FA38A9A0A1733E642CDA50C74A7C32A05E38603D9D8A864BC36 "单击放大")
5. 点击右上角"添加"。 说明
   > * Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。
   * 如果该应用的支持设备里包含PC，则Developer ID发布Profile成功。"Profile"页面展示Profile名称、状态、类型等信息。点击"下载"，将生成的Profile保存至本地，供后续发布签名使用。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/02XXR9khQ8SXFbyRPIZ-rA/zh-cn_image_0000002792744344.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=165CA332BFB5D53B5BD9926A429A989A6285F82EB1820E92CB4775E73DFA5B15)
   * 如果该应用的支持设备里不包含PC，会弹出下图中提示框。点击"确认"后，Developer ID发布Profile可以申请成功，但无法使用，建议您选择包含PC设备的应用申请Profile。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/AS-InWeWRpuIxOWc2jlNWw/zh-cn_image_0000002789795532.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=00DAFB0A300A324F6637261693F617527879BBFC6D5A7455E2095358C033853E "单击放大")

