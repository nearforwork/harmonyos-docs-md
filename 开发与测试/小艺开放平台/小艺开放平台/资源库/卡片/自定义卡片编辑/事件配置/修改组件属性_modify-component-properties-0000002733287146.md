# 修改组件属性

提供以下组件，可修改其部分属性

布局组件：横向、纵向、动态列表、堆叠。

基础组件：图片、文本、标签、图标、按钮、开关。

例子1：新增执行条件功能，当传入的数据为"red"时，标签的字体颜色就会变为设置的颜色"#f33c20"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/NR1dPh7IRpakos8M7ifixg/zh-cn_image_0000002763006683.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AFCED1F3A01217A4FCE841FEEBDA032D2E775FCD4D79DC2F091393F1B70E41A "点击放大")

例子2：控制列表的显示与隐藏

通过点击红色按钮，控制列表属性的显示与隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/do-psw5ESBKKFpRC6uHy8Q/zh-cn_image_0000002733447160.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EDA8BEE4D78369BF5C2EEB8E2FDDFC3F81D76678292F3CCD0A2644DABD24B73 "点击放大")

步骤：

1、在堆叠组件里放置两个按钮，使其重叠在一起。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Hq6UFq77RAikEgf_EDbuqg/zh-cn_image_0000002733287284.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F4E5F7EE19F6C35A3D5D10236AE443207CCE1EA5D43B9628C8796591B1FB5F4 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/F8TD7kmCTPeqp5iJP-ogYQ/zh-cn_image_0000002762846801.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B0D48F906DE68C432260D29B80A0CC22DCDBE91E7CE816A6F71AD6D5C78FF0F "点击放大")

2、给"收起"按钮（按钮-0）配置点击事件。

事件链：点击后把"收起"按钮隐藏、把"展开"按钮显示、把列表组件隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/59CywYsKSgq3VGfJx94vjg/zh-cn_image_0000002763006685.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8A40BEB15FEADF83BC3BDFE1D1397FFDED66C4698BACD7FC5DB4005FF1A42E "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/FpQ2lHU9QdaB_TESf8R6FQ/zh-cn_image_0000002733447164.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BFC894722FA640E9A180E8B33515EDC306319F0473A153904CADD4E2C75606F "点击放大")

3、给"展开"按钮（按钮-1）配置事件

事件链：点击后把"展开"按钮隐藏、把"收起"按钮显示、把列表组件显示。再给"展开"按钮配置加载时事件，卡片加载时把"展开"按钮隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/vndY5WCOQEym3SXrz4Df6A/zh-cn_image_0000002733287288.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=43C20E97F136934D3878D1DA83240C34A694174396CBDD7D70C386B58E11F319 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/-Mzd-MIkQ-yGosDmDW95kw/zh-cn_image_0000002762846807.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D80929FD702DDF958BDC28B2E782A16BF500E639D0C02018B0EC6B9EC97B9A36 "点击放大")

这样就能实现点击按钮，控制列表显示与隐藏。

