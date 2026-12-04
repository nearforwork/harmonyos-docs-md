# 选项组组件用法

选项组（DualSelect）是容纳选项（DualSelectItem）的容器。

一、选项组的选项个数允许设置固定个数和绑定变量。

1、固定个数

新建的选项组默认包含三个选项，可为选项"选中时"、"未选中时"状态分别设置不同样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/lVx8RGabQDqlRnrpWBGShw/zh-cn_image_0000002763006713.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=228C909D7B99064464E91E1F4466D7B26F248BE1A6217D12986C80E1A6F47BB0 "点击放大")

选中选项组，可对选项进行拖动排序、新增选项、编辑选项和删除选项，也能点击画布中复制按钮，复制单个选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/GBqiO1rgTI2oMX0LM6Ymqw/zh-cn_image_0000002733447186.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2BB7F872BC9678692818FCCC94A3E658BFEC98A1C87CCC8CDFE71DF9F6388A0 "点击放大")

点击编辑按钮，对单个选项进行配置。左侧带红色*号的为必填项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/RUmTthxSTw-REBi1ITSa3w/zh-cn_image_0000002733287310.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=8713FFD7C8A2AFC33F36ACA64049D2FC5597EE63DC0C3D0AFDDEF8CA064DF2DF "点击放大")

2、绑定变量

与列表组件相似，可以给选项组绑定数组变量，来遍历生成选项，此时每个选项的选中时、未选中时状态样式是一致的。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/dqXXyUrlRlCAx77ZB4PM_w/zh-cn_image_0000002762846831.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B72320E0BD98E935A6F68C4E362E07AC7440C9F35555A9E0A2884BB349C146F3 "点击放大")

二、功能介绍

1、选项类型：

提供单选和多选两种类型，在单选模式下，如果设置多个选项为选中（选中状态时值为true），卡片加载后只有最后一个选中状态选项生效。

2、提供水平和垂直两张排列方式，根据需求自由设置水平和垂直的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ZsGC5cnCTliIKGGIl1P-tQ/zh-cn_image_0000002763006719.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EB9D2B18C15A2B07A72275113648F2E4F49378ECB11C38CD70C4DA4A9FF27AE "点击放大")

3、可交互

选项可交互功能绑定布尔类型的变量，或者设置默认的布尔值。为false时，选项会有禁用状态样式，如上图中的标题二选项，此时点击选项不能选中，也不能取消选中。

4、选项描述为当行文本，超出部分自动省略。

三、演示案例

预期效果：选择大熊猫，默认文本变为对大熊猫的种类（科）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-2WGyP2HScGM0IWmeJVM2g/zh-cn_image_0000002733447192.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=095FD0C1B1AB92AF2EC9A274854EE846B209215985F325E77C4C8D6A83A70509 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/2kqOZzoVQl6rntF456kz8w/zh-cn_image_0000002733287314.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=B12EEF61B4EAC003600BFF8AC3936115FB79E9F8ECBC8316D5D1E429F65213D0 "点击放大")

步骤：

每新建一个选项组组件就会生成一个组件变量，变量名与选项组组件的id相同，变量类型为字符串。这个变量用来存储已选中选项的选项值。

对选项进行配置，选项名称动物名称，选项值设为对动物种类（科）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Ghn_EODTSK2-9sJCCXvLTA/zh-cn_image_0000002762846835.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=558B20EA30E7653BF1CA032A75302EFC89FB899295B566A484329FB2297D5200 "点击放大")

给文本组件绑定上字符串变量description。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/8rIgCNwLQ2mSTpo7Klk4kg/zh-cn_image_0000002763006721.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=D45A2AE68365ABC77099EC846E0B653415520CFF9295452E79ED38AF4EF1A1F6 "点击放大")

对选项组进行变化时事件配置，执行动作选择设置变量值，变量选为文本标签绑定的变量description，变量值选择组件变量DualSelect-0。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/rlCnZOBnRweoBterWb8MAg/zh-cn_image_0000002733447194.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=50130E7B9301D11244450079C174CDA509D21C941945BB8C88902ABDF8B3CBF3 "点击放大")

如果此时是多选模式，两个选项都被选中，默认文本就会变成是两个选项值以"，"拼接的情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/6AO7w9iSQZGUa4TUxNBeXg/zh-cn_image_0000002733287318.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD73B8EEA76216586648486C4C9D0CEB70E20626B3C50ACF6808BAE0CCE1C980 "点击放大")

