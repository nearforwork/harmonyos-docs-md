# 跳转配置

在自定义菜单、画廊模式主页背景图/商品图/Banner、服务Tab菜单、关联元服务列表、模板消息、文章内容、会话消息等位置都支持设置跳转目标。

## 跳转元服务

打开元服务时，目标元服务以独立的APP界面打开，用户可以手动切换到目标元服务，跟用户操作打开元服务体验一致。

在模板消息、欢迎消息、会话消息、文章等位置，支持在服务号内跳转打开元服务落地页。

步骤1：选择元服务，只有操作关联过的元服务才会出现在选择列表中，可以进入"[关联元服务](https://developer.huawei.com/consumer/cn/doc/service/association_service-0000002508947051)"栏目操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/1tKvVN-lSomj4i0HBVeHxg/zh-cn_image_0000002793364883.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=880885F4F8F66FEF3E35F83B7171E70B088B873AD8C6567BEC74D017587372BF "单击放大")

步骤2：设置自定义参数

参数可选，如不填参数默认跳转到元服务首页；如果已选元服务已实现打开目标页功能，请联系对应元服务开发负责人提供具体参数，样例：{"demo.result":1234 }。

## 跳转文章详情

在主页装修、自定义菜单、文章内等位置，跳转目标支持设置跳转文章详情。您可以根据条件搜索到文章素材，在列表中选中文章素材，只有正常审核通过的素材才会出现在列表中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/nXRSvVgLQgKrQEIiv8IzMw/zh-cn_image_0000002558680544.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E129B85B3EF5CEBCB09C1D9D426088174DA94A47DB12D0762DA64C09474148D "单击放大")

## 跳转H5网站

前提条件：服务号通过服务号认证后可开通跳转H5权限，没有权限时，不会出现配置H5类型的跳转入口。

在主页装修、自定义菜单、文章、模板消息等位置，支持配置跳转到开发者对应的网站。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/cnjFnv1ZRV-EwlbjqQ2yDw/zh-cn_image_0000002663307547.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C5359380DCEDFCCA9E2DE26E4B1200F90C5956AC356ACD4EC2967FCF6A6D2B3 "单击放大")

配置步骤：

1. 跳转类型选择打开H5

2. 确认链接的对应的域名是否已经录入配置和通过验证。如果没有配置过， 点击界面上的"配置域名"，弹出录入域名弹框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/vMTvLe9QQkyK08QJiJ6mpw/zh-cn_image_0000002663433273.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ACEBF9F744C8F2AC21C5BC26B656EBD9B4F6C8D3646D48C140166298AEAA93B "单击放大")

3. 配置域名前，需要联系您的开发或者运维人员，将所对应的服务器根目录下需要建一个服务号对应的验证文件。文件名需要跟您服务号界面上的文件名提示保持一致，否则无法正常配置保存域名。注意：验证文件内容不可为空，请填入服务号ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/5R8az5nRTmuPb2sZSY_YmA/zh-cn_image_0000002633116236.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=09B65B7A6D9B92C1BD38088F16508D37E4F7BE623A8039B1E1A833E4945D4998 "单击放大")

4. 在界面输入域名，需要带https://前缀。验证通过才能正常保存。

5. 保存成功后，需要到手机上检查一遍跳转是否正常。如果H5网站页面内又存在跳转到其他未验证过的域名，将影响用户正常访问。所以需要检查网站下会访问到的域名，所有域名都要配置。

## 跳转APP应用

前提条件：服务号通过服务号认证后可开通跳转APP应用权限，没有权限时，不会出现配置APP类型的跳转入口。

在主页装修、自定义菜单、文章、模板消息等位置，支持配置跳转到开发者对应的APP页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/6Q_0yZU9QFGFlgcxQ0C3ug/zh-cn_image_0000002792145187.png?HW-CC-KV=V1&HW-CC-Date=20261223T081500Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D39A331C4E9622B96B6B085DBF530C5B87E2BDC82520A11E64F8315B56E7DA4 "单击放大")

配置步骤：

1. 请通过邮件（联系邮箱：atomicservice@huawei.com）提供相关信息申请APP域名，由服务号平台运营人员进行处理和回复。

* **邮件申请模板**：

*邮件标题：【xxxx】服务号申请跳转APP应用域名*

*邮件内容*：

*服务号名称：xxxx*

*服务号id：xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx （在服务号管理台界面可查看）*

*跳转目标应用包名：xxxx.xxxxx.xxxxxxxx*

*跳转目标应用名称：[实际在华为应用市场上架的系统中文语言下的应用名称]*

*跳转目标应用链接前缀：*Scheme://<package>/[path]

*相关APP截图* *示意：[图片]*

2. 跳转类型选择打开APP，链接类型选择DeepLink或AppLink方式，在跳转链接字段中填写已邮件申请的"跳转目标应用链接"，确保链接前缀与申请一致，否则无法正常打开。

3. "APP未安装时打开"字段，是指如果用户设备上未安装此APP时的兜底跳转策略，建议选择"元服务"、"H5"或"文章详情"进行兜底跳转，H5配置请参考[跳转H5网站](#section1254155123910)章节 先进行H5域名的配置才能生效。如果没有以上兜底链接跳转，请选择"未安装提示弹窗"，则系统会默认提示"设备未安装xxx应用，请先前往应用市场下载"的弹窗。

