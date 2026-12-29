# 开发者关怀

从HarmonyOS 6.1开始，支持开发者关怀功能。开发者关怀致力于为您提供安全友好的开发体验，解决您在设备调试过程中因系统安全保护机制而遇到的不便。例如：当您的设备多次出现系统异常重启后，出于安全考虑，系统将关闭并锁定开发者选项。若您的设备出现开发者选项开启失败的情况，可借助"开发者关怀"功能解决您的问题。

## 运行机制

考虑到您的设备可能处于不同的网络环境，我们提供了在线解锁与离线解锁2种方法，二者最大的区别在于您的设备是否能联网，以及解锁过程中是否需要您的协助。联网情况下，设备将自动上传解锁请求给AGC（AppGallery Connect，华为应用市场），并根据AGC下发的解锁凭据自动解锁设备的开发者选项；未联网情况下，上传解锁请求和下载解锁凭据将需要您的协助，具体如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/cbPL0U96Q8SrYeBMZHJn-g/zh-cn_image_0000002821742593.jpg?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E7BB1E1675B791BDC16AF1BA2BB7E554DB7AE148B78F25A5C9F9CD585D5ACBB "单击放大")

## 使用流程

本章节介绍解除开发者选项锁定的2种方法及其具体操作流程。

**开发者选项在线解锁**

* 使用在线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"取消"，打开WiFi或数据流量，设备联网后再次尝试打开开发者选项将触发设备进入自动解锁流程，5分钟内设备可自动解锁，届时再尝试打开开发者选项即可成功。

**开发者选项离线解锁**

* 使用离线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"离线解锁设备"，设备将生成离线解锁申请文件 。您将解锁申请文件导出到电脑，并访问AGC网站申请解锁，会拿到AGC网站生成的解锁凭据。最后，您把解锁凭据导入到设备中（与离线解锁申请文件同路径），再次进入"导出成功"弹窗界面，点击"解锁"按钮，即可打开开发者选项。

**图1**解锁操作流程示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/C02SVdwmTw-YWi0YwB0R7Q/zh-cn_image_0000002793022646.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=32F485B01D3B59137723495E0D5997D9A621D1346DD5E40EB9823055AD5DF8F6 "单击放大")

### 在线解锁

开启开发者选项失败，且您的设备具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 设备联网。

   点击"取消"按钮，打开设备WiFi或数据流量，确保设备可联网。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/h6zSnH-CS7-jVSXUI7nChA/zh-cn_image_0000002821822585.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=33E55FA75E27B412B96AB6AF35318199292D2D227BE709E6A0B61C2B6F8A7D4D "单击放大")

2. 触发在线解锁。

   您再次尝试打开开发者选项，触发在线自动解锁，在"开发者模式打开失败"弹窗界面点"取消"退出。

3. 解锁成功。

   由于网络和AGC云处理等原因，在线解锁可能存在一些延迟，您可每分钟尝试打开开发者选项，一般设备在触发在线解锁后5分钟内，可自动解锁。

### 离线解锁

开启开发者选项失败，且您的设备不具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 触发离线解锁，导出解锁申请文件到电脑。

   点击"离线解锁设备"按钮，触发离线解锁，在弹窗"导出成功"后，设备会在Download/SecurityGuardAssistant路径生成解锁申请文件panic.json，导出此文件到电脑。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/_PhH_49jRLC1cVUwlBVnWA/zh-cn_image_0000002792862678.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=107E1DAFBE0E6E7246835139088071321211CE27739884847055BAAEA8FE6F1E "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/N2XaxVn2TsyhlVBKzB7Ztw/zh-cn_image_0000002792862682.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ECEFE8663A4CEE65DC9724B5D66EF938311297DA22DB91F852FC2D845F76DC4 "单击放大")

2. 访问AGC网站，申请解锁凭据。

   在电脑端访问AGC网站【开发与服务】->【质量】->【开发者关怀】页面，上传解锁申请文件panic.json，获取解锁凭据文件。
   * AGC网址：[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject/461323198430420904/97458334310914890?extrainfo=)，登录您的华为开发者账户，进入后选择或者创建一个项目。
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前没有创建过项目，请点击【添加项目】，输入项目名称后点击【完成】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/DAY2GoUfSICO3P8YMG-McA/zh-cn_image_0000002793022644.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=05950FF01041188659BA55C393D59AA88DF8B5F972A00BBF3CC7927E01323948 "单击放大")

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/O-ayqGdvTNGOFOU0nQLb6w/zh-cn_image_0000002821822593.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0643B488A1F0DB53315D4139734CDDFAE6D5A02D6A6C3228377BDDEFED024F7 "单击放大")
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前创建过项目，选择已存在的项目即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/tgZJc2PGSp2y3VVTbHLiWg/zh-cn_image_0000002821822581.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=45DB35C473A0D32422B58B69D66B7E072A0D5E709E695D0335883E115519127A "单击放大")

     * 在【开发与服务-项目】页面，【质量】栏目下即可看到【开发者关怀】菜单，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/8CtbQrrSSA2EQiSa8Ibpeg/zh-cn_image_0000002821742595.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3237A3B47BAC8D9209EC6398E7C34EE7E37A4DD6CC16206D1DAC2808D088D26 "单击放大")

   * 进入开发者关怀界面，上传解锁申请文件后，页面会生成1个解锁凭据文件panic.unlock，请下载该文件到电脑，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/gCBOLYu3TEamHSe2xqnUIA/zh-cn_image_0000002793022650.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=9681A8B1C867881913882E3A6886B16E9C9B194384AFED1850215467A3C37A8D "单击放大")

3. 导入解锁凭据到设备并尝试开启开发者选项。

   把解锁凭据导入到设备中（与离线解锁申请文件同路径Download/SecurityGuardAssistant），再次尝试打开开发者选项。

4. 解锁成功。

   您点击"解锁"按钮后，弹出"解锁成功"提示，即可打开开发者选项。

## 常见问题

### 在线解锁如果一直失败，如何处理

在线解锁依赖设备的网络环境和AGC云的处理响应，可能存在失败的情况，如果多次尝试在线解锁失败，建议您稍后重试或者使用离线解锁的方式进行处理。

