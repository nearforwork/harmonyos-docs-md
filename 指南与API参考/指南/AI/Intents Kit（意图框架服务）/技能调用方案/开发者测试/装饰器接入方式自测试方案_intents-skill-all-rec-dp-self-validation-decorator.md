# 装饰器接入方式自测试方案

从6.0.0(20)开始，Intents Kit向开发者提供意图调用调试能力。开发者完成代码开发之后，功能正式上架应用市场前，可以在HarmonyOS 5及以上的设备上面进行自验证，调试分为两个步骤：环境准备和联调验证。

## 环境准备

1. 进入意图注册配置入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/_O1GZ9pKR4aNAWAaLirRhA/zh-cn_image_0000002812746482.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=3461DB6DF4ACE124FD391EF5B349DA4891042E38747FDAF8AFB503DCBE7B2B33)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/yb5FvzEITSamadYxky01Cw/zh-cn_image_0000002840746323.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=E43545AF6A0AC5449ECB5D4798DB5E896824E5EF31BEAEBAEDB799F5B6D1AE72)
   3. 在资源库中点击"意图框架"页签，即可到达意图注册配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/c3Si6xTURAukZpe3Zy0f1g/zh-cn_image_0000002840626333.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=6187B55CC4DB3DC563C27626EA2D83CD36B012DA5F6499994451FA10CA4B00D4)
2. 点击"注册意图"，新增意图集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/imsCAqVzQOehwKVoTZ-JuQ/zh-cn_image_0000002812586478.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9FC67FE3A92EF49944D9061BA22CF4E6FCFB064AD7DDDDA9329C0F5E38A537E)
   1. 填写意图注册信息，点击"创建"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/eQcDjSf1Q7-6-CvkaHOaDQ/zh-cn_image_0000002812746484.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0849FDEB5AD77B3A15AD4D374A3B8E9AEB0E3E197EB8CBD159A4904FB7DC0D7)

      |名称|描述|
      |:--------|:----------------|
      |意图注册协议类型|选择意图标准协议。|
      |意图集（插件）名称|需唯一标识。|
      |分类|开发者根据自定义意图选择对应垂域。|

   2. 编辑意图集基本信息并保存。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/f9R1e2n6RK-A0GhBETXdYg/zh-cn_image_0000002840746325.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB5D79FBBA364688D3CBFFDEB4BB20C845EEB3283AD90A7E8FB336AC42007284)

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

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/AM0rYtG-S1KPb80sYot6-w/zh-cn_image_0000002840626335.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2DF36E37EDE3B4B11EA36852817C25DB738BC42C003718288542E8446E5B63)
   2. 选择自定义意图并填入意图信息（根据接入方案进行填入），填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/K4nPCKJkQuuGUB2MgIncOg/zh-cn_image_0000002812586480.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDC4D5BD7B217C72C7251C8CF3ED0D78E9D5B01FAFA18FCB231E87C69490DC18)
   3. 展开已创建的意图，新增自定义意图输入参数和自定义意图输出参数，新增完毕后点击"保存"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/PgRLuDq-SCmKK4cSXf5u1A/zh-cn_image_0000002812746486.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=18A7C431022E9790BA949302931CF024299B3C3C8661446976D250B15808A267)
4. （可选）新增/批量导入意图使用样本，用于提升模型对意图识别的准确率。

   ```screen
   ![decorator-test-11](figures/decorator-test-11.png)
   ```

5. 添加账号至真机测试用户组。

   1. 切换至测试页签，点击"编辑用户组"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/JByvRM2GRye9n_7XrL1aGw/zh-cn_image_0000002840746327.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3AC5292F309C4E01E0834CD90BAE547F9FE197C2F7192ABCDA82A7980A5432)
   2. 点击"新增用户组"，填写用户组名称，填写完成后点击"确定"。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/Tb1GR58jQRKzyYgc7a9Fyg/zh-cn_image_0000002840626337.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=120801965685CDBD815A92E5DEAD310E7E23B252D1E4507691CA98F9B326F557)
   3. 选择已新增好的用户组，点击"管理用户"进入。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/AvqueAgUSvOopFsgdZKn7Q/zh-cn_image_0000002812586482.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=B340F00E49F5B480B592CB0CDF61BB4F30AFC478937C6439E605CCAC3CDE657F)
   4. 点击"邀请用户"，填写测试用户的账号信息，账号类型支持选址邮箱或手机号码，填入后点击"确定"（测试用户须为该项目团队下的成员）。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/wswuSKRVTGyJ6u1nLcz3qA/zh-cn_image_0000002812746488.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BA18F7F549F3D0DBCD675D7750D9A610B37C9D5C42E2A9594E31697BF6D09A8)
   5. 返回测试页签，选择所创建的真机测试用户组进行保存，点击开始测试准备，开发者即可通过HarmonyOS 6.0.0(20)版本及以上的设备在小艺进行端到端测试。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/cvWvKzJhQKGag1g6MgtmWw/zh-cn_image_0000002840746329.png?HW-CC-KV=V1&HW-CC-Date=20261221T083046Z&HW-CC-Expire=31536000000&HW-CC-Sign=252D41FA32D71E2177ECE8354D6062BC91C030046C1817EDEEC9C8921B0B88B1)

## 联调验证

1. 开发者需确认调试设备系统版本为HarmonyOS 6.0.0(20)及以上。

2. 在调试设备上登录已添加真机测试用户组的华为账号。

3. 检查小艺App是否为应用市场最新版本（需升级至最新版）。

4. 长按电源键/语音唤起小艺，输入测试语料，验证是否能正常打开应用内页面并传递参数。

