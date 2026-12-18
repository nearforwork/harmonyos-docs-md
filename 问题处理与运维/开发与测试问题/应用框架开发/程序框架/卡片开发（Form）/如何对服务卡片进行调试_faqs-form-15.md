# 如何对服务卡片进行调试

## 问题现象

因为卡片事件是从应用的form进程发起，正常情况下使用debug模式运行后会导致走不到断点；另外卡片交互冷启动应用的场景也无法正常使用debug模式进行断点调试。

## 背景知识

* [Form Kit（卡片开发框架）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/formkit-overview)提供了一种在桌面、锁屏等系统入口上嵌入显示应用信息的开发框架和API，可以将应用内用户关注的重要信息或常用操作抽取到服务卡片（简称"卡片"）上，通过将卡片添加到桌面、锁屏等系统入口上，以达到信息展示、服务直达的便捷体验效果。
* 开发者可以通过将某个应用设置为["等待调试模式"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process)，然后当开发者需要对应用进行调试时，拉起应用即可快速进入调试。

## 解决方案

开发者可通过[两种方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension)对EntryFormAbility生命周期函数进行调试。

* 应用安装到设备上后，通过等待调试方式进行调试。
* 修改运行调试配置项，指定当前运行或调试的Ability为Extension Ability。

[方式一](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension#section14388152112818)：需要使用IDE的"等待调试"能力进行卡片交互调试。具体的实现步骤为：

1. 在设备选择框中选择调试的设备，并单击Run-》Attach to Process by Name。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/EShlSyuWQsW6YpCACzPZoQ/zh-cn_image_0000002628791558.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=5616485DEF23827574D4780C11CFDD97A417E389DCD0C67EE9EE1069619100EF "点击放大")

2. 在选择调试的工程并将类型选为ArkTS。然后单击Attach，即可将该应用设置为"等待调试模式"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/98-c_aQwQwuHysVDVzeQbw/zh-cn_image_0000002658990865.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=D749AA77FD13302858140F0B39D1A9CDE6E6A7FECE01CAD7CF528201963B57BD "点击放大")

3. 确认DevEco Studio底部出现Waiting for debugger进度条后，可以开始调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/0hha1ScHTkms9xSD7T1IFg/zh-cn_image_0000002628631654.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BB832D6EDF0D6720F0CE4FF24914B1FE82F3AA378FC4681C23939B0AFAF4D60 "点击放大")

4. 在需要调试的代码行的左侧边线设置断点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/2izaCBqsQJyZFGhLdCytTg/zh-cn_image_0000002658870927.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC9B56A28691A58527F8402B4ECFC19039999965E7B6295F70FF212C36A18988 "点击放大")

5. 操作应用，当应用运行到代码处，会在代码处停住，并高亮显示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/oCOFMvEBRpGmRVvcO4jrjw/zh-cn_image_0000002628791560.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=24ACF36EEDFB7AB5D74710A0BF8298D8AE28F394F4E79EDAB4F9464DE6182E54 "点击放大")

[方式二](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension#section8660163873914)：需要修改IDE的运行配置方式。具体的实现步骤为：

1. 在运行调试窗口，运行配置项Launch Options选择Specified Ability。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/W74T-i3zTIq33JNPhqWgfg/zh-cn_image_0000002658990869.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E98BEA08FC471F4D890758A6E69CE9E8D3C51C7D3C56B68B023A186E8AAF59A "点击放大")

2. 选择需要进行调试的EntryFormAbility。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/pIsB-oqeRBmMpo0gum4UEQ/zh-cn_image_0000002628631658.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1352C0A1C68A52DDE44326F43C654BA8F9D78B0ADDEC8BBF206CB2D61DE45B0 "点击放大")

3. 点击OK保存配置后，点击调试按钮，启动调试即可命中生命周期函数断点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/yipXz2STRuGYCi4hLgOOrQ/zh-cn_image_0000002658870929.png?HW-CC-KV=V1&HW-CC-Date=20261218T030510Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6F6ECFFAE298A43A9384B388345F431066D03E24BC62E89AAADCD7465523A4 "点击放大")

