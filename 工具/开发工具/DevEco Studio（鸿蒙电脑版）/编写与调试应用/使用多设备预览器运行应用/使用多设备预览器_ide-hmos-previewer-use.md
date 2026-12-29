# 使用多设备预览器

## 前提条件

* 在2in1设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在多设备预览器上运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 快速启动

1. 点击鸿蒙电脑DevEco Studio顶部的设备选择框，选择**多设备预览器** 中的设备类型，支持单选或者多选，点击运行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/k2eryrDST9a9Gmso_FYgnA/zh-cn_image_0000002810166968.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C97B4BE47442E2B0DC199C43AE3E30A87DAD45327E9CDB2BB9B7A128D9098F1)或调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/q-rZrwXOS7-u5-JhXYDR4A/zh-cn_image_0000002838366881.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=272D5B43459D476AFEC9BDB49C2581678D3B2EBA71FE2659CE57AB45D3CD9E79)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/m8-RlXazQQacKhRxBsRQVA/zh-cn_image_0000002838366883.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E07180C2C7A06356F6008FBAAEF07656F0066169F91A41CF989F86CE25D3F8A7)
2. 等待项目编译安装完成后，拉起多设备预览器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/W_agKlSsTsCzb_jSH6VGYg/zh-cn_image_0000002838446905.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDEAB0DBAE9C6BF5CF666FCF7AF3F94FE7CCD9464540373DA7F30D7E742465CA)

3. 点击设备栏中的设备图标可以切换设备，滚动鼠标滚轮或使用左右箭头可以在设备过多时进行翻页。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/drPRBmrQSWe0JkjrZysXww/zh-cn_image_0000002810166970.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9210EC7E24D123FCB494C8F19D329B5F924ABC85104F0CC58EB2D5AEDD8681FB)按钮可以查看所有设备详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/czcKWyQAQZWYaU3nBXimSA/zh-cn_image_0000002810166972.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E4E64C6FE5B287B86B98FF16DFA927E5ACFEA12F4018C3D265C14377B3BDB4B)
4. 多设备预览器窗口下方为设备操作按键，具体如下。

   |按键|功能描述|
   |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
   |返回![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/bTFmr-auSSGxU-mH2_qOmA/zh-cn_image_0000002838366887.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B191723EA75C740F9B8156A74D77BB4F1F1923AF678D305790E485963175847)|将应用返回至上一页面，直至返回到首页。|
   |截屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/41quujAhSaS4VGWagKtGFw/zh-cn_image_0000002810326948.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=028F385E154A888F0CFB3382E129236551BF7F1A6ECE6FE366339133EF762204)|对拉起的应用进行截图，截屏尺寸与当前选择的设备分辨率一致。|
   |折叠展开![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/CqWoKzdKT6yNmji1UscXOQ/zh-cn_image_0000002838446897.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=62D42194779283FB6C202B70D34FCB8EEFFF6F57B1947F7A943A19B6A2791926)|仅支持折叠设备，切换设备形态至折叠/展开态。|
   |预览模式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/BjIHhfPTSOWmQwLkf4SpvA/zh-cn_image_0000002810326962.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB59F3117DBC183A744107F1C779C3D5A6B705A5B05F14B0653D71C52883AEC8)|切换至预览态，用于实时[查看应用组件树](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector)。|

5. 支持使用鼠标操控屏幕、使用键盘输入等，具体参考下文介绍。

## 操控屏幕

当多设备预览器运行时，支持使用鼠标来模拟手指和设备屏幕进行交互。

|常用操作|描述|
|:-----|:------------------------------|
|点击|将鼠标放置屏幕上方，按住鼠标左键，然后释放。|
|长按|指向屏幕上的一个项目，按下鼠标左键，保持一段时间，然后释放。|
|滑动|将鼠标放置屏幕上方，按住鼠标左键，在屏幕上轻扫，然后释放。|
|拖拽|将鼠标放置屏幕中的项目上方，按住鼠标左键，移动项目，然后释放。|
|物理键盘输入|点击输入框，使用2in1设备的物理键盘进行输入。|

## 使用工具栏

工具栏上集成了多设备预览器的各种调试工具和控制选项，以下对各个按键功能作简要说明。

|按键|功能描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------|
|更多![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/_tqWm5Z-SjCuI8kPXpb8Ww/zh-cn_image_0000002810166978.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BEE0F3B128876A95D3DEF69F88ED22CA98CF813E1FDE35EC7388F2B7E8116F4 "单击放大")|展开更多选项，如报告、设置。|
|报告![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/yv2yVdQUT8mWPqujtym9ow/zh-cn_image_0000002810326954.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B8148BD6A4429B8CBA6E6363994825B200B5A36B43D233D494DAF7C4271DBCA "单击放大")|打开Bug报告界面，保存或上传Bug日志信息。|
|设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/j_sbKnG3SnSk01NoOe2WAw/zh-cn_image_0000002838366897.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=564A1131504E6A5CFEDCDFD93E601C677FBEE7629E98C4EDA64844F164773DB7 "单击放大")|设置语言和截屏保存路径。|
|置顶![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/whQS0RHaStavKEeqQufRjQ/zh-cn_image_0000002838366885.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C35578E6AD6AC8315901A4A69820B3EFD74D5907BEE675C41871FE944CCFD578 "单击放大")|打开或关闭置顶功能，打开时使多设备预览器窗口始终保持在最上层，不会被其他窗口遮挡。|

当多设备预览器运行出现错误时，可以向我们提交错误信息。打开工具栏的**Bug报告**界面：

* 界面左侧展示了Bug出现时的设备截屏。
* 右侧可以输入再现步骤和上下文信息，勾选是否包含日志或截图。
* 点击**保存** 可以将Bug的相关信息保存至本地。点击**发送**可以在线提单，提交时，请在附件里上传保存的Bug信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/pmbXxZw-QrOxih0aWPzQBA/zh-cn_image_0000002838446893.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E48685E59EC257747CDD447D9BF7B82BDF7786A6BA3CC39FC57827DA1E7F3EB5)

## 移动和缩放多设备预览器

* 移动多设备预览器 开发者可以使用鼠标拖动多设备预览器到屏幕的指定位置。

* 缩放多设备预览器 如需改变多设备预览器大小，将鼠标悬停到预览器四角的任意一处，当鼠标变成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/vcoxc6BASd-hYLeJc-utJA/zh-cn_image_0000002810326958.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=03F9630E9A4A67F04C2D2483045677CFB91CA23241C1183F383654A2FE2CB3D4)，按住鼠标左键并移动即可缩放多设备预览器。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/1fD7SWBxTwK8SUI5pRZdPg/zh-cn_image_0000002838446911.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9440FA8A9ABCE77273F0E98784A0412F9E0AC618B08A4D5CEE73FD338FF19427 "单击放大")

## 自定义设备

除了使用多设备预览器预置的设备之外，也支持自定义设备，具体操作步骤如下。

1. 点击设备选择框，选择**添加自定义预览器** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/M8pGSHeATOmcntsaGhetgg/zh-cn_image_0000002810166982.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=77E148451B0BAE018B32594911A2B5B8D2D8E9CA75B29F8D435A0957DD1CAB67)
2. 设置设备名称，选择设备类型。如果是Phone类型，还支持选择设备子类型。

   |**设备子类型**|**说明**|
   |:---------|:-----|
   |Phone|直板机|
   |Foldable|双折叠|
   |WideFold|阔折叠|
   |TripleFold|三折叠|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/axBVUkvVSpWrusL6qVKCRg/zh-cn_image_0000002810326968.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C691FFD284FABCEDEC7BF2186A9A46EC7AF97B331E280C6E43F8964856E2A38E "单击放大")
3. 设置屏幕尺寸。如果选择预置的机型配置，会自动填充各块屏幕的分辨率和DPI。也可选择**Custom** 手动输入各块屏幕的分辨率和DPI，点击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/wLkz400YTua1HGug7GY00Q/zh-cn_image_0000002810326956.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=62ABC3BB5331F841F07601BE17748FD94E0F04F03BBFD83B58F80BBB6CEAD16E)
4. 新创建的预览器会显示在设备列表中。如需删除，可点击删除按钮，即可删除该自定义设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/IScPesswT7eSp-HhbnXMDg/zh-cn_image_0000002838446895.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AACCDD13BE75F4758BA5815E1BB0695A3902561D6E23344C79537A2E5D6A4E3 "单击放大")

