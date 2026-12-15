# 快速入门

## 环境准备（Windows/macOS）

1. DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1、DevEco Studio 26.0.0 Beta2及以上版本。
2. DevEco Code插件依赖CodeGenie，需要在DevEco Studio菜单栏点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Plugins** ，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/v2OQmtKkTX2kw8Wc2vhAgQ/zh-cn_image_0000002821743175.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6EF2E8EF0E4165BCA1DC505DCC9660767306ECCEA6A24A263AA70CCD6AE4D43)

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** >**高级** ，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/a012hdE6RvG56SpLCgnCNQ/zh-cn_image_0000002795880980.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44125A1F58BDFC94CA2CA42E44DC3E18140851BA8A024696628F02E05D717C0)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/4edTE-Z0Qa-yYqAh38oiJQ/zh-cn_image_0000002792863252.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE1A88298070B65B99B6AB409E7AD83E5CCFD4F588F537DD5D3864949A593DC8)图标，打开DevEco Code**。**
2. 点击**Install Now** 安装DevEco Code插件。若未登录请先点击**Sign in** ，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/ZMPrbP9eSxagZZQwp6mw8g/zh-cn_image_0000002821823167.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DAFB6878A4DD89512D9C21357EA36EA9DD3C86A115750D7BF3D5CBF5E1C8061)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

> 说明
>
> * 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/rbQFt-VLSfS37eyYCwFdiQ/zh-cn_image_0000002793023236.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=49137297A9D9537E4E86A835A766B63D1071A8DD0FBD653C9073A81340609DCD)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
> * 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings** （macOS为**DevEco Studio > Preferences** **/** **Settings** ）**> Plugins** ，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/6FZ2XGeeRF6rJM5N9zgJHA/zh-cn_image_0000002821823169.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC7C5A0D1776D1A5DCB18ACD829DEF6D931344777FEEEBB04E81C1740F2A3CA3) **> Install Plugin from Disk...** 安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/SbiU504qTKmOTzcWBFQg2A/zh-cn_image_0000002821823183.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=785295C2CA005576608BF45C162FD5D12013111830C48660E65D96E4449D9E70)
2. 在弹出的文件选择窗口中，选择**未解压的插件** **包** 的存放位置，点击**OK** 确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/bhfFuVxdTd63aXeB1KaggQ/zh-cn_image_0000002821743167.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF7C28592D1F6FC6C3A82E6A82D556F60CC4F5421571F391F4DB4806B3550738)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/ykPmmSzwToWl9PGcAWkNDA/zh-cn_image_0000002793023232.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=13E3D89640A6B31D783F220B9C714155312ED4A922B944273CFC32C56721030E)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> General** 页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/ae_L3L9lSZ-xmIGD9HWoAQ/zh-cn_image_0000002825297763.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=53D6672E0868702752559CE3ABFF5808EEEDE79EA1C70230F96C51E87EC6CE65)

## 会话管理

* **新建会话** ：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话** ：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏** **会话** ：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档** **会话** ：在会话标题上右键 ，点击**Archive** ，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除** **会话** ：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/HtPrAT-gQ1ecS9U_gD1gug/zh-cn_image_0000002792863254.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=316353FF204A7E3FB31445277E681E0438D6300DE8BE7D064F8CBB3A17BFF40B "单击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/64FzRoDvTXGc4t8Ekxuqkw/zh-cn_image_0000002792863262.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=442A1E74E2AD3996CC5125336FB9AC441D9B433399F716FB3C235294A51F2440 "单击放大")

* **发送消息** ：在输入框需求描述，按**Enter** 或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/jkKuLIRNRMKctcOnr1h6GA/zh-cn_image_0000002821743165.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EAEE859BCD77D19529BA1E8339E466D7D2A03C573AFF5D32F234C7B4E9A078E)按钮发送后，等待回复。
* **停止生成** ：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Y8U-rrofQ7upyuPy4atPgw/zh-cn_image_0000002821823181.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=F633BABFE9307B681170E14F77829BB44584C099A8C1476DF3FD82E274E24DDA)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  * 方式一：在输入框中输入**@** 符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/MSWhbnIzSQikVb0VRr-68w/zh-cn_image_0000002821823179.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4CEF4837583E54E43F5021C5B6A44E6F223053A92A3C67CAC045F568D5F204B)
  * 方式二：点击输入框中**＋** 按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/wz9AdtX-QRCfVZx2acXzbQ/zh-cn_image_0000002793023218.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31EDA4E0B7B6CF1E433BE6E2254723189074DF4EED16053CA0E311D147C3F7A)
  * 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat** （鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/rP2vqp8iR2qVjVnhJRm8XQ/zh-cn_image_0000002792863266.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA5A9605C6A33DA4660DA98BBB560E5EAA5BA8A498E256AF98B09E5273BF5BAC "单击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model** 配置更多模型，配置模型具体请参考[配置Models](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/fvxvQRGVQJCGxbE_O9SMVQ/zh-cn_image_0000002821743173.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=D603E14D504983A61C04C26D040C0D7146F5AEFF92BC69C0562AB4F29E2C48DC)

## Agent模式切换

在底部输入框点击**Build** 后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-agent)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/MAys_bf5ROypyMg6xSTKmA/zh-cn_image_0000002825301801.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB7958198CF2831261FDCF5BD14E49D49782EC3CE4D4D7FF5D233C6EBD9B2B97)

## 快捷命令

在底部输入框输入"**/** "，即可调用斜杠命令，通过键盘**上/下键** 选择不同命令，点击**Enter** 确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/hqYLEpSyQKuYjGGt7VeCdg/zh-cn_image_0000002793023230.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F6D142C3808CB3DA9899024488924FCA62963654548457DBDF7D17CB1D1EB2F)

