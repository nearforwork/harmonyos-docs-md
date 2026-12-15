# 装饰器接入方式自测试方案

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/kx4CTtm-SwaJHx1SjcWkTg/zh-cn_image_0000002834466547.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=8114D10765006D6EA2E25A85576FF1241163BA04DF9EB618FA1649F01705FA92)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/jmkg3yt4T1iA1hIzexQbJg/zh-cn_image_0000002806146794.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=4028D95871F62C0C7538A2B4C1A8771F892CC17EC69BCA7A892E3A60E4677DE9)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/xlYKdcxwQjezf7MHYpv_ow/zh-cn_image_0000002834386555.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=45CD8C513009365C2F57F4F480A56AA066723E660D1E61B1419BEDA192757B8F)
2. 点击"注册意图"，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/qkIhO8LERQquM3ssceAGSg/zh-cn_image_0000002805986864.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC4987477B2D7333C9C93FB04038DAA09FB7EB420B74C5BDB4FDFC38BEDCA25)
   1. 填写意图注册信息，点击"创建"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/YtxGPSGGTNCrHzIl_nzhiQ/zh-cn_image_0000002834466549.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E566A3190AB3F6AE2E5D4479587E4A2F09BDAB6A7E36C9E199BF7BE4100FC3)

      |名称|描述|
      |:--------|:----------------|
      |意图注册协议类型|选择意图标准协议。|
      |意图集（插件）名称|需唯一标识。|
      |分类|开发者根据自定义意图选择对应垂域。|

   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hYqVd9qzSnmAy5N501nHZQ/zh-cn_image_0000002806146796.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E8B01CA8648EA9CFDF81E3893D50BD171DDE7C8EF39BEF1CCB8A406744A30A)

      |名称|描述|
      |:------|:----------------------------------------------|
      |意图注册名称|填写应用名称。|
      |APP名称|填写应用名称。|
      |关联APP|选择需要进行测试的应用。|
      |支持的设备类型|选择手机、平板、PC。|
      |版本号|开发者自定义，仅支持正整数。|
      |版本描述|开发者自定义，该内容不对外展示。|
      |图标|尺寸：72px*72px（1:1） 格式：png、jpg、jpeg 样式要求：方角、不透明背景|

3. 添加意图。

   1. 切换至意图页签，点击"添加"，进行添加意图。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/6mTrvYhFTPezgFPTym603w/zh-cn_image_0000002834386557.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=419C2BB18D3C145ECFF8D3BA53BD36DCD0D703E9001F567D0C402C75A63B1715)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/e5vAt81bTmSSipD4SLztyA/zh-cn_image_0000002805986866.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=373BA13519E9FD629A7CF29B6DAA6F79856909F86DAE1E0852C124801BF38CC8)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击"保存"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/EoSRDJReSHOjbMqomufxMA/zh-cn_image_0000002834466551.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFC3EB1D11684FCEEF63D08D1B65CA907D02D0CB1D0D0B05E467A29E66448A79)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```

5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击"编辑用户组"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rjChoFYvQYiHyp9kZeUHxQ/zh-cn_image_0000002806146798.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=894BD9BF6C0D54252D8A4B5FFDA1A020AD4CCF65505D42FCCEEBC25B7B137D3E)
   2. 点击"新增用户组"，填写用户组名称，填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/QADfh_etRXy1Edye3rYCqw/zh-cn_image_0000002834386559.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=08D7BE8DAD9C2578D4A1DFFD99B93F0DF68719F79096154A2C6FFECAD8B09A18)
   3. 选择已新增好的用户组，点击"管理用户"进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/n9x03zk2QaalVJbwBBlgbQ/zh-cn_image_0000002805986868.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=A861A537FEF4561C01E3D2E710D66F232403F4C7CC3605AD6550C57BB102DC9E)
   4. 点击"邀请用户"，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击"确定"（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/tFYQdUD-SKKNHY5TelfgTg/zh-cn_image_0000002834466553.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5D1493E3214BD504AA53B96AE9A7385A2B7AE8A948DC161EC0CA6A91F2CE8ED)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5P2DFkfhQOSIQYDEv5cTmA/zh-cn_image_0000002806146800.png?HW-CC-KV=V1&HW-CC-Date=20261215T061714Z&HW-CC-Expire=31536000000&HW-CC-Sign=54E3AD5E9658A3F799D051AC84368384557026B2499DBD182532DFF1007E1F79)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。

2. 在调试设备上登录已添加真机测试用户组的华为账号。

3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。

4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。

