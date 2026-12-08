# 快速入门

## 环境准备（Windows/macOS）

1. DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1、DevEco Studio 26.0.0 Beta2及以上版本。
2. DevEco Code插件依赖CodeGenie，需要在DevEco Studio菜单栏点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Plugins** ，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/2KeuvJEiTBOBwwdXkO_F0w/zh-cn_image_0000002821743175.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E1AE5926D9662DAC668D92A04B2EBC2E7B7F297852FE553C3A8912DC4C8DF2)

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** >**高级** ，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/FjSMseCuTIKPdVxtjDYQGA/zh-cn_image_0000002795880980.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACCE0C84310AF2AEF064FA64FD932F1A6ACB68F5F56CAA6432B84382F7832162)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/4TxCZIk6TwuhT2HQEuN2CQ/zh-cn_image_0000002792863252.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=43F40658A28F13D4CEFD50576210AB8A7BBE40B6F6961B4FD0DA6D8629A2A62B)图标，打开DevEco Code**。**
2. 点击**Install Now** 安装DevEco Code插件。若未登录请先点击**Sign in** ，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/fnlnuSTDRxmhKMDSwtt7HA/zh-cn_image_0000002821823167.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF20D727A985E29C2DE961335AEAAAD5820A0AD6ED16BE8E364FD8B69D8F47D)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

> 说明
>
> * 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/qVwmHlbLQwCSrJgzGF6dEA/zh-cn_image_0000002793023236.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=71A01084A1064721BF2E65E97F16062075B01607A22FA6AB19B737AB17BB7604)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
> * 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings** （macOS为**DevEco Studio > Preferences** **/** **Settings** ）**> Plugins** ，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/-k6lZ_kbQ6y9p-IFRj7rOQ/zh-cn_image_0000002821823169.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=934CCE5304E237232BCACBD36531E6985DB6B2C2BABCA76C0E57F5C41790CA66) **> Install Plugin from Disk...** 安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/G1G7R6L6QJenlDrYHHrPWw/zh-cn_image_0000002821823183.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=24F1E234EBFE2E1B50C6C651F2DBBBF576C911117F1CAC0696134B2356DD0660)
2. 在弹出的文件选择窗口中，选择**未解压的插件** **包** 的存放位置，点击**OK** 确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/B1e1_3JOTJ-xvtYqRJAsPA/zh-cn_image_0000002821743167.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=E832919043E1F9CCED0E3C2B670E3A72EB08EF1B285AE8EFC2DBF04F985F6AC9)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/bnENEmKjTL2Z_tqhKJf_ew/zh-cn_image_0000002793023232.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FC85116002BA543C3F9957065597610F4983997309302F337F23BBC0A00DCC0)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> General** 页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/aKR5Qmm3QLePdYmwvA7J5A/zh-cn_image_0000002825297763.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=360B271C138E78521B2C13EA65AB6760D3E81C6E4F635D56711C738C4D6FC68F)

## 会话管理

* **新建会话** ：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话** ：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏** **会话** ：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档** **会话** ：在会话标题上右键 ，点击**Archive** ，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除** **会话** ：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/emifDfETS1iaBmZmFK42mg/zh-cn_image_0000002792863254.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=54923F24C87C9CCBB682E9E25F01AC80629F4A9F7B90EC8EE97AA339351BFA3E "单击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/b-RqL9SeRAaxYbi_-SU4EA/zh-cn_image_0000002792863262.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=09C2477CF200D26896CD5A0F250660F154E4B76FD5C4A3EEBD099FE525960F36 "单击放大")

* **发送消息** ：在输入框需求描述，按**Enter** 或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/HJI_AgCeRZuCld46hDIYnw/zh-cn_image_0000002821743165.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E5B1D9771290EA79E18497FB294E6A37B62D12037847B520D418693F9E1084D)按钮发送后，等待回复。
* **停止生成** ：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/CFEpZsL5Qru8q8-BlXztfw/zh-cn_image_0000002821823181.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=3999C0372ECAF81C049F265AF1BF98986674F7949D72271D17DDB79BB721EF7E)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  * 方式一：在输入框中输入**@** 符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/bGMEE63VQMenHJ73CL5KjA/zh-cn_image_0000002821823179.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=A35F54A488E3B4213C9ED6D05F1626DB0569F26415EB65BEFE5968413C920E0A)
  * 方式二：点击输入框中**＋** 按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/whVvadIkT_aVV6IixAD6EA/zh-cn_image_0000002793023218.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=95CE9DEB96E056B70C73A7832EC4468314D53F9D89B19F4F4B7A6D187758852F)
  * 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat** （鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/mmAQtSX7T5SRkYki9L81Gw/zh-cn_image_0000002792863266.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7341EB5209BEC2EDB260B20FAD6A3D8995E633561AD18C1EE49EA38C760A074 "单击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model** 配置更多模型，配置模型具体请参考[配置Models](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-models)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/EWAXGe8hSnWn6N95MI6J7w/zh-cn_image_0000002821743173.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7746765B7D7F7BDA2BDBCD2BF48FF9992300BB29D6FC21FDCB8A4A439113D3F)

## Agent模式切换

在底部输入框点击**Build** 后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-agent)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/gcN2mth5SBW7Z9n0LsmM3A/zh-cn_image_0000002825301801.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=E35F5AF1995EF4D9F85356456138213DD5B80B87325D00EE0258FD2F4FBCA047)

## 快捷命令

在底部输入框输入"**/** "，即可调用斜杠命令，通过键盘**上/下键** 选择不同命令，点击**Enter** 确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/RkeE1JZhRh2Z1MZX9QG8GA/zh-cn_image_0000002793023230.png?HW-CC-KV=V1&HW-CC-Date=20261208T063341Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C35CFD939CD4EDAEC0BD4C91143FF7D42CC9C0B7BAC2B403E4151376062C232)

