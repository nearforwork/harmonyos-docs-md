# 外设驱动访问权限

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请"外设驱动访问权限"的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择"开发与服务"。

* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击"外设驱动访问权限"对应的"申请"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/8Wz9D_ZjTqS0NR80YjR7OQ/zh-cn_image_0000002840625357.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4F07AEA42C52CA8FDBC415AE8CB2DEE7C6FE30B4470A96A5933A5AB2706094D)
* 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Np0p5BE9Q3KaX9VB7Yi0Dg/zh-cn_image_0000002812585500.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D91978BD3DA030F9CCCA92F9F23E97D1D65BE334AD34148B8A2CBF54D95EE9)
* 返回"开放能力管理"页面，申请状态变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/-szMPtgMRk6uOsR6pnIu2w/zh-cn_image_0000002812745504.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=406EFA729F23944F6246E88A7557610F6252D714ACC79262977544B54545C30C)
* 申请通过后，申请状态从"申请中"会变为"已通过"，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/0P8-pg-xQ8iE5E1Rrg6dVw/zh-cn_image_0000002840745347.png?HW-CC-KV=V1&HW-CC-Date=20261221T083114Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFA6B849731E4A832D05E88CCB07F0AB4E78C058DB2902C92B4C7D85DFE2B0F)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。

* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。

