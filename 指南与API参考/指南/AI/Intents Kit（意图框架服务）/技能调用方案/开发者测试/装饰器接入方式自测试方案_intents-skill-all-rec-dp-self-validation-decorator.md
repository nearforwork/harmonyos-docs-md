# 装饰器接入方式自测试方案

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/QjRnx30KQ1SewFuI3ic8pQ/zh-cn_image_0000002801308534.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D52D78624E70981A5BCEAA11D529DB6D3691B637EFA22F0FEC0792DCFC390B2)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/dopPS2l9SZamKV4VYPqSFw/zh-cn_image_0000002801148592.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=27B0FFB46F2876B117A6ED2893345829ECA8AE30A338382FDA214E43B93285F0)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/qmyE6Z4PTDC6cTFMo2Pa-g/zh-cn_image_0000002829708447.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17A964B5402A8D4CD7C71F0CC4950792B3DB1368B2863A2BA25260EC173D4CB)
2. 点击"注册意图"，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/TLSCf6t8SYCPZ7A3nFpOVg/zh-cn_image_0000002829748391.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EA968715E018B4A7C6E2506F7BFE2781D5F6C89512BA32EB978DA9E1D464A81)
   1. 填写意图注册信息，点击"创建"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/lJR-otIlRiqmWlRWZWGXRA/zh-cn_image_0000002801308536.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57B83E6984B656BFD6CE6156B0F3F336EE2A224D70E2CCE969EB3A052D2FEEC)

      |名称|描述|
      |:--------|:----------------|
      |意图注册协议类型|选择意图标准协议。|
      |意图集（插件）名称|需唯一标识。|
      |分类|开发者根据自定义意图选择对应垂域。|

   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Pg-8WcVNT1SStwpPfc4Lpw/zh-cn_image_0000002801148594.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=75E952F297227EBC62D7679221656C5FD53C9F5A85373F11FA60052E69C1145F)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/gVD2WJrJRqG3mXtZA2jCeg/zh-cn_image_0000002829708449.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EEA58A5E9707FC69A979CA763FDB1E3B1AA830630B81CB4EAABF3DE7D693E05)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/J8XQAtvVTfOQQPHmGsTJ7g/zh-cn_image_0000002829748393.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=498C6EA2869F3494432CCF55F6F536B2C15608E34737AF42468F657B9220644A)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击"保存"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qDsiA_1fRsKvNmFV9SVkvw/zh-cn_image_0000002801308538.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=F50048C90E2F46E2572D38C3A5B5B19DE54CC14CB83BF19E965D60520CE28485)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```

5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击"编辑用户组"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/gqNPaTOZQ32Qg1fFbE0Qdw/zh-cn_image_0000002801148596.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=B406E783C4BFF058546E411E3750DCCB423F0931EB413D67DCEB61ED56E6E475)
   2. 点击"新增用户组"，填写用户组名称，填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/MIZ1icv9TIiWKmC3rzWZ3g/zh-cn_image_0000002829708451.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=242FC7E3766452738D4805D4FCE1052B8363539CCC4557BCA58858BD7A13E317)
   3. 选择已新增好的用户组，点击"管理用户"进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/TVSYVVJoTrSmXx1xgiMslg/zh-cn_image_0000002829748395.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=738E58C1F70DAD5733F8BBB0C8C18A96667973BC8051681DD3A3AD5FF8557168)
   4. 点击"邀请用户"，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击"确定"（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/7F_Wyc0lTteclseugGyLoA/zh-cn_image_0000002801308540.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=D11D89CF4E0AFCD610494290AAA5FCE0E6EA2F00C4A136ABA6B564F556595C76)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/cLWOjyZMR5KTOLu5QSeVAA/zh-cn_image_0000002801148598.png?HW-CC-KV=V1&HW-CC-Date=20261208T060748Z&HW-CC-Expire=31536000000&HW-CC-Sign=290432BB4FB6413EA5126EF30943843B431F8FEA0FB3BEE71ACFCA8DED68E101)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。

2. 在调试设备上登录已添加真机测试用户组的华为账号。

3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。

4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。

