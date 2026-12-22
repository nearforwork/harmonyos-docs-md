# 快速入门

## 环境准备（Windows/macOS）

1. DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1、DevEco Studio 26.0.0 Beta2及以上版本。
2. DevEco Code插件依赖CodeGenie，需要在DevEco Studio菜单栏点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Plugins** ，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/GeAg0ibzRK68IsHWAi5Lvg/zh-cn_image_0000002810431110.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=218447D1EA4925FE083A7D82D9D0C17D3764A2B725D6121E7D3F7C9AAA52C8E8)

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** >**高级** ，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/lZPrXnRoS6CeLtkyrtqdNw/zh-cn_image_0000002810591112.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F263A235752D18FF54E8D6CCEEAD8B3A5BDFAE1F4F284D8C751A9214B325315)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/D2Yg_6QfSwaqX8uR9hTTbQ/zh-cn_image_0000002810431104.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CE14D6E131A4BA829F28A1E317C320A8D72C5E8B6697B3EDE3F38E7C62AC6F0)图标，打开DevEco Code**。**
2. 点击**Install Now** 安装DevEco Code插件。若未登录请先点击**Sign in** ，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/C4taljWSSYaA94oQJuCBsw/zh-cn_image_0000002810431098.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B0C3A3083A590728644F02D004AC45E58728A1BA3166DF44A19998EDA218330)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

> 说明
>
> * 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Jl1Yc6x6RBuXA07RCsRwcg/zh-cn_image_0000002810591086.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=019E1B711FDB920607A5E58237479F352B260F129C8DE05EA45F288D32B1BDB8)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
> * 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings** （macOS为**DevEco Studio > Preferences** **/** **Settings** ）**> Plugins** ，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/sqr9n10oQBaKLtUyTtN4KQ/zh-cn_image_0000002810591100.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2B304FF6B29C87042096B1C5D0227630007C3354DE49369A36548AE23FE3237) **> Install Plugin from Disk...** 安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/7_X2EXzATbKqA2VkUr59yw/zh-cn_image_0000002838591005.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEDC8E1B340BF6F3D00D1675ADAE4429ED67E96CC64325590CBE497764F7ED54)
2. 在弹出的文件选择窗口中，选择**未解压的插件** **包** 的存放位置，点击**OK** 确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/EQ5EXhwoRSC1xV5TgRKbBw/zh-cn_image_0000002838711017.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=015F03778954AA2FF0A126D4993458EC66CFC3BB07F1CC8FEB9F7B36740C9F7B)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/uXWSEN4nR8SaLmqtN0j4gA/zh-cn_image_0000002810431100.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD9946A2BFBA3FC63B90FC1614B2455B098D15BC325130594343DE1090A12811)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> General** 页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/qkUp5aKaQ-u5LAZIV_NDVA/zh-cn_image_0000002838591023.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=A29D6A009D7598DCB3C96231A52DE965C1A9DC95F31F397A171267DBC4F7BDE9)

## 会话管理

* **新建会话** ：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话** ：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏** **会话** ：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档** **会话** ：在会话标题上右键 ，点击**Archive** ，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除** **会话** ：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/K5A0-YH5TtmukbzIE0gdBg/zh-cn_image_0000002838591011.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D153EA89D63567CDBF107A69478A33A194A879D749A19CBE5D882B9B5F0A95 "单击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/CfusDVOuQWqn7YBhd7nGcQ/zh-cn_image_0000002838711027.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C882712C3AF7D8B410367490A12D9BFA08149B3981E2CBF3117FAF82FB5D34B "单击放大")

* **发送消息** ：在输入框需求描述，按**Enter** 或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/yKYnTzdiRSKLIUJswif37A/zh-cn_image_0000002838591007.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B47019609C621F27E5C073A91CC64B82355EF41062A596A8102F0E2CE25FBA7)按钮发送后，等待回复。
* **停止生成** ：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/QlEZamq3Si6Ko2dFew7JQA/zh-cn_image_0000002838711041.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E3059CAB994E1D961463238D349A309445DDC8B7F42CF36556AA517456DE0D)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  * 方式一：在输入框中输入**@** 符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/5MJ_Ro4XSfiNg4nEn2m0hQ/zh-cn_image_0000002838591015.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B60A6F152F2249C60F07BE399CD958B9E43BC4089E07DF202BF0B3CD9BE6F4)
  * 方式二：点击输入框中**＋** 按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/PHgjiRINTTCKqFG_rGj9TA/zh-cn_image_0000002810591116.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA7BE5567DDC56DA1EBB83B7E5EEFC1C2B54A899179A40E3091CF2B47D487FA)
  * 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat** （鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/CZ8cz-YBQ72IsmEs-yn5_g/zh-cn_image_0000002810431096.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F79F82F93BAD04579F35CD09B2E20D4B657453CE21EBF7085046E89DA45BA576 "单击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model** 配置更多模型，配置模型具体请参考[配置Models](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/6B_WlBxGQNC8PY4ncRqu3A/zh-cn_image_0000002838711037.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=51CBB104D08914EEC6C6825052CDF4423EA90181DE5953E06833E77000E34F72)

## Agent模式切换

在底部输入框点击**Build** 后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-agent)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/yf-ewPSLRuejFXYbyEpsfA/zh-cn_image_0000002838590999.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=91162DEE3D22A1F1BBA4003C0B9B4B2399A5985FCA096EFD4657828BD17AB349)

## 快捷命令

在底部输入框输入"**/** "，即可调用斜杠命令，通过键盘**上/下键** 选择不同命令，点击**Enter** 确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/-RxIesR_ROGVxyq18mVP3Q/zh-cn_image_0000002810591104.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=281F5755A6721EBD509792B7D730DBBB64135ED3B77489CBDCE7AB4554596DD0)

