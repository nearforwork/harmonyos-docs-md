# 修改组件属性

提供以下组件，可修改其部分属性

布局组件：横向、纵向、动态列表、堆叠。

基础组件：图片、文本、标签、图标、按钮、开关。

例子1：新增执行条件功能，当传入的数据为"red"时，标签的字体颜色就会变为设置的颜色"#f33c20"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/NR1dPh7IRpakos8M7ifixg/zh-cn_image_0000002763006683.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B572D67AA67965CC0C3246E752F7A70B262B315F778B673D046B43EAF3128A09 "点击放大")

例子2：控制列表的显示与隐藏

通过点击红色按钮，控制列表属性的显示与隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/do-psw5ESBKKFpRC6uHy8Q/zh-cn_image_0000002733447160.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17CAA9B3FEA7FD4A5393B9C8B1F9623ED5DA247DE7408F6D7E66A67E4AD8844 "点击放大")

步骤：

1、在堆叠组件里放置两个按钮，使其重叠在一起。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Hq6UFq77RAikEgf_EDbuqg/zh-cn_image_0000002733287284.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=1888884FA4BDDB357F8003AF995781B0F8BB409DFD1B5FB0D3A70EDDF9108EBC "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/F8TD7kmCTPeqp5iJP-ogYQ/zh-cn_image_0000002762846801.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2288B81E6AE33004AA4E10347DBC4F54E5F68EA97C66C73BF97DC0F6EC98172B "点击放大")

2、给"收起"按钮（按钮-0）配置点击事件。

事件链：点击后把"收起"按钮隐藏、把"展开"按钮显示、把列表组件隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/59CywYsKSgq3VGfJx94vjg/zh-cn_image_0000002763006685.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C60257E9098E7F32370D32F5AB5E4FEFCC91F57A653E4AA739595ED4092D22B "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/FpQ2lHU9QdaB_TESf8R6FQ/zh-cn_image_0000002733447164.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=607585E62FA7C7822E29A54B45966E7F7C342E4FD12C55A1BFE904E15C2AFD0D "点击放大")

3、给"展开"按钮（按钮-1）配置事件

事件链：点击后把"展开"按钮隐藏、把"收起"按钮显示、把列表组件显示。再给"展开"按钮配置加载时事件，卡片加载时把"展开"按钮隐藏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/vndY5WCOQEym3SXrz4Df6A/zh-cn_image_0000002733287288.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F89526D5C246104B22FAA259110C1378762C7DB135B14601531A311177C8E9 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/-Mzd-MIkQ-yGosDmDW95kw/zh-cn_image_0000002762846807.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=95AE4818738976EE5BDD5D70C01F2DB5FCB2305A713BA64883518D14E615D0E4 "点击放大")

这样就能实现点击按钮，控制列表显示与隐藏。

