# 弹出APK游戏安装页

在快游戏中关联APK游戏即可方便、安全、快速地推广APK游戏，为用户提供基于华为应用市场的下载和安装能力。

## 用户体验

用户点击快游戏界面的APK游戏图标后，弹出mini详情页：

* 若手机未安装此APK游戏，用户可在mini详情页手动点击"安装"确认下载、安装APK游戏。安装完成后可在mini详情页点击"打开"进入APK游戏，或点击"关闭"留在当前快游戏。
* 若手机已安装此APK游戏，用户可在mini详情页点击"打开"直接进入APK游戏，或点击"关闭"留在当前快游戏。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/pp3_XE6FTbir21-uW9QTKg/zh-cn_image_0000002366164164.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE14B39537CBCD3D974290C7ACF0D3D6024FBF23340D93EA986B6483713C554)

## 前提条件

* 已[注册开发者账号](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-registration-account-0000002351933629)。
* 已[创建项目和快游戏](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-create-quickgame-0000002317894816)。
* 相关联的APK游戏已上架至华为应用市场。
* 请提前准备放置在快游戏界面上的APK游戏图标，要求不遮挡游戏主要画面，不阻碍游戏进程，且与游戏整体风格保持一致。

## 开发指导

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Cf_0Zy7sSTW5O9Sl-WeHSw/zh-cn_image_0000002399804001.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=192321224CEAEFDDADB2978CD237BDA18CC6F028F94C0782EBE92BC36613611D)

1. 在快游戏点击相关联的APK游戏图标，调用[qg.downloadApp](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-collection-0000002366156888#section18269112115377)弹出华为应用市场的游戏mini详情页。 说明
   >
   > 未安装华为应用市场的用户，将提醒先安装华为应用市场。

   ```screen
   qg.downloadApp({
       // 替换成真实有效的APK游戏包名
       packageName:"com.huawei.***",
       success: function () {
         console.log("downloadApp successfully invoked");
       },
       fail: function (data, code) {
         console.log("downloadApp fail data =" + JSON.stringify(data), "code =" + code);
       },
       callback: function (data) {
         console.log("downloadApp callback data =", JSON.stringify(data));
       },
   });
   ```

2. 若手机未安装此APK游戏，用户需要手动确认是否同意安装APK游戏。
3. 若用户同意，华为应用市场将下载、安装APK游戏至手机。 说明
   >
   > 若用户的快游戏客户端版本低于3.0.1，将无法下载和安装相关联的APK游戏。

