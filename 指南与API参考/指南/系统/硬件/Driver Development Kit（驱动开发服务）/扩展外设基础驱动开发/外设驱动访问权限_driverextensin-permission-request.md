# 外设驱动访问权限

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请"外设驱动访问权限"的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择"开发与服务"。

* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击"外设驱动访问权限"对应的"申请"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/w9E4Ta27SviKdWBLBbxXAg/zh-cn_image_0000002829707459.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=B86BA59EB425DE59D92DD3F2F8315240E7A3F133AF6D681C0004FA1E0CD811BE)
* 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/D9wUAYZkQmm7HCoeakGd8A/zh-cn_image_0000002829747401.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=52E032A3E706A399E26D93EC40CC8B936E6F8A183B8F4F6C68A258B66C1EAEC6)
* 返回"开放能力管理"页面，申请状态变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Yl5wco3aSN2c_11rbttzFQ/zh-cn_image_0000002801307550.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=359C9E203474D2939238D5CD0C66A59DE733B72FB47B81C40A99F3573C4E0C65)
* 申请通过后，申请状态从"申请中"会变为"已通过"，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/z6-y9dcVQaqqpKxcpfPQ-Q/zh-cn_image_0000002801147602.png?HW-CC-KV=V1&HW-CC-Date=20261208T060806Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB8000EE31442FFB9216E1C715836B8B18E9B80B2441BEF04DB229CBC39B447C)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。

* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。

