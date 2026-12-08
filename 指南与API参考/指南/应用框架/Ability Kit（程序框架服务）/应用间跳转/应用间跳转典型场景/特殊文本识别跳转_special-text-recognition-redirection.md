# 特殊文本识别跳转

## 概述

特殊文本识别，是指自动检测文本内容中具备特定格式或语义的信息（如链接、日期、电话号码等），并将其赋予交互功能，实现一键跳转或快捷操作。这一能力让用户在阅读、聊天、办公等场景下，无需复制粘贴即可高效完成访问网页、添加日程、拨打电话等任务。

以社交应用场景为例，当用户在聊天过程中收到包含特殊文本的消息时，系统会自动识别这些内容并渲染为可点击的链接。用户点击后，即可快速完成如打开网页、跳转应用详情、拨打电话、写邮件等操作，极大提升了用户体验和操作效率。

本文主要是为了帮助开发者了解在社交应用中，如何识别出一段文字中的特殊文本，并将其标记为链接的格式，赋予其交互能力。常见的特殊文本类型包括：

* HTTP/HTTPS链接：点击后直接在系统浏览器中打开网址。
* App Linking链接：点击后，如目标应用已安装则直达详情页；未安装可跳转Web页面或应用市场。
* 日期：点击后，可发起新建日程操作。
* 电话号码：点击后，可选择拨打、发短信或保存联系人。
* 地址：点击后，可拉起已安装的地图应用导航。
* 邮箱：点击后，拉起邮件应用编写邮件。

用户点击这些特殊文本后，系统自动弹出操作面板，根据具体类别执行对应动作。

## 典型场景

以社交应用中好友之间相互发送聊天信息为例，这些信息中可能会包含标准HTTP/HTTPS链接、App Linking链接、日期、电话号码、地址、邮箱等。这些特殊的文本，通常会被识别为可点击的链接格式。

用户点击这些经过系统底层处理过的文本后，会拉起相应的操作菜单，点击操作菜单中的可选项后，则会进行相应的跳转处理。各种链接点击后效果如下图所示。

|类型|标准HTTP/HTTPS链接|App Linking链接|日期|
|:--|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/wCribFlWTm-uI7l8wuSY1A/zh-cn_image_0000002801306180.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=499917F14EF481CF097A83FF275EEA1D46FE9BAA3CAB30F08621929BAB779448)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/4XYF4l7CQKGnb-GcfRPgZw/zh-cn_image_0000002801146236.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=643CE016DA8AA44DB23BA74CB7A4784C3A08C6E43E1DCBF8535058798711052C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/u63UyN5KQHGFTJVB-ZrDsA/zh-cn_image_0000002829706093.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=95FD7B3E04CC93D02321EDBEC112784DD7F6DD0E7781B01802B028482B73813D)|
|类型|电话号码|地址|邮箱|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/kmWDp_1_Tte_CAX-8safCg/zh-cn_image_0000002829746037.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E252F465A85089DDDFB2B589B5A69A3B083D9A714431C00DF0FBE7DB75F1286)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/uOGQhKyhQVCOfojB88cBfA/zh-cn_image_0000002801306182.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84BC4D85ACF19D84EF5E0922D82706EF68695D5A3E0967FF9429543859BBFB0)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/gSJWS8XqThenhNub1gytfg/zh-cn_image_0000002801146238.gif?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CFA479C663A472CAFF1C865981E98079920495DD781E3FA627B64BB3CA05115)|

> 说明
>
> 本文中所有电话号码均为示例用途，非真实可用号码。

## 实现原理

### 关键技术

Text组件提供了[enableDataDetector](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#enabledatadetector11)属性，通过将该属性设置为true，即可进行文本特殊实体识别。一段文字中若包含标准HTTP/HTTPS链接、App Linking链接、日期、电话号码、地址、邮箱等，则这些特殊文本会被自动识别为可点击的链接格式。手势点击和鼠标右键点击实体，会根据实体类型弹出对应的实体操作菜单，鼠标左键点击实体会直接响应菜单的第一个选项。

常用的文本与输入组件是否支持设置[enableDataDetector](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#enabledatadetector11)属性如下表所示。

|组件|是否支持enableDataDetector属性|
|:---------|:-----------------------|
|Text|是|
|TextArea|否|
|TextInput|否|
|RichEditor|是|
|RichText|否|

### 开发流程

1. 自定义带头像和文本信息的组件。

   封装如TextLink组件，参数包含头像资源（img）和文本内容（text）。

   ```TypeScript
   @Component
   export default struct TextLink {
     @State enableDataDetector: boolean = true;
     public img: string | PixelMap | Resource = $r('app.media.Public_avatar');
     public text: ResourceStr = '';

     // ...
   }
   ```

2. 组件样式设置。

   为头像、文本等元素分配合适UI样式，提升聊天或内容流的展示效果。

   ```TypeScript
   Row() {
     Image(this.img)
       .width(36)
       .height(36)
     Row() {
       Text(this.text)
         .enableDataDetector(this.enableDataDetector)
     }
     .borderRadius({
       topLeft: 2,
       topRight: 16,
       bottomLeft: 16,
       bottomRight: 16
     })
     .margin({ left: 8 })
     .padding({
       left: 12,
       right: 12,
       top: 12,
       bottom: 12
     })
     .backgroundColor(Color.White)
     .constraintSize({ maxWidth: 300 })
     .width('100%')
   }
   .alignItems(VerticalAlign.Top)
   .margin({
     left: 16,
     right: 16,
     bottom: 12
   })
   .width('100%')
   ```

   实现效果如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/iVFV0n5nQOazj3KOTAW4xA/zh-cn_image_0000002829706095.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A2B7D301F47702DDAF92AC2DEE58DD8F5394ADFD58B5BF1FF2E06C5FD4592A9)
3. 启用特殊文本识别。

   在Text组件上启用[enableDataDetector](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-text#enabledatadetector11)属性，即可实现对一段文字中的链接、日期、电话号码、地址、邮箱等特殊文本进行自动识别并标记。

   ```TypeScript
   Text(this.text)
     .enableDataDetector(this.enableDataDetector)
   ```

4. 识别效果验证。

   分别传入包含标准HTTP/HTTPS链接、App Linking链接、日期、电话号码、地址、邮箱等文字内容到TextLink组件中，均以可交互形式显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/VOcaC2b5ReK0Pk-QQQtbSw/zh-cn_image_0000002829746039.png?HW-CC-KV=V1&HW-CC-Date=20261208T060759Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8B1A0ECCD105E702370B72F5EA5646CC69507B0BE1A714629BF10BB7E13AF94)

## 示例代码

* [基于enableDataDetector属性实现特殊文本识别的能力](https://gitcode.com/harmonyos_samples/CommonLinksSkip)

