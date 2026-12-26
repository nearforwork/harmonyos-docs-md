# 装饰器接入方式自测试方案

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/mjhAMHzzSr27LyMrVoJHWQ/zh-cn_image_0000002843859201.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CB2DF9696580C0585464E9499BDF912ECCE6BEA2E58C126E2BBFF3FEDBFC7F5)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kXMcoieVSn6DKGMT1Na8VQ/zh-cn_image_0000002843779221.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=47C90B431EFCA392BBD7AB7B44A539866169B485E4D3DEE072F83E667B355B7F)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/BCYWSZMHQ564YizNlCvU2A/zh-cn_image_0000002815739430.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D4ED58A3A543A014AA071AC210325C6EADDCBF3795FAABC20AC814F0408CE7C)
2. 点击"注册意图"，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/yjDTDFqrQCWZ5pJqK5ckIg/zh-cn_image_0000002815579460.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7815A8E1785E9A59043BD6CE5495E5F82097DF73E3826E842074BB2DCDFD4FE)
   1. 填写意图注册信息，点击"创建"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/mGZr6B6oQdahCNyQasQ2CQ/zh-cn_image_0000002843859203.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E97469AA0323CF58F47F0AC2F9857429B95F6D9F66FB3AF1C9C487CC42EA103E)

      |名称|描述|
      |:--------|:----------------|
      |意图注册协议类型|选择意图标准协议。|
      |意图集（插件）名称|需唯一标识。|
      |分类|开发者根据自定义意图选择对应垂域。|

   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/NtHRpmD1S26SQHDJ-B3yiw/zh-cn_image_0000002843779223.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C78530F4D6C5B34931CC6E539F41F7A1571A9D34FEA9AAD081CAE83CB80E30)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/NmqgKZpxQxiTnfk7J52qWg/zh-cn_image_0000002815739432.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=4091B57D2DD8BE01C9ED8DD57BDE7545D3731ADB174A4867F7AD3E923D0404B5)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/68HnaIQ1The5zZr1whX47Q/zh-cn_image_0000002815579462.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EB882046A95EBEC821DDA8BCFD3177BD733DF808AF896334AFCBFCB4AD62143)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击"保存"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/dbekkf00Q7eSsqTP2MkboA/zh-cn_image_0000002843859205.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=B684DB578DC240E95DAD9E8A50BCC004BD6CA6D3393DC8AB32A3099486479A36)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```

5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击"编辑用户组"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/WZ4nZ_-HS-aQXf782DgrIg/zh-cn_image_0000002843779225.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E69DC6CFAD3EF7125A204B5D8650BFFB3216D131796162F868D3B5F20C3E9CAD)
   2. 点击"新增用户组"，填写用户组名称，填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/iZLBusMZQzGxyS2Aq4HapQ/zh-cn_image_0000002815739434.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=12A2A1CEFC26A7B1088694FBAC0C02AB722717381FD7AF33DB8F2E861A40EBCD)
   3. 选择已新增好的用户组，点击"管理用户"进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/NZzFl2UTSHC3o5AfgV2ckA/zh-cn_image_0000002815579464.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB105710F2E1810736C5DF8D503BE472F580B53D62B72D3A080AC0721A4A3F3C)
   4. 点击"邀请用户"，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击"确定"（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Wd_MLLqDQiG56mVU5GlGKw/zh-cn_image_0000002843859207.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=15FCD0D016006F45170112421EB80EEFCEA5F22D7CB8A9D9E7CD42A40C898375)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/N2vBW3NlSnStNURaxU7g4A/zh-cn_image_0000002843779227.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBBE863EDDA3B635792D7B0FDB14CE5EC8FAF2895AAE897005F585C86469951F)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。

2. 在调试设备上登录已添加真机测试用户组的华为账号。

3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。

4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。

