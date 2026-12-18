# 外设驱动访问权限

扩展外设模块可通过绑定设备和驱动实现交互能力。出于安全管控要求，系统设备绑定驱动程序已实施权限保护机制。开发者在调用相关接口前，需提前申请"外设驱动访问权限"的能力开关。申请通过后，才能使用该能力。

## 配置流程

* 登录[HarmonyOs开发者中心](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，选择"开发与服务"。

* 选择开发者管理ID、证书和Profile->APP ID->开放能力管理，点击选择应用下拉框，配置对应的应用，在下方搜索栏搜索输入外设驱动访问权限，最后点击"外设驱动访问权限"对应的"申请"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/8yZAqnksQZ6sxNeYOq0PyA/zh-cn_image_0000002810364356.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9AF08444C4C09566CEB024BFBAFF8245892427F985292F70BC6DAA0762D5ECA)
* 参考"申请原因"中的模板，提供申请必需的相关信息，包括应用介绍、使用场景、申请用途，然后点击"提交"按钮。（ 注：若当前应用申请驱动权限，无需填写AppId。）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OlRmFJE6SWeBtVALPEMoBg/zh-cn_image_0000002838524253.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5A7616C2BD9A949B0B4C4CF4ADE1F2913D648A90E2833B96FDBE2C60D189A71)
* 返回"开放能力管理"页面，申请状态变为"申请中"，1~3个工作日内反馈申请结果，请留意互动中心的"服务开通申请"信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/gPa1A2lWQ9uB4LAeOa2bVg/zh-cn_image_0000002810524352.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=79A697090C241D2950B2AEC997787E1EB6F19924136DC30736247FD1EABECF7C)
* 申请通过后，申请状态从"申请中"会变为"已通过"，至此，应用已成功获取外设驱动访问权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/kQJ8eSZhTau9x4PYVGiDNA/zh-cn_image_0000002838484285.png?HW-CC-KV=V1&HW-CC-Date=20261217T121147Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC3DF3928E9BB4C0C0776CFC66A968EC48C62BE9EDD65CF9B6789F01A8DB947)

## 权限申请限制

* 仅支持企业开发者申请，仅支持应用使用，不支持元服务。

* 绑定同AppId的驱动应用时无需填写AppId，绑定非自身驱动应用需填写AppId。

