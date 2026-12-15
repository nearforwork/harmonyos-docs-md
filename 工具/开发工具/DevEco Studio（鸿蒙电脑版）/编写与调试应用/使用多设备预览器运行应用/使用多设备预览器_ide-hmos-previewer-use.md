# 使用多设备预览器

## 前提条件

* 在2in1设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在多设备预览器上运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 快速启动

1. 点击鸿蒙电脑DevEco Studio顶部的设备选择框，选择**多设备预览器** 中的设备类型，支持单选或者多选，点击运行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Zh9Ths2vQD24AmzQ1La13w/zh-cn_image_0000002798591086.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2EC7A956CD8B850F2E2D7E24C589A99DC00753B94841EAED90601A2A1ED78E9)或调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/yHdNFHS3SrenJ4DG2zS-lg/zh-cn_image_0000002798751000.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFA62399232E960226357D132EA27528E6BE8DB75102465AF9B9CF48C88EF7CF)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/NA1_8kecQgG3n9vUjvgB3A/zh-cn_image_0000002827030973.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0AECF4DA8C630F8E27FFB747C4AB36D51E8D9252E570B6E666D0647B7AC47AF)
2. 等待项目编译安装完成后，拉起多设备预览器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/dRpkM_ePQVu8oNv8HBTrIg/zh-cn_image_0000002827030983.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A13F21E004755B90478AB6D9B60E6E81DB6C5C7F43F12FB3AE4F880CFF05079)

3. 点击设备栏中的设备图标可以切换设备，滚动鼠标滚轮或使用左右箭头可以在设备过多时进行翻页。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/8ESp2r6hQ0-VoZFJV10DFA/zh-cn_image_0000002827030977.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED79853816CE9497B4773B1B58BA910C4891A1FBED7EA27B9BE95FE7F027E55F)按钮可以查看所有设备详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/n7u9r5B6TE6T2P8218Ce2A/zh-cn_image_0000002798591092.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=87C3DA4D74FAB1F5E8B20B826F1C387AE55F1268575973AF9D41B11AB4B43D30)
4. 多设备预览器窗口下方为设备操作按键，具体如下。

   |按键|功能描述|
   |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
   |返回![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/vNKMV_NnSFGN8cFGppXisQ/zh-cn_image_0000002827030975.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3F47AFB53E9D023EEA33BA6AB9CFD32103AA44C7AC8AC1A0357728B96432FC4)|将应用返回至上一页面，直至返回到首页。|
   |截屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/zPAYk5cvT5KnrDZFb7DM5w/zh-cn_image_0000002798591082.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=81224E081276D3813F82F6C98B4571DFB825B41BBEABD86BF13079EEA5665A00)|对拉起的应用进行截图，截屏尺寸与当前选择的设备分辨率一致。|
   |折叠展开![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/-SCI4rFBRpWG2VZe5gNxMw/zh-cn_image_0000002827190929.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5DAF79DD245462275F32CE967917F096E56A8C44E8407BA105AA0E8256D3D5E)|仅支持折叠设备，切换设备形态至折叠/展开态。|
   |预览模式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/eeRJxhRHQF2CGam56v_Rbw/zh-cn_image_0000002798751012.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D67985CDD0FC00953A5625ECE26B29A3763B20E8DC63E553AFE72DF4780FF05)|切换至预览态，用于实时[查看应用组件树](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector)。|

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
|更多![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/l2Qo4uUeREGpU3FmKYr26g/zh-cn_image_0000002827190939.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9155B3BAEF3848D5859081E7DE79BECE8A103DFD09A3B191DF1DF9E4224A502 "单击放大")|展开更多选项，如报告、设置。|
|报告![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/9nRbHSzHRVatnq7fEon5Kg/zh-cn_image_0000002798751004.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=88D25340DB7F18CAE32134F7B46C9BDDB3FA7314E9E47ED47828221FE5D891DA "单击放大")|打开Bug报告界面，保存或上传Bug日志信息。|
|设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/Ci4prajsSU6u007Eb1wpfg/zh-cn_image_0000002798591094.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=B501065594C87930E7040C9F7E195E615B92FAB3A1DB39C6675B40077E2D7EA6 "单击放大")|设置语言和截屏保存路径。|
|置顶![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Q2_fRiq3Sz68SGpq35lXBw/zh-cn_image_0000002798591084.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A3C0377E601113A93CD01D45F2903C848A1568650526DE64B0C34B73836A510 "单击放大")|打开或关闭置顶功能，打开时使多设备预览器窗口始终保持在最上层，不会被其他窗口遮挡。|

当多设备预览器运行出现错误时，可以向我们提交错误信息。打开工具栏的**Bug报告**界面：

* 界面左侧展示了Bug出现时的设备截屏。
* 右侧可以输入再现步骤和上下文信息，勾选是否包含日志或截图。
* 点击**保存** 可以将Bug的相关信息保存至本地。点击**发送**可以在线提单，提交时，请在附件里上传保存的Bug信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IpHeOJ2IRS2lHH27rLgHtw/zh-cn_image_0000002827190927.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3F3145FF54305EC602CACC4E7EDB6AFD43A81850C3DD9F83DD08C306748A568)

## 移动和缩放多设备预览器

* 移动多设备预览器 开发者可以使用鼠标拖动多设备预览器到屏幕的指定位置。

* 缩放多设备预览器 如需改变多设备预览器大小，将鼠标悬停到预览器四角的任意一处，当鼠标变成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/WCkXcR_NTCyzELpY6Coeyg/zh-cn_image_0000002827030979.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA76C2E8D1BE21A8145C9408E45D00CFAF1E5ED84F866B76386CB30E549FB4F3)，按住鼠标左键并移动即可缩放多设备预览器。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/AzjzWtkBQuS6OmCZ1Vcmrw/zh-cn_image_0000002798751014.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=494AB3473FC68760AD7652FFE493820967A1A52542612B2BECCA136588C95EC9 "单击放大")

## 自定义设备

除了使用多设备预览器预置的设备之外，也支持自定义设备，具体操作步骤如下。

1. 点击设备选择框，选择**添加自定义预览器** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/2ok-RJYWRGWQCO5hCSkiNg/zh-cn_image_0000002827190943.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C04CCCC9BC9EF43AA00661281F42AE5B7AF31813EEE2CA35716D79DCE882E6F6)
2. 设置设备名称，选择设备类型。如果是Phone类型，还支持选择设备子类型。

   |**设备子类型**|**说明**|
   |:---------|:-----|
   |Phone|直板机|
   |Foldable|双折叠|
   |WideFold|阔折叠|
   |TripleFold|三折叠|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/AcFlRSXNSWm1xOvO9zziBw/zh-cn_image_0000002827030987.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CEA66C312DF4616B53F06E9607F39470F524571D0216C4778D406E8B9353D2D "单击放大")
3. 设置屏幕尺寸。如果选择预置的机型配置，会自动填充各块屏幕的分辨率和DPI。也可选择**Custom** 手动输入各块屏幕的分辨率和DPI，点击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/YYCCsDQuTfKNTzSaE54MVQ/zh-cn_image_0000002827190931.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD21C38B04BA5477466F2C35A770373B3D7B29F38816A247E7D535BE828B343)
4. 新创建的预览器会显示在设备列表中。如需删除，可点击删除按钮，即可删除该自定义设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/aKJd4SuwTqSsz6HjG0Tq-A/zh-cn_image_0000002798751002.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F5263A5A59D78F1C60CFFDB22FA4374B75202082976AF9CF0514E27F371D82E "单击放大")

