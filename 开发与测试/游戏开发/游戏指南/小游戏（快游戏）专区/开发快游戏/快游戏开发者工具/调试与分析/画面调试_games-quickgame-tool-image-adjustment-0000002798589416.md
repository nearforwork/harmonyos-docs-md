# 画面调试

## 前提条件

* 已[获取APP ID](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-enable-account-kit-0000002317894820#section1148753814717)。
* 准备HarmonyOS 5.0及以上版本的手机设备，同时要求：
  * 设备上已安装最新版本的小游戏客户端，并使用已实名认证的华为账号登录小游戏。
  * 设备已成功连接电脑，具体操作可参考[华为手机连接电脑](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-developer-mode-0000002351904357)。

## 调试步骤

> 说明
>
> 若运行/调试出现问题，您可以通过工具的本地日志进行定位，工具日志的具体位置请参见[如何查看工具详细的报错日志](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-faq-developer-tool-0000002425133930#section134141449185220)。

1. 打开快游戏开发者工具，与登录小游戏相同的华为账号登录快游戏开发者工具。 说明
   >
   > 登录工具的华为账号需和连接设备上的华为账号保持一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/2XA0ggIQRum0YiYwrGaEvQ/zh-cn_image_0000002827197333.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=2563640B61F8D1B1C994F48996196CC031AAAABEA003D07A4482D5E4EF4ABBF0)
2. 在工具向导界面点击"打开项目"，打开本地快游戏项目文件夹，并填写快游戏**APP ID** ，点击"确定"。 说明
   >
   > 项目路径中不允许包含中文字符。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Sz4HASSrSyqa-iVBFAucBA/zh-cn_image_0000002827037395.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F32CA46D01F84EFF3F3CBAB4BF0A1E9256BDBB5677CB1259731043D80D9A5E7F)
3. 若项目没有签名文件，在工具菜单栏选择"工具 > 生成证书"，生成证书文件的具体步骤请参见[生成签名证书](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-tool-sign-0000002351893601)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/x6u9NZsuR_2clGFWCJHWAQ/zh-cn_image_0000002798757416.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D719E90B5693C0D34460030A9BB432EF7C88767260DBA76A9917964903280BCF)
4. 确保手机已成功连接后，打开运行选项菜单。 您可以选择游戏运行场景为"快游戏"、"直玩大卡"或"直玩流"，点击"开始运行"按照默认的场景宽高运行。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/4LSv36GaTQ6ioDmrNK8hog/zh-cn_image_0000002798597486.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D997BDD497827AD564C9CB515E6C78B20A9D5A4C8A8969916C4537909B81D65B)

   您也可以点击"编辑配置"编辑快游戏运行参数，按照自己需要的场景运行游戏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/tyuRCs18QJC_oZswmrh7Og/zh-cn_image_0000002827197335.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A6C4EFB1775DFB87E6A84EDB6F1D8AE5004263032E280C2290126673142C68C)

   |参数|说明|
   |:--------------|:--------------------------------------------------------------------------------------------------|
   |gameWidthScale|游戏窗口宽度缩放比例，基于默认值进行百分比调整，取值范围（0,1]，保留小数点后两位小数，未设置或设置无效值时将使用默认值，默认值为1。|
   |gameHeightScale|游戏窗口高度缩放比例，基于默认值进行百分比调整，取值范围（0,1]，保留小数点后两位小数，未设置或设置无效值时将使用默认值，默认值为1。|
   |gameRunMode|游戏运行模式，会实时拼接到Applinking中。取值说明如下： * normal：普通运行模式。 * revisit：复访模式。 * userAcquire：获客模式。 默认值为"normal"。|
   |自定义参数|游戏的自定义参数，会实时拼接到Applinking中。|

## 运行效果及调试方法

### 快游戏

**运行效果**

设置游戏启动场景为"快游戏"时，运行后游戏将显示为全屏游戏。

**调试方法**

通过按钮调整游戏画面的宽高比，检查不同屏幕尺寸下的运行效果。

### 直玩大卡

**运行效果**

设置游戏启动场景为"直玩大卡"时，运行后游戏将显示为设置的宽高。

**调试方法**

* 通过按钮调整游戏画面的宽高比，检查不同屏幕尺寸下的运行效果。
* 检查戳破蒙层前后弹窗屏蔽校验情况。
* 设置启动参数中gameRunMode为userAcquire获客模式，检查是否先显示核心关卡，并在核心关卡体验完成后再进入正式游戏。
* 检查游戏加载完成后，视频或图片封面遮盖是否去除，露出游戏内容。

### 直玩流

**运行效果**

设置游戏启动场景为"直玩流"时，运行后游戏将显示为全屏直玩界面。

**调试方法**

* 通过按钮调整游戏画面的宽高比，检查不同屏幕尺寸下的运行效果。
* 检查戳破蒙层前后弹窗屏蔽校验情况。
* 设置启动参数中gameRunMode为userAcquire获客模式，检查是否先显示核心关卡，并在核心关卡体验完成后再进入正式游戏。
* 检查游戏加载完成后，视频或图片封面遮盖是否去除，露出游戏内容。

