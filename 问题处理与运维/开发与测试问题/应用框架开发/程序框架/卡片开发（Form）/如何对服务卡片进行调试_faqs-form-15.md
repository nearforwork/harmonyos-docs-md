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

1. 在设备选择框中选择调试的设备，并单击Run-》Attach to Process by Name。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/EShlSyuWQsW6YpCACzPZoQ/zh-cn_image_0000002628791558.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0DBF307A924595CFDC16B198914C52F8E1D7FB02F176FBEFFEF5127B8AFCEF "点击放大")

2. 在选择调试的工程并将类型选为ArkTS。然后单击Attach，即可将该应用设置为"等待调试模式"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/98-c_aQwQwuHysVDVzeQbw/zh-cn_image_0000002658990865.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=065E4FE08DE6234D9DC2E48487EAC507D2B743920850DCB953B97928A45AD587 "点击放大")

3. 确认DevEco Studio底部出现Waiting for debugger进度条后，可以开始调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/0hha1ScHTkms9xSD7T1IFg/zh-cn_image_0000002628631654.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A81A5F6CC7B6711FC95FBD87B6B1BF3F57DF4C4FABCA2872D1A3F682B60439 "点击放大")

4. 在需要调试的代码行的左侧边线设置断点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/2izaCBqsQJyZFGhLdCytTg/zh-cn_image_0000002658870927.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=375B5D8F3C492DD99F2C1276D1BBBCE65F2BA00B2B1DD98144BFB77A53EDBF7A "点击放大")

5. 操作应用，当应用运行到代码处，会在代码处停住，并高亮显示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/oCOFMvEBRpGmRVvcO4jrjw/zh-cn_image_0000002628791560.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=D51C6AA744558245F66C6EB4359F560E91E9E5C5BC01D22AD5C99A7F181E0461 "点击放大")

[方式二](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-extension#section8660163873914)：需要修改IDE的运行配置方式。具体的实现步骤为：

1. 在运行调试窗口，运行配置项Launch Options选择Specified Ability。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/W74T-i3zTIq33JNPhqWgfg/zh-cn_image_0000002658990869.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C38C8DEEAD8CC83BE2A910E4386F8947DDEAC49B449C2D0D6998C0666ACF5AC "点击放大")

2. 选择需要进行调试的EntryFormAbility。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/pIsB-oqeRBmMpo0gum4UEQ/zh-cn_image_0000002628631658.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=142332C2049CA7924CFA866567A7EFFEC0A322A6D373560A873758EDAD73229E "点击放大")

3. 点击OK保存配置后，点击调试按钮，启动调试即可命中生命周期函数断点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/yipXz2STRuGYCi4hLgOOrQ/zh-cn_image_0000002658870929.png?HW-CC-KV=V1&HW-CC-Date=20261225T062434Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C1D0D4ED5EDB4888597923D4F271CFBA20DAC3C624BA53F81D31EFBDCF6B0B3 "点击放大")

