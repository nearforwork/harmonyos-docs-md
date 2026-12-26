# 外设驱动访问权限

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请"外设驱动访问权限"的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择"开发与服务"。

* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击"外设驱动访问权限"对应的"申请"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/XMX4RpCJS6O1hG1E_3jcfQ/zh-cn_image_0000002843858225.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D029530CFEF993EDEE07D0C8D4815445BDFEEDC2D0D9C4D821245AABDCC861)
* 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/KO6wamgiRd67DZJKz1og5Q/zh-cn_image_0000002843778245.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=66EC0E4695E0CEFADA4946A1FD6DC62F59EE8B96284A87AA6E8AE5FFF0562BE8)
* 返回"开放能力管理"页面，申请状态变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/b_WZYqNKRc6iWaty-93ClQ/zh-cn_image_0000002815738454.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=1960856897102BAB294FB31A3CBFE0578DD3BF622355D2581217403CC3F4D45D)
* 申请通过后，申请状态从"申请中"会变为"已通过"，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/Sqe2dDX1R4CrFVrvh3K0uA/zh-cn_image_0000002815578484.png?HW-CC-KV=V1&HW-CC-Date=20261225T101719Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB0B25B027ADFF085CCED809CC0FE5AA33ABDA32A021015D07588877D55B87AF)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。

* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。

