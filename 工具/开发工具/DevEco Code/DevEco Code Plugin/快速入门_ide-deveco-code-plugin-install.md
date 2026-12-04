# 快速入门

## 环境准备（Windows/macOS）

1. DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1、DevEco Studio 26.0.0 Beta2及以上版本。
2. DevEco Code插件依赖CodeGenie，需要在DevEco Studio菜单栏点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Plugins** ，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/q76ViHxYQ1ucoWp3p4gI4A/zh-cn_image_0000002821743175.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=421783485F083BA7874DBF0C6FC03BF91E3B89EC64EFFF5C08E167BC0BC2399D)

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** >**高级** ，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/eN8RatERQGqoDNSXl0D8Mw/zh-cn_image_0000002795880980.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=A99A75F4A5ED894FF277D1B8BF657876FD180BA45A2AE00A106EE6E55D3B6083)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/cQvpycrgSo20XHqgGQYVyg/zh-cn_image_0000002792863252.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=31B4CC259CBAFA2DA3773E6A71DCF1B8E0C3F287A9949DE4F9A249FC882B2403)图标，打开DevEco Code**。**
2. 点击**Install Now** 安装DevEco Code插件。若未登录请先点击**Sign in** ，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/xbA2gyalQ1eUFp_4nqzF6A/zh-cn_image_0000002821823167.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=84E5FDE3EEBCE04B7C2DBF286876F4EE109C14CD3A815CE0EEFAB2E8FCEE3069)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

> 说明
>
> * 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/uv_08TVhTUueRc20yG1KaQ/zh-cn_image_0000002793023236.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C2C631747CE681A0AB4C5F7E71A44B30C0D0ABA30260F5CFD9138D17DD8B3C9)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
> * 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings** （macOS为**DevEco Studio > Preferences** **/** **Settings** ）**> Plugins** ，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/Qp5_4S8ITpSPykGvErYBAw/zh-cn_image_0000002821823169.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFEBC3C7796F3ACD096C0F324AC4BC0DFF32EFC796217231E662B1298B5C03B1) **> Install Plugin from Disk...** 安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/1fj-7CJkRCOn3aZCj4wjSA/zh-cn_image_0000002821823183.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE86711AA1211A0E528486F3AA27AB9B7AF977531551812091EF0B1F09B70E29)
2. 在弹出的文件选择窗口中，选择**未解压的插件** **包** 的存放位置，点击**OK** 确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Lz3-_CdARyGGRsi357sgfQ/zh-cn_image_0000002821743167.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD86EAC4C5D3B3B8756C616F8929340B9831D41C4EEBBCF2F4980C8FF1962B3F)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/5I6FwErdS0-D5Zb_g8ItmA/zh-cn_image_0000002793023232.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BDD23297EA5C6A129687A8D7F52F5DB457981BB2B1D12DE43040D67B951BAF5)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> General** 页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/gqK7sV7SSGG7yGdloh0AIw/zh-cn_image_0000002825297763.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=D45E1B91401F618E3F81A6DD41A6EFBF046BDAE87AFB3B6BA901962D6404CB45)

## 会话管理

* **新建会话** ：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话** ：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏** **会话** ：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档** **会话** ：在会话标题上右键 ，点击**Archive** ，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除** **会话** ：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/v1CXv6D7RlC6QzFiUxfemg/zh-cn_image_0000002792863254.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5896A70CDBC0C2C43BFEE1B5F9683EED194D4FEB6C181464EAF4882AC3A53CA9 "点击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/mkwO2iQNSYudKvVUp36UXA/zh-cn_image_0000002792863262.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=37962AAB034F887B01C0EAB64BDA097C4F4DDC84577A92A3215743D832726AFE "点击放大")

* **发送消息** ：在输入框需求描述，按**Enter** 或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/gazdOhE9Q0mLf-QmB4klsQ/zh-cn_image_0000002821743165.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=396A78CEC5F53453AB05A19FF84C50392A8B8871CBA458FC853BC1A7655112A5)按钮发送后，等待回复。
* **停止生成** ：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/_r-wTFnmQ7-OagM1jlVLoA/zh-cn_image_0000002821823181.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=46A2DEE9C66C2068666E2AF481DD660EB0644EC1C11570AA4395B8B0168B5680)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  * 方式一：在输入框中输入**@** 符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fgDczBp2SnW0IERgRqyy9w/zh-cn_image_0000002821823179.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=87311DAD1E9DEC6F22107E09C4136AFB0ED8278D2CEC64BC720C44B639B79E59)
  * 方式二：点击输入框中**＋** 按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/EdDYhWAIRWKfnCrO7iCvWQ/zh-cn_image_0000002793023218.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=87072588976FBBD2160DAFD156726EE94B8BAFBA8201CEC79F106897A7AC306B)
  * 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat** （鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/IZccup7rQZeCLtMhq77fBg/zh-cn_image_0000002792863266.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=07D45B8F844933B932D972784BAA62F8007F5772A4DD4CF136535F0733C7E4A2 "点击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model** 配置更多模型，配置模型具体请参考[配置Models](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/8VvaO4hRSI6kE2AJfFcf2Q/zh-cn_image_0000002821743173.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=481EBFD2BC339E2E8BA5A2E62CF08CA42CC70CF888603232971128E9F2E284B3)

## Agent模式切换

在底部输入框点击**Build** 后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-agent)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/NMVhwWRDQR-DixOi4KzIow/zh-cn_image_0000002825301801.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABBC36D1D922727A9176676CD54DC5087DF8C29936325C2663B002BE1E5BBF1E)

## 快捷命令

在底部输入框输入"**/** "，即可调用斜杠命令，通过键盘**上/下键** 选择不同命令，点击**Enter** 确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/mxWlrvBcSRGBnCP7pLSHkg/zh-cn_image_0000002793023230.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=20AEC454EF776DB8828F190A9033B5D0E65E6CA8C3971BCD8786C36080A8D24C)

