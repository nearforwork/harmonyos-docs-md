# 选项组组件用法

选项组（DualSelect）是容纳选项（DualSelectItem）的容器。

一、选项组的选项个数允许设置固定个数和绑定变量。

1、固定个数

新建的选项组默认包含三个选项，可为选项"选中时"、"未选中时"状态分别设置不同样式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/lVx8RGabQDqlRnrpWBGShw/zh-cn_image_0000002763006713.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E32B2C9D54E0232282719338051AD493A835C56260673D0E49198271901237 "点击放大")

选中选项组，可对选项进行拖动排序、新增选项、编辑选项和删除选项，也能点击画布中复制按钮，复制单个选项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/GBqiO1rgTI2oMX0LM6Ymqw/zh-cn_image_0000002733447186.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A6929616C6C11D2F318FD28135A0A15BC117A7C0AE9428CBB27791A5759246D "点击放大")

点击编辑按钮，对单个选项进行配置。左侧带红色*号的为必填项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/RUmTthxSTw-REBi1ITSa3w/zh-cn_image_0000002733287310.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=C48335FF2ED261FE11F38F9F25EEFBDCAF5DBDEC4481B5F3D4D4E353F0957C56 "点击放大")

2、绑定变量

与列表组件相似，可以给选项组绑定数组变量，来遍历生成选项，此时每个选项的选中时、未选中时状态样式是一致的。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/dqXXyUrlRlCAx77ZB4PM_w/zh-cn_image_0000002762846831.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=9903FE074892DA253EDC2BC643A6EC8E5EE754A6ECDEC43284956607DF851E73 "点击放大")

二、功能介绍

1、选项类型：

提供单选和多选两种类型，在单选模式下，如果设置多个选项为选中（选中状态时值为true），卡片加载后只有最后一个选中状态选项生效。

2、提供水平和垂直两张排列方式，根据需求自由设置水平和垂直的对齐方式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/ZsGC5cnCTliIKGGIl1P-tQ/zh-cn_image_0000002763006719.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=50D49F99DACA210733F95E13F36109A6759B9CF699117B61D58DBDA2FD7EBB7E "点击放大")

3、可交互

选项可交互功能绑定布尔类型的变量，或者设置默认的布尔值。为false时，选项会有禁用状态样式，如上图中的标题二选项，此时点击选项不能选中，也不能取消选中。

4、选项描述为当行文本，超出部分自动省略。

三、演示案例

预期效果：选择大熊猫，默认文本变为对大熊猫的种类（科）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/-2WGyP2HScGM0IWmeJVM2g/zh-cn_image_0000002733447192.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=F566D3FD4933D738750BC737EBCEB687B27743B1BCB0628434048C634944B357 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/2kqOZzoVQl6rntF456kz8w/zh-cn_image_0000002733287314.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4867044B4C369F9B34C69D5AEC9A93264B6DDEBE7895800884C78A6E36EB309 "点击放大")

步骤：

每新建一个选项组组件就会生成一个组件变量，变量名与选项组组件的id相同，变量类型为字符串。这个变量用来存储已选中选项的选项值。

对选项进行配置，选项名称动物名称，选项值设为对动物种类（科）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Ghn_EODTSK2-9sJCCXvLTA/zh-cn_image_0000002762846835.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FB4592D0F2EEC251735802ADCC9EF0DF8C2E9F9EFF67CA976F7BDDB17E51642 "点击放大")

给文本组件绑定上字符串变量description。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/8rIgCNwLQ2mSTpo7Klk4kg/zh-cn_image_0000002763006721.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=211E3EDEBFFC3456050EC45E40A5F7BE6E1B8592289E76A9BA8ED6C7A7E7BE57 "点击放大")

对选项组进行变化时事件配置，执行动作选择设置变量值，变量选为文本标签绑定的变量description，变量值选择组件变量DualSelect-0。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/rlCnZOBnRweoBterWb8MAg/zh-cn_image_0000002733447194.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0D7BA23ADA8C56DBEC33885F9B8530047C762E509CF80B1F38951FEBFC7C703 "点击放大")

如果此时是多选模式，两个选项都被选中，默认文本就会变成是两个选项值以"，"拼接的情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/6AO7w9iSQZGUa4TUxNBeXg/zh-cn_image_0000002733287318.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=605F1397C66E9E84E70A87CB981B6B14BAE60E26F803401E7E4D92C7376227BB "点击放大")

