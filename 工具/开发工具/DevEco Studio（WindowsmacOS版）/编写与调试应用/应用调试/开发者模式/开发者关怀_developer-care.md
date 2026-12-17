# 开发者关怀

从HarmonyOS 6.1开始，支持开发者关怀功能。开发者关怀致力于为您提供安全友好的开发体验，解决您在设备调试过程中因系统安全保护机制而遇到的不便。例如：当您的设备多次出现系统异常重启后，出于安全考虑，系统将关闭并锁定开发者选项。若您的设备出现开发者选项开启失败的情况，可借助"开发者关怀"功能解决您的问题。

## 运行机制

考虑到您的设备可能处于不同的网络环境，我们提供了在线解锁与离线解锁2种方法，二者最大的区别在于您的设备是否能联网，以及解锁过程中是否需要您的协助。联网情况下，设备将自动上传解锁请求给AGC（AppGallery Connect，华为应用市场），并根据AGC下发的解锁凭据自动解锁设备的开发者选项；未联网情况下，上传解锁请求和下载解锁凭据将需要您的协助，具体如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/U8ijz3R5RT2N4l80EP05Pg/zh-cn_image_0000002821742593.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E331EBEB72997F034E16205C9DA49C1BBE918CDF8C2E04B9704C75764F8B61A "单击放大")

## 使用流程

本章节介绍解除开发者选项锁定的2种方法及其具体操作流程。

**开发者选项在线解锁**

* 使用在线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"取消"，打开WiFi或数据流量，设备联网后再次尝试打开开发者选项将触发设备进入自动解锁流程，5分钟内设备可自动解锁，届时再尝试打开开发者选项即可成功。

**开发者选项离线解锁**

* 使用离线解锁功能，您可以在出现"开发者模式打开失败"弹窗情况时，点击"离线解锁设备"，设备将生成离线解锁申请文件 。您将解锁申请文件导出到电脑，并访问AGC网站申请解锁，会拿到AGC网站生成的解锁凭据。最后，您把解锁凭据导入到设备中（与离线解锁申请文件同路径），再次进入"导出成功"弹窗界面，点击"解锁"按钮，即可打开开发者选项。

**图1**解锁操作流程示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/n3WwzSvkQTu8TMGDAwOhyQ/zh-cn_image_0000002793022646.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=B378F3C89934623585EA87741511B686E0CCB07ED34218B3B899466FCB2C6783 "单击放大")

### 在线解锁

开启开发者选项失败，且您的设备具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 设备联网。

   点击"取消"按钮，打开设备WiFi或数据流量，确保设备可联网。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/6R3npIAYRTecqslLG6tTqg/zh-cn_image_0000002821822585.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=265393A8B8409B2311CD617FEC9862973A2BE20CDF2DC5DBD546DA866BB5C606 "单击放大")

2. 触发在线解锁。

   您再次尝试打开开发者选项，触发在线自动解锁，在"开发者模式打开失败"弹窗界面点"取消"退出。

3. 解锁成功。

   由于网络和AGC云处理等原因，在线解锁可能存在一些延迟，您可每分钟尝试打开开发者选项，一般设备在触发在线解锁后5分钟内，可自动解锁。

### 离线解锁

开启开发者选项失败，且您的设备不具备联网条件。

您尝试打开开发者选项，设备弹窗提示"开发者模式打开失败"。

1. 触发离线解锁，导出解锁申请文件到电脑。

   点击"离线解锁设备"按钮，触发离线解锁，在弹窗"导出成功"后，设备会在Download/SecurityGuardAssistant路径生成解锁申请文件panic.json，导出此文件到电脑。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/5pjUHLdsRfy6Hix06q9CQw/zh-cn_image_0000002792862678.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDFEDD1AD033402036EB82985C2A99538BD8141BEAF5FE89758FE071BE2574AC "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/yJKgVatzSbiEdnV5RVFnEg/zh-cn_image_0000002792862682.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=0142EAA37F7EE6399B58A5B11FB76663C1961E74B987FF0C80808F299CAA8888 "单击放大")

2. 访问AGC网站，申请解锁凭据。

   在电脑端访问AGC网站【开发与服务】->【质量】->【开发者关怀】页面，上传解锁申请文件panic.json，获取解锁凭据文件。
   * AGC网址：[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject/461323198430420904/97458334310914890?extrainfo=)，登录您的华为开发者账户，进入后选择或者创建一个项目。
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前没有创建过项目，请点击【添加项目】，输入项目名称后点击【完成】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/kgirKAJjTyGCn0ihLxzMtQ/zh-cn_image_0000002793022644.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E9369982120F78081B969E573FC431AE2AC89C4062112C1F5B97D003F8ED557 "单击放大")

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/LR9NeFWETzOAkQntHcDWUg/zh-cn_image_0000002821822593.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=637AAD9E5772C731A7FFD893F85BC3BD04C96521D01DB290A621899664F01F0E "单击放大")
     * 登录AGC网站后，选择【开发与服务】页面，如果您之前创建过项目，选择已存在的项目即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/0P2xi7o2RXi1cRwMNPFGJw/zh-cn_image_0000002821822581.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=C25AF8FD6175936C2C2440E122FCAD5FAD35F8AEF910C0F9DF4894959C7D9E0B "单击放大")

     * 在【开发与服务-项目】页面，【质量】栏目下即可看到【开发者关怀】菜单，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Bl4LAlXLQfqXyBjrb_T0Gg/zh-cn_image_0000002821742595.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=23A2C533A522B4F634E71A075D6EF2B7115C9EF6F1775AED489FBDE22F257721 "单击放大")

   * 进入开发者关怀界面，上传解锁申请文件后，页面会生成1个解锁凭据文件panic.unlock，请下载该文件到电脑，具体如下图所示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/yEmcUwRfQby2rSh05l0oKQ/zh-cn_image_0000002793022650.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=D24B868A844ADF22B847F86AF2583D6B0E8C78537D444BD88BF2F2EB7DA1DDFD "单击放大")

3. 导入解锁凭据到设备并尝试开启开发者选项。

   把解锁凭据导入到设备中（与离线解锁申请文件同路径Download/SecurityGuardAssistant），再次尝试打开开发者选项。

4. 解锁成功。

   您点击"解锁"按钮后，弹出"解锁成功"提示，即可打开开发者选项。

## 常见问题

### 在线解锁如果一直失败，如何处理

在线解锁依赖设备的网络环境和AGC云的处理响应，可能存在失败的情况，如果多次尝试在线解锁失败，建议您稍后重试或者使用离线解锁的方式进行处理。

