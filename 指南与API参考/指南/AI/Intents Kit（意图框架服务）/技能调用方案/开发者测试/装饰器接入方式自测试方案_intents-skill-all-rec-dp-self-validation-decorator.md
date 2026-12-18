# 装饰器接入方式自测试方案

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/p4piw-oLQwiuWfOc0yUlxw/zh-cn_image_0000002810525326.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=93C9EF385DA6E691E452051904B57D8E89EF7877BB913F21E93C59F76E7DB44F)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ynFUZvTVSjG2MfkP8sY66A/zh-cn_image_0000002838485259.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89EBD2694DC3EE4438B754EF4B240568275D5F9BB0158EF99FF098DDB9970BA)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/u-0j4Gp8SA-cPGAvUyBmyw/zh-cn_image_0000002810365332.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7E02B75AB7BA389C93EB525866FE040F590554BFE44C5E5E5BEF8DB5B773C39)
2. 点击"注册意图"，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/1Y8i0ea2TW-wkD1zRvvLHg/zh-cn_image_0000002838525231.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FD90E07CEED496CB383291DED0068308D76FB5E79A5BDC62B6D5152A2DBB4D3)
   1. 填写意图注册信息，点击"创建"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/eI3jzOWLSHeDmiWB_MBlXw/zh-cn_image_0000002810525328.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=689AA90068A522855F7D6D55C355FB001D83A477D6E24BF523C82564480E6ECA)

      |名称|描述|
      |:--------|:----------------|
      |意图注册协议类型|选择意图标准协议。|
      |意图集（插件）名称|需唯一标识。|
      |分类|开发者根据自定义意图选择对应垂域。|

   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/AP2gzMGSRbicQsLpq0e0Ig/zh-cn_image_0000002838485261.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAE85FFD8659A1962E76957A7C75110EDF307FC7E2178676B1632B06F4DD6EAC)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_aGRGEHXTfu-9jAX_kTIiw/zh-cn_image_0000002810365334.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=85BCF214F8E013D18EC12C2E33EB6A16934A29C1E0F6C1347F81BF751690F3A4)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Mf8KN1FvQKiZ7pZmCvj2Ig/zh-cn_image_0000002838525233.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE6F213B3B1C954C2BCD9FFA4B7C25039716BA13E271E9554029E22FCA43EBA4)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击"保存"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/rVHxMmn4TkGyZtF6N-CFoA/zh-cn_image_0000002810525330.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B36D6A40C83CC700FD4EA05C2C6351D12B68048CD58295C5CD553872B976012)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```

5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击"编辑用户组"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/bDy7ztlJRASFCXL1RVWSIg/zh-cn_image_0000002838485263.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED7FC5E7F2E9D79CD8D564F15E3B98BBBFE7CC71160FFD378893939722437551)
   2. 点击"新增用户组"，填写用户组名称，填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/evB7VXX2REaw0bc9BXYQVA/zh-cn_image_0000002810365336.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=728187A303F1F50DB9EFE2550A5BE67B0642F3923756394040F9E9BD847163D3)
   3. 选择已新增好的用户组，点击"管理用户"进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/nDr3yVgdTOe_8-cs-7zDuQ/zh-cn_image_0000002838525235.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=16D87B9C6A58DEFBF7DE1C604C3783023B7D4BF4B98FA5E46CE3354E8092B95E)
   4. 点击"邀请用户"，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击"确定"（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/iu-tSAO8TUO62-DBP8rzUw/zh-cn_image_0000002810525332.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CC282312FD706252FC2F8AF6B73FC4A3ACA577B58AFD685BF3F724A7B67449)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/wIzQNWa5T2CasOd8WvUfzg/zh-cn_image_0000002838485265.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=66FBF510EA1B5395EF82B25EE9128795E487540D88FF529A36BE3E086E4A1C08)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。

2. 在调试设备上登录已添加真机测试用户组的华为账号。

3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。

4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。

