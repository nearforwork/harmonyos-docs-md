# 开发者关怀

从HarmonyOS 6.1开始，支持开发者关怀功能。开发者关怀致力于为您提供安全友好的开发体验，解决您在设备调试过程中因系统安全保护机制而遇到的不便。例如：当您的设备多次出现系统异常重启后，出于安全考虑，系统将关闭并锁定开发者选项。若您的设备出现开发者选项开启失败的情况，可借助"开发者关怀"功能解决您的问题。

## 运行机制

考虑到您的设备可能处于不同的网络环境，我们提供了在线解锁与离线解锁2种方法，二者最大的区别在于您的设备是否能联网，以及解锁过程中是否需要您的协助。联网情况下，设备将自动上传解锁请求给AGC（AppGallery Connect，华为应用市场），并根据AGC下发的解锁凭据自动解锁设备的开发者选项；未联网情况下，上传解锁请求和下载解锁凭据将需要您的协助，具体如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/2Lu20287StGV9WqPHG0TQg/zh-cn_image_0000002821742593.jpg?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=818864FA0D2CBA1E8822C423F4007B34C03A122B5A2DC824D56CB0E46F040887 "点击放大")

## 使用流程

本章节介绍解除开发者选项锁定的2种方法及其具体操作流程。

**开发者选项在线解锁**

* 使用在线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"取消"，打开WiFi或数据流量，设备联网后再次尝试打开开发者选项将触发设备进入自动解锁流程，5分钟内设备可自动解锁，届时再尝试打开开发者选项即可成功。

**开发者选项离线解锁**

* 使用离线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"离线解锁设备"，设备将生成离线解锁申请文件 。您将解锁申请文件导出到电脑，并访问AGC网站申请解锁，会拿到AGC网站生成的解锁凭据。最后，您把解锁凭据导入到设备中（与离线解锁申请文件同路径），再次进入"导出成功"弹窗界面，点击"解锁"按钮，即可打开开发者选项。

**图1**解锁操作流程示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/opNeZz2oSR2oOZjWzFE9zQ/zh-cn_image_0000002793022646.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C7826A808F6D384116D9A0FEF37EFDD693C6F50381A71480DF33A04E884E3E3 "点击放大")

### 在线解锁

开启开发者选项失败，且您的设备具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 设备联网。

   点击"取消"按钮，打开设备WiFi或数据流量，确保设备可联网。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/gpmME-VCRF2_S305Bsc1JA/zh-cn_image_0000002821822585.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=51F36D16FB10AA80BA15F253F7635A966924CC6032286D3F9E000EC287A813EF "点击放大")

2. 触发在线解锁。

   您再次尝试打开开发者选项，触发在线自动解锁，在"开发者模式打开失败"弹窗界面点"取消"退出。

3. 解锁成功。

   由于网络和AGC云处理等原因，在线解锁可能存在一些延迟，您可每分钟尝试打开开发者选项，一般设备在触发在线解锁后5分钟内，可自动解锁。

### 离线解锁

开启开发者选项失败，且您的设备不具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 触发离线解锁，导出解锁申请文件到电脑。

   点击"离线解锁设备"按钮，触发离线解锁，在弹窗"导出成功"后，设备会在Download/SecurityGuardAssistant路径生成解锁申请文件panic.json，导出此文件到电脑。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/JSICiXDbTjWps8Yz9JINNA/zh-cn_image_0000002792862678.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=42AF024E5B220866449725504818457CA78611E1A115815896CA2BAA58D3119C "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/LEHBNKcNS9W-gDz35jj7-Q/zh-cn_image_0000002792862682.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4D2EBDB8BD731345E8D322B99BC037A0BF263B4E7052307AEBEF880F0A204F0 "点击放大")

2. 访问AGC网站，申请解锁凭据。

   在电脑端访问AGC网站【开发与服务】->【质量】->【开发者关怀】页面，上传解锁申请文件panic.json，获取解锁凭据文件。
   * AGC网址：[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject/461323198430420904/97458334310914890?extrainfo=)，登录您的华为开发者账户，进入后选择或者创建一个项目。
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前没有创建过项目，请点击【添加项目】，输入项目名称后点击【完成】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/-6iOjCTmTRSRH6Blc22tWQ/zh-cn_image_0000002793022644.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=105D77DAB976DEA290A4CC1AF6537C194FFCFB07D44D185493F16D0192C04348 "点击放大")

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/BMVSp4SsSqa0m-6krx8SUg/zh-cn_image_0000002821822593.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F6DFCAB29378A0D5CE941CA4BBB1BBAA6CBFA4CCFCDDA4E98FE6E2C7A1FBD0 "点击放大")
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前创建过项目，选择已存在的项目即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/T-d2sD_JRWWnpk1sO4ZFKg/zh-cn_image_0000002821822581.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=268B75AAA3F18837C6F48F4930A435D9293F18DB931789D73CC1E8B9ADE20EA4 "点击放大")

     * 在【开发与服务-项目】页面，【质量】栏目下即可看到【开发者关怀】菜单，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/dgHRSqtXTcOqIS-7iMUARw/zh-cn_image_0000002821742595.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=52971F36FBE318D33CAD60101CC2B45BBA983289F7410FB770B612566DC723B8 "点击放大")

   * 进入开发者关怀界面，上传解锁申请文件后，页面会生成1个解锁凭据文件panic.unlock，请下载该文件到电脑，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/ZxNS5PfaSIa8auQ5i6QDUg/zh-cn_image_0000002793022650.png?HW-CC-KV=V1&HW-CC-Date=20261128T013706Z&HW-CC-Expire=31536000000&HW-CC-Sign=7305B8788B284A914DC154F1BF51E993D56711EF941A0A443AAEDDBDB4E1CA51 "点击放大")

3. 导入解锁凭据到设备并尝试开启开发者选项。

   把解锁凭据导入到设备中（与离线解锁申请文件同路径Download/SecurityGuardAssistant），再次尝试打开开发者选项。

4. 解锁成功。

   您点击"解锁"按钮后，弹出"解锁成功"提示，即可打开开发者选项。

## 常见问题

### 在线解锁如果一直失败，如何处理

在线解锁依赖设备的网络环境和AGC云的处理响应，可能存在失败的情况，如果多次尝试在线解锁失败，建议您稍后重试或者使用离线解锁的方式进行处理。

