# 三方应用如何添加到控制中心中

## 问题现象

开发者希望安装完成后的应用能够自动添加到用户手机的控制中心内，实现用户快速打开应用，提高用户使用体验。

## 背景知识

* 控制中心：手机在亮屏情况，在摄像头右侧从屏幕顶侧向下滑动，可以打开控制中心。系统将用户高频使用的设置功能集成到控制中心中，如"声音模式"、"手电筒"、"旋转锁定"、"移动数据"等等。
* 智慧生活：华为IoT智能设备统一管理应用平台，可以发现、连接和管理华为8+N智能产品，实现智能设备之间的互联互通，打造专属的智慧场景。

## 解决方案

控制中心提供了编辑功能，可以将智慧生活的自定义场景添加到控制中心内。所以如果应用希望添加到控制中心，可以自己实现配置引导，让用户自己实现控制中心的定制，最终将应用添加到控制中心。具体步骤如下：

* **步骤一** ：打开"智慧生活"App，选择下方的"场景"页签。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/wk6RS3xaTm23UbnL2dBhNQ/zh-cn_image_0000002633969786.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7AFFED40B1EDBDE86E0C8B6089D3B5F5F951B7A4BFB6D0D878D81AE3CFD55310 "点击放大")
* **步骤二** ：点击场景上方的"+"号创建场景。
  * 条件支持"语音控制"、"手动点击"、"指定位置"等等，我们这里选择"手动点击"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/qM1joS_aR6GGyKvxh-OjZA/zh-cn_image_0000002664169127.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=292672E2D1C2CC69B5CE9DD77F402C5B26C664891E953B4F95A65CB1AF6745C9 "点击放大")

  * "添加任务"选择"应用服务"，然后选择"控制应用"-"打开应用"选择手机上已经安装的应用。这里我们选择"计算器"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/PC-tK31lRoWpYTokYrYugw/zh-cn_image_0000002664169203.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF8C6A56C825AE4022CB74DA3FCD0DAE0E8000741571614B66EBE7D8A4DBCD9 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/-TKds-ngS5OydQk5yAXOTg/zh-cn_image_0000002633810146.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D06D8FEF157B7B2BD34211D0E2057A43C03B5F5CA12416806F8F3B320DC503A "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/6ydAHI59T5CXsgd820wmKg/zh-cn_image_0000002664289281.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AF92F93A80AEC525D369EE41C7536D555F2FF89D3D82F2516CCD20578D8FCA8 "点击放大")

  * 点击右上方"√"完成场景创建。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/LsdQuzVbQGe_-AFDVjxvlw/zh-cn_image_0000002633810246.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF6C022B647DBD0F6EBE7C1F6BD3A99A72BF7ECD60425FCF9778A90D4656ACE "点击放大")

* **步骤三** ：打开控制中心，点击左上方编辑按钮，然后在页面最下方点击"+"号，添加上面创建的"计算器"场景。点击右上方"√"完成控制中心编辑。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/TZJ_Tt8ySQOi4RAKHrbVhw/zh-cn_image_0000002633970336.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA42E82569D9760FB7DFC1CA461DB10DCCC0722838B7BD19D4C7C75B4C20EEA4 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/S1pTgc-0R8Ol7HDxBmYI5Q/zh-cn_image_0000002664169477.png?HW-CC-KV=V1&HW-CC-Date=20261216T093736Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E706987C74B1C22975471E90F8B9D6B3DDD27B14FEAB98C288C29AF2CC71822 "点击放大")

## 常见FAQ

Q：为什么控制中心打开应用后不会自动收起，系统的视频应用打开后却可以收起？

A：当前该能力因安全问题不对三方应用开放，开放后可能会导致恶意应用持续调用接口关闭控制中心，影响用户使用。

## 总结

开发者可以在应用内通过上述步骤引导用户在控制中心添加，这种由用户来主动添加的方式既可以实现应用添加的灵活性，又可以保障控制中心的纯净。

