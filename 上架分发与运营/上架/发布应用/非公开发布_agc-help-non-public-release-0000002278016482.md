# 非公开发布

## 简介

对于不适合面向所有用户公开分发的应用，您可以通过非公开发布的方式在华为应用市场上发布。非公开发布的应用不会出现在华为应用市场的任何类别、推荐、排行榜、搜索结果或其他列表中，仅通过分发链接被用户发现、下载和更新，且任何获取到分发链接的用户均可以下载应用。

## 使用条件

**使用非公开发布功能必须满足以下条件**：

|条件类型|要求说明|
|:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|适用场景|您的应用必须面向限定范围内的用户分发，包括但不限于企业内部使用及合作伙伴工具等场景。非公开发布具有不可逆性，一旦以非公开发布方式上架，系统不再支持将其转换为公开发布方式。请在提交前充分评估并谨慎确认。|
|账号类型|您的账号必须为企业开发者账号，暂不支持个人开发者提交非公开发布。 查看[个人开发者与企业开发者的区别](https://developer.huawei.com/consumer/cn/doc/start/dbiae-0000001336403980)|
|账号权限|您的操作账号必须是对应用拥有"提交版本"权限的账号持有者、管理员、APP管理员角色。 关于账号角色与权限的详细信息，可参考[角色与权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-rolepermission-0000002271930352)。|
|应用类型|API Level ≥ 10的HarmonyOS应用|
|版本限制|应用不存在分阶段发布和公开测试版本。|
|资格申请|您需要[填写报名申请](https://developer.huawei.com/consumer/cn/activity/101724324266937387/signup)，审核通过后方可使用非公开发布。申请完成后，可在[华为开发者联盟官网](https://developer.huawei.com/consumer/cn/)"我的 > 我的活动"模块查看您的报名状态、审核结果以及其他相关信息。|

## 未上架应用申请非公开发布

未上架应用可以直接上架为非公开发布应用。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 选择要发布的应用，参考[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)完成应用信息和版本信息配置。 注意
   >
   > 按照法律法规要求，应用非公开上架同样需要提供相应的资质文档，具体要求请参见：[应用资质](https://developer.huawei.com/consumer/cn/doc/app/50104#section12801034120)、[配置备案信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-record-0000002319594705)。
3. 选择软件包后，"应用上架 > 版本信息"页面会展示"发布类型"区域，选择"非公开发布"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/WD_VVy60R6Gen4CSnH8k8Q/zh-cn_image_0000002789636988.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9BEEA855D0FC0FB28FC9A0429695244C4DED2FA83B22BFE893CF4BFECB5BB1B)

4. 选择"非公开发布"，阅读弹框提示，确认无误后点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ArLdEP9QQ7SgH1CjxoJW6Q/zh-cn_image_0000002789637002.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDC1616CB05CFC83CE59D08B94F807BC5B82633164F5B64E178D9F11065FCFE3)

5. 点击"提交审核"，将应用提交至华为方进行发布审核。 审核通过上架后，版本信息页面的"发布类型"区域展示应用分发链接，链接形式为：https://appgallery.huawei.com/app/detail?id=*包名*。

   您可以将该分发链接分享给目标用户进行下载、安装或者更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/KBK_p-UuTjuaxsplhaMRvA/zh-cn_image_0000002818836385.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=0798EC611273030AFA3AA70D0A33C8888CAECAE4A0F98B8C65216E6346CA990D)

## 全网在架应用申请非公开发布

已全网上架的应用，也可以通过升级版本的方式更新为非公开发布应用。
> 注意
>
> 非公开发布版本上架后，全网版本自动下架，后续也不支持再次转为全网发布版本。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，点击"应用管理"。
2. 选择要申请非公开发布的应用，参考[升级版本](https://developer.huawei.com/consumer/cn/doc/app/agc-help-maintain-upgrade-0000002236494386)完成应用信息和版本信息配置。
3. 在版本信息页面的"发布类型"区域，选择"非公开发布"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Sq0Q9dkWS3qMw4eI-pvb9w/zh-cn_image_0000002818956299.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D716C43E852B0BD33BA2EDA26834BA9C9A8D2FC3CB7CA8DCB63D6DEA1AF881C)

4. 阅读弹框提示，确认无误后点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/17om0WwsQw-anwv23SfySg/zh-cn_image_0000002789796922.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=2807D2A362F8ABF4A753B171962B34600F2297DFF28CFD17840464143E4F5751)

5. 点击"提交审核"，将应用提交至华为方进行发布审核。 审核通过上架后，版本信息页面的"发布类型"区域展示应用分发链接，链接形式为：https://appgallery.huawei.com/app/detail?id=*包名*。

   您可以将该分发链接分享给目标用户进行下载、安装或者更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/pwct04pxSJCIVx_lcRbp5A/zh-cn_image_0000002789796924.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D2CA1B17B6C453AB619026312609887AC92311B6AC12CA41394ED0D6650C15)

## FAQ

### 应用提交了非公开发布之后，能否再更改为公开发布？

一旦申请为非公开发布，无法再次更改为公开发布，请您务必谨慎操作。

### 非公开发布是否需要工信部备案？

需要备案。

### 非公开发布是否需要安全评估报告？

不需要安全评估报告。

### 非公开发布应用委托第三方上传时，需要提供什么材料？

1. 为了帮助您尽快顺利地通过审核，请您在提交上线前，提前准备好授权书及相关证明文件，具体请参考[应用资质审核要求](https://developer.huawei.com/consumer/cn/doc/app/80301)。
2. 为保障用户体验，请补充提供客户的确认邮件，发送至developer@huawei.com。邮件中需包含应用名称，并需由实际使用该应用的企业客户发出，明确声明"认可该应用当前版本功能完整、可正常使用"，以证明鸿蒙版本的功能已通过实际使用方的验证，满足客户对体验的期待。
