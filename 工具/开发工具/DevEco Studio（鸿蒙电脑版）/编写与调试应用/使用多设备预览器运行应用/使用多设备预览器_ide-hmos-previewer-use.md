# 使用多设备预览器

## 前提条件

* 在2in1设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在多设备预览器上运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 快速启动

1. 点击鸿蒙电脑DevEco Studio顶部的设备选择框，选择**多设备预览器** 中的设备类型，支持单选或者多选，点击运行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/QaxHq9UnRvaCZYR5hFo76Q/zh-cn_image_0000002810166968.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F7667D435456D686D79C07A67C07764E2C232195DCB9C4B243B595CF74AEE39)或调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ZX-tlVGESbyP9RBXvCfc7w/zh-cn_image_0000002838366881.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F23920FBA215E4A169EB179015C532EDD3EDB7C5CBFE2867F816C2325F12035)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/vNuK_gf4QXajuD-GoB45Eg/zh-cn_image_0000002838366883.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=AADD99ECCE0E2A129A8FF43EB7770FF275B637CECB66113B1DE81E93FEDC907B)
2. 等待项目编译安装完成后，拉起多设备预览器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/MsM5pIYeS1a9ATPJnHf46Q/zh-cn_image_0000002838446905.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE0C798B2815E6413E9F8B6C48004A43ACF54B0E1847BDADDE1707C50A2A1C5)

3. 点击设备栏中的设备图标可以切换设备，滚动鼠标滚轮或使用左右箭头可以在设备过多时进行翻页。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/6PkEzPCFSdCjaEBLn2qfpQ/zh-cn_image_0000002810166970.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=0320F9AE1562768CF5D472231E6007AD7ED9B70FFC67C4721C9C7068C3469B75)按钮可以查看所有设备详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/dhcd5jq_R6O3WFZjH6XYzg/zh-cn_image_0000002810166972.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBD20E6239CD14155CB0F3953E01EAC379B69AF81AE14E8D099D88F0198A68EF)
4. 多设备预览器窗口下方为设备操作按键，具体如下。

   |按键|功能描述|
   |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
   |返回![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/ZT57aZK2Q4-W5Rft4k4lVA/zh-cn_image_0000002838366887.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4E96D727743F404FDDF58A92494B41E5A30A0A6F97BBDC273DD3BCF068E7405)|将应用返回至上一页面，直至返回到首页。|
   |截屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/MbD2bc4GSsmWPgRH1NyKFQ/zh-cn_image_0000002810326948.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D165E017FC1967D46BFE146C0F5454863321438BE3DEC88F4FA4C047211283E)|对拉起的应用进行截图，截屏尺寸与当前选择的设备分辨率一致。|
   |折叠展开![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/zNS0XhH1RuSPfKVZ1KYOeg/zh-cn_image_0000002838446897.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=53304EDB794E5A980DDE29E2400AFF04084DD354CDB83132B91EFE7C86E6A630)|仅支持折叠设备，切换设备形态至折叠/展开态。|
   |预览模式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/yav3xBZ1QXGUiCtS4lRxgQ/zh-cn_image_0000002810326962.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=44F7C1A3DD8C312F5B888102E044B247751E4B576705370F2425E97A9E660F44)|切换至预览态，用于实时[查看应用组件树](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector)。|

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
|更多![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/G9aHu-BpT22bhUipS7Wlzg/zh-cn_image_0000002810166978.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=653E9A36AE010BA51B078D7C62F619D72E6BBDC0BED65C6C3915B71B61E57039 "单击放大")|展开更多选项，如报告、设置。|
|报告![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/Q7yuUZ8cTkazFI7LBw6QbQ/zh-cn_image_0000002810326954.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0029E749604ACCFD809A2E67ADF7D8D9034E3024DB9E912ECB27E163DF18766 "单击放大")|打开Bug报告界面，保存或上传Bug日志信息。|
|设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/nfMrEcHHSsyRcAN4qey72A/zh-cn_image_0000002838366897.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=05635849BE8902ABD7315CDBE755DA2F83CD069B339635E454D6EF1F3E2649AB "单击放大")|设置语言和截屏保存路径。|
|置顶![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/u0xDdLBMSeiT56O9PPb9PA/zh-cn_image_0000002838366885.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41E180C8458B7BD6D04A311299AEB63DC2F07573B91B4D52141D3BAF956776F "单击放大")|打开或关闭置顶功能，打开时使多设备预览器窗口始终保持在最上层，不会被其他窗口遮挡。|

当多设备预览器运行出现错误时，可以向我们提交错误信息。打开工具栏的**Bug报告**界面：

* 界面左侧展示了Bug出现时的设备截屏。
* 右侧可以输入再现步骤和上下文信息，勾选是否包含日志或截图。
* 点击**保存** 可以将Bug的相关信息保存至本地。点击**发送**可以在线提单，提交时，请在附件里上传保存的Bug信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/ykMc8Q9UTOOnUkzVFCS5yA/zh-cn_image_0000002838446893.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC280A42EADB870B7BF2A81100700E1A1DFD3B587605505E7CCA16EC69BB7163)

## 移动和缩放多设备预览器

* 移动多设备预览器 开发者可以使用鼠标拖动多设备预览器到屏幕的指定位置。

* 缩放多设备预览器 如需改变多设备预览器大小，将鼠标悬停到预览器四角的任意一处，当鼠标变成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/--UVrFUXS-yXyShKyn2m0Q/zh-cn_image_0000002810326958.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB596964EAD436EDD4CCFD71389D780E15A8E09C87101E4B64AEA6E6C498725D)，按住鼠标左键并移动即可缩放多设备预览器。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/_5Hdq6cdT-66Kn278ULn-Q/zh-cn_image_0000002838446911.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1850753C798864D6022CD1111DFA1AA2C6BDB99FF3C2790B3ADE2534F6636F3 "单击放大")

## 自定义设备

除了使用多设备预览器预置的设备之外，也支持自定义设备，具体操作步骤如下。

1. 点击设备选择框，选择**添加自定义预览器** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/YPVOnOpwQaaOHecxRhia2g/zh-cn_image_0000002810166982.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=19C1104C0D110A6CA2292238BCC7721C6943E1BBC3080865F514EFEB666E3EFF)
2. 设置设备名称，选择设备类型。如果是Phone类型，还支持选择设备子类型。

   |**设备子类型**|**说明**|
   |:---------|:-----|
   |Phone|直板机|
   |Foldable|双折叠|
   |WideFold|阔折叠|
   |TripleFold|三折叠|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/gRdtcfV5TcCbHITwFHuXiw/zh-cn_image_0000002810326968.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4AB7D7A36312A9A5EBAFCEDCDE2E52DDC646E3AEE6B1E88FB483A612DC1EA64 "单击放大")
3. 设置屏幕尺寸。如果选择预置的机型配置，会自动填充各块屏幕的分辨率和DPI。也可选择**Custom** 手动输入各块屏幕的分辨率和DPI，点击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/w5itUnV3QFi6S1paqI9EgA/zh-cn_image_0000002810326956.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B5059BBCF65BEC58170293440C631237328421F37A2A38374B73D404BAEE2FB)
4. 新创建的预览器会显示在设备列表中。如需删除，可点击删除按钮，即可删除该自定义设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/b2DaJcSJSeGE8bwmgcGN-g/zh-cn_image_0000002838446895.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=5543B75101B53FF1208785FE9CD2EF7D1327364E209FFA2B46F2A14D59F218D5 "单击放大")

