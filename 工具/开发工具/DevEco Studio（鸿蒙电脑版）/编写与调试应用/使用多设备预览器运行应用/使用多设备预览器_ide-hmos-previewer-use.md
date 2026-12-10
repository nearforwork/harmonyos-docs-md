# 使用多设备预览器

## 前提条件

* 在2in1设备上查看**设置** **> 系统** 中**开发者选项** 是否存在，如果不存在，可在**设置 > *具体的设备名称*** 中，连续七次单击**软件** **版本** ，直到提示"开启开发者选项"，点击**确认开启**后输入PIN码（如果已设置），设备将自动重启，请等待设备完成重启。
* 在多设备预览器上运行应用/元服务需要根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)章节，提前对应用/元服务进行签名。

## 快速启动

1. 点击鸿蒙电脑DevEco Studio顶部的设备选择框，选择**多设备预览器** 中的设备类型，支持单选或者多选，点击运行![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/wRKidPIeQJmLkgxrJNBqMw/zh-cn_image_0000002798591086.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=803BF486F5B6D333AE4048E4A1C437F918CA9CA756D23B3868589BA135727B8B)或调试按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/Xh3kUterTlWOaDjW5KEHgA/zh-cn_image_0000002798751000.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=0058725D794C50D8BBD3D861FB3308517A504B47A3FB39868FFBE463EFC670EC)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/oY3VBr6KStSnDpLQYPeerw/zh-cn_image_0000002827030973.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=768207331B2DEC21FBB435C49006C9F2D2CEA2921BE8F91FA980368BE3172586)
2. 等待项目编译安装完成后，拉起多设备预览器。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/xOm6-y9nTdKpnN1MibW5Gg/zh-cn_image_0000002827030983.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FFB250BB704F7C20943E41F3A2E85EA6F4BB346FB0AC004A7500841C384D1D6)

3. 点击设备栏中的设备图标可以切换设备，滚动鼠标滚轮或使用左右箭头可以在设备过多时进行翻页。点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/idN00nXzRemlpfdd0JUlmg/zh-cn_image_0000002827030977.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5EE3FFD385F39DD3E05036A9A09B1EAF457F1D97A9D0C50EDEA02B6FD46D53C)按钮可以查看所有设备详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/rvat--GHQcSl7a994CUz9Q/zh-cn_image_0000002798591092.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF40750D9DF12BCCABD37E949004E4C070B4075FAC978826346AF4DCB5B78060)
4. 多设备预览器窗口下方为设备操作按键，具体如下。

   |按键|功能描述|
   |:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|
   |返回![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/UP_g7YJFR3uBvwSb7n9uSg/zh-cn_image_0000002827030975.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDB04F46AA96BDF1B0DF97C9B30401A144EF08A6BE5A37202EB05A8D4E2F6B52)|将应用返回至上一页面，直至返回到首页。|
   |截屏![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/lSrNOiyOS5qd8G1YhCA9FA/zh-cn_image_0000002798591082.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA702EBC441A5AA6871F370E3B48A896E6642F466643BFF7419D2E04985663D2)|对拉起的应用进行截图，截屏尺寸与当前选择的设备分辨率一致。|
   |折叠展开![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/iEeD1KhGSueSLyXwarf0MQ/zh-cn_image_0000002827190929.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=91460E9E80715BC4E144CD0FB429EA1A7E36C0930940464527308C37F623FFEE)|仅支持折叠设备，切换设备形态至折叠/展开态。|
   |预览模式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/8C6s7BYCSl-Pwp1hhzynyQ/zh-cn_image_0000002798751012.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE05B48A9AF9D98629E5DF437B655EFE4B7D3D6CD6B06B7115D6023E82304B1F)|切换至预览态，用于实时[查看应用组件树](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-previewer-arkui-inspector)。|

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
|更多![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/eEy6LvElTU6Dg8f4m7u3Mg/zh-cn_image_0000002827190939.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C4016755BED02315684D1CFEB16775B3869C8C894897F5834E006BD433A680 "单击放大")|展开更多选项，如报告、设置。|
|报告![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/sEzmXDszTIqydc0cosTn2g/zh-cn_image_0000002798751004.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=71C1B3DF20157B694C230B0C97E36EF9D7F2793F50AACBCF5BA5E9DA6E62D3BF "单击放大")|打开Bug报告界面，保存或上传Bug日志信息。|
|设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/bZDX_KRERHWqTkuQcmVz3Q/zh-cn_image_0000002798591094.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE3EAD72D953031DC457AE120E39E81583C7D51865DFBAE4D78A54A990E45DC2 "单击放大")|设置语言和截屏保存路径。|
|置顶![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/uOhe9fDHSNm3ccVpZeTcDg/zh-cn_image_0000002798591084.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC0E78A769A004FCB6307A5223697C23E4D046EA4BBB801EED10EF1A6302394E "单击放大")|打开或关闭置顶功能，打开时使多设备预览器窗口始终保持在最上层，不会被其他窗口遮挡。|

当多设备预览器运行出现错误时，可以向我们提交错误信息。打开工具栏的**Bug报告**界面：

* 界面左侧展示了Bug出现时的设备截屏。
* 右侧可以输入再现步骤和上下文信息，勾选是否包含日志或截图。
* 点击**保存** 可以将Bug的相关信息保存至本地。点击**发送**可以在线提单，提交时，请在附件里上传保存的Bug信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/nW6_ClHTToiSQVbSlDkJkw/zh-cn_image_0000002827190927.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84DDAE13A8A0C5F8532276863D372E2D1541C0024415F5C7DC40E48A15DBB1A)

## 移动和缩放多设备预览器

* 移动多设备预览器 开发者可以使用鼠标拖动多设备预览器到屏幕的指定位置。

* 缩放多设备预览器 如需改变多设备预览器大小，将鼠标悬停到预览器四角的任意一处，当鼠标变成![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/Mf2lO-vdQ3yojRBgkXIO7g/zh-cn_image_0000002827030979.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7AF2D0A256E363DE962F49EA14A011C43FECC70EFF98356E1F39595EB1D9BBD)，按住鼠标左键并移动即可缩放多设备预览器。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/JEUfMDseTUeSCYzmZvP7DA/zh-cn_image_0000002798751014.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE0C066CAC9F3AD4E3350ADF50F15EB3B73E3AE1E51285D31C1F9967E57F3103 "单击放大")

## 自定义设备

除了使用多设备预览器预置的设备之外，也支持自定义设备，具体操作步骤如下。

1. 点击设备选择框，选择**添加自定义预览器** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/gavyGvmVTGKitXCXCKAn0A/zh-cn_image_0000002827190943.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=92D1A09B6EE99E87E1D3F9FBFC1B4D309BAEF981A91B183B86ECEB6510E8BF4C)
2. 设置设备名称，选择设备类型。如果是Phone类型，还支持选择设备子类型。

   |**设备子类型**|**说明**|
   |:---------|:-----|
   |Phone|直板机|
   |Foldable|双折叠|
   |WideFold|阔折叠|
   |TripleFold|三折叠|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/gGMd0MB9S76iSyPi1dq3Fg/zh-cn_image_0000002827030987.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF8E2BB92CAA924342B3C8ABEB3847BA31830C2914F00753C77F509EF269ECCF "单击放大")
3. 设置屏幕尺寸。如果选择预置的机型配置，会自动填充各块屏幕的分辨率和DPI。也可选择**Custom** 手动输入各块屏幕的分辨率和DPI，点击**确认** 完成创建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/zCWoICDASYithHvJsqSoDQ/zh-cn_image_0000002827190931.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B481D3EC3F6535EAD5FA510BE197E931EB31B7C36276FBCAD36664B715859F7)
4. 新创建的预览器会显示在设备列表中。如需删除，可点击删除按钮，即可删除该自定义设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/ZFaSFDcTQVSWN5Hyg8lnPg/zh-cn_image_0000002798751002.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4132F174A7CBB9EEAA8D751FAAB2B5CC61DF028EA9AB87E1C536A97CD38A3D94 "单击放大")

