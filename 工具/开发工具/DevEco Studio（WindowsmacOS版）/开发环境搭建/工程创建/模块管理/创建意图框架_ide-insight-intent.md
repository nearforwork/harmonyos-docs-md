# 创建意图框架

DevEco Studio支持创建意图框架，帮助应用理解用户意图，并提供相应的服务和体验。

## 使用约束

* 支持API 11及以上工程创建意图框架；
* 仅支持在Stage工程的HAP模块中创建意图框架。

## 使用方式

1. 选中模块或模块下的文件，右键单击**New > Insight Intent**，进入意图框架配置界面。

   * **Intent domain**：意图垂域。
   * **Source entry name**：意图框架入口代码文件名。
   * **Intent Settings** ：意图配置。以MusicDomain为例：
     * **PlayMusic：** 开启/关闭PlayMusic意图能力，实现播放歌曲（指定一首）**。** 默认需要关联UIAbility，可在**Ability name**中下拉框选择需要关联的Ability能力。
     * **PlayMusicList** ：开启/关闭PlayMusicList意图能力，实现播放歌单（指定一整个歌单）**。** 默认需要关联UIAbility，可在**Ability name**下拉框中选择需要关联的Ability能力。

     > 说明
     >
     > PlayMusic和PlayMusicList不支持同时关闭，请至少开启一个意图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/vz7isCpNTPOE5Z2F2W4c1w/zh-cn_image_0000002810431860.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A72C33098FDF91290E911401B2D3C627DDB5BADA59DF81BD000B35DFF2907DC)

2. 点击**Finish** ，完成意图框架创建。此时将在**entry > src > main > ets > insightintents** 目录下生成入口代码文件；在**entry > src > main > resource > base > profile** 中，生成**i** **nsight_intent.json**文件，可在该文件查看当前意图框架配置的相关信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/mUcByfNMTky6G2nhSJBQ8w/zh-cn_image_0000002838591775.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=2288CDC699C923039EE2C8AC3B184B1E6A15D8EEE7C2BE2E1345AFD5DBE2E323)

