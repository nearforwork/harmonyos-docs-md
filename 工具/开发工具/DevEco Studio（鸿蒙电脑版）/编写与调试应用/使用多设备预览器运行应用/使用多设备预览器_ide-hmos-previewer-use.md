# 使用多设备预览器

## 前提条件

* 在2in1设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在多设备预览器上运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 快速启动

1. 点击鸿蒙电脑DevEco Studio顶部的设备选择框，选择**多设备预览器** 中的设备类型，支持单选或者多选，点击运行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/vfdL0qzCQUOVp62r3ti1Bw/zh-cn_image_0000002810166968.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BC8F293FD40DFBC905278B60022B425776AD13A0915F7770A327E817A847858)或调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/Bxx9-J68T9uGFPSNou1low/zh-cn_image_0000002838366881.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE8BCD91D5508CC8710964979846C569E71C7DBD6EAA8E4AA6B107859E5ABD21)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/DIr9XkncQred_ZviCy6iww/zh-cn_image_0000002838366883.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A8CC968234FA380A69FFF4C93AA220790B344CF512D33B10D072E1772EB2E6C)
2. 等待项目编译安装完成后，拉起多设备预览器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/PwRAedniTfGcmECo-dqMBA/zh-cn_image_0000002838446905.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CB30B3630238443E49BFB31E180CF6587BEA17650F44FCF1383F990C55EFCA0)

3. 点击设备栏中的设备图标可以切换设备，滚动鼠标滚轮或使用左右箭头可以在设备过多时进行翻页。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/X7HsEyOkQSu4-g5ibqHtTw/zh-cn_image_0000002810166970.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=886D465138356AD4912E7068BFEDCF17E2594B5702B818A8D3EA11B3B3663465)按钮可以查看所有设备详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/5vLTSyRYTymysDG7p19JLw/zh-cn_image_0000002810166972.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E209DFD73ED3B784710F8EF6C637E50B993F6C28F2FB5A7C592933CE478E4EE7)
4. 多设备预览器窗口下方为设备操作按键，具体如下。

   |按键|功能描述|
   |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
   |返回![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/9-RqxShXTHiGOW_9KHDaaQ/zh-cn_image_0000002838366887.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36F644B64D927A1A608DED7FDCEB7CC8CBBB651343C16E6010FADCA79F3FC41)|将应用返回至上一页面，直至返回到首页。|
   |截屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/tm8XhbbjQmWtDVoBRwhB3Q/zh-cn_image_0000002810326948.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7718CF9A54F6AC0133925DCB938BADF028F5E4CDFF030E9BE0A2FB78942C4442)|对拉起的应用进行截图，截屏尺寸与当前选择的设备分辨率一致。|
   |折叠展开![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/CQKzs6v0R-GI5wVZgRUfcA/zh-cn_image_0000002838446897.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EB8CF1838C12C88C10D2406643C7532A65236957E5FC3AFBCBA69EE5AD29FBA)|仅支持折叠设备，切换设备形态至折叠/展开态。|
   |预览模式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/LrEx85iBS229Q8T6Ogwexg/zh-cn_image_0000002810326962.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=215B2D6C31B2A2D9B2428FA721CCC4E424CA6F0A51157B167BA42F1842920EB0)|切换至预览态，用于实时[查看应用组件树](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector)。|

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
|更多![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/7OKFlw3OThm2Ro6Xxfamlw/zh-cn_image_0000002810166978.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=974F7D26CB0C4E95A0E55E457D0AC0D1D37F629B49ADC14F5C955EEB95C23081 "单击放大")|展开更多选项，如报告、设置。|
|报告![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/UpEyqBLTSmO4znlv15vG9g/zh-cn_image_0000002810326954.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C24D28EE190095EBC1F6ECB56AD261759BF1391C48BF43E758A4B1BBA9475E3 "单击放大")|打开Bug报告界面，保存或上传Bug日志信息。|
|设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/qiunu-4QSIWhZWkGbIz5Yg/zh-cn_image_0000002838366897.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=99429EF9A9C4A2E53B2A853990657FBE28762A11BA1C3CD75DA5CD2088891F2B "单击放大")|设置语言和截屏保存路径。|
|置顶![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/6cr-UDapSKOxu6jkvNFvWg/zh-cn_image_0000002838366885.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E67D8F67A58C04CC7C1B7DDBF9FD0C40F82F4CEED6BAE54DF0AF4847C5202806 "单击放大")|打开或关闭置顶功能，打开时使多设备预览器窗口始终保持在最上层，不会被其他窗口遮挡。|

当多设备预览器运行出现错误时，可以向我们提交错误信息。打开工具栏的**Bug报告**界面：

* 界面左侧展示了Bug出现时的设备截屏。
* 右侧可以输入再现步骤和上下文信息，勾选是否包含日志或截图。
* 点击**保存** 可以将Bug的相关信息保存至本地。点击**发送**可以在线提单，提交时，请在附件里上传保存的Bug信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ag5keFs3Svm17XH-3WQFwA/zh-cn_image_0000002838446893.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B3970160BE4204100F9980F306A1D22F483D2DE334EFB285E49DA1F40B4CEF3)

## 移动和缩放多设备预览器

* 移动多设备预览器 开发者可以使用鼠标拖动多设备预览器到屏幕的指定位置。

* 缩放多设备预览器 如需改变多设备预览器大小，将鼠标悬停到预览器四角的任意一处，当鼠标变成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/D5rNev6NTEeOXIiDTH2_vg/zh-cn_image_0000002810326958.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C51434A8A1FC74B735BB55220BAA5A7A85101942265864A03789481D32C8D071)，按住鼠标左键并移动即可缩放多设备预览器。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/lh143X0HSJCRE2AGCe6Mwg/zh-cn_image_0000002838446911.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C04FF45D950CA03A9AF91930215165DF9978CFD37417A16A972A39E757FB199 "单击放大")

## 自定义设备

除了使用多设备预览器预置的设备之外，也支持自定义设备，具体操作步骤如下。

1. 点击设备选择框，选择**添加自定义预览器** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/vcGmKQnJQGi5h3hNOt9y7w/zh-cn_image_0000002810166982.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3362677AE7269DB7D1BED475714C9C81F56635C45A66D81244752256CBAC9A9)
2. 设置设备名称，选择设备类型。如果是Phone类型，还支持选择设备子类型。

   |**设备子类型**|**说明**|
   |:---------|:-----|
   |Phone|直板机|
   |Foldable|双折叠|
   |WideFold|阔折叠|
   |TripleFold|三折叠|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/cStwxql9QhGnusbNomUnWA/zh-cn_image_0000002810326968.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B907ECD6DEF11887B85E68D5BEBA7A1A230E42566034593732DBA22030CB985 "单击放大")
3. 设置屏幕尺寸。如果选择预置的机型配置，会自动填充各块屏幕的分辨率和DPI。也可选择**Custom** 手动输入各块屏幕的分辨率和DPI，点击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/uQ8tRLZyRIyqt8iUe8iSfw/zh-cn_image_0000002810326956.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D2CABD394E002D7AE2F5655F7864970A53C0C3C777517625D49325D8E2460DE)
4. 新创建的预览器会显示在设备列表中。如需删除，可点击删除按钮，即可删除该自定义设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/mv_PxOLWSQmJDjgAYGrrVg/zh-cn_image_0000002838446895.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=31F7C4AEF2A4056FADEB1C40D1CF29590081FC4D94C7A25A39DBB43FB2657408 "单击放大")

