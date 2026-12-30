# Hypium怎么在多台设备上并行执行测试用例

## 问题现象

以下两种自动化测试场景，如何实现：

* 多份test.py在多台设备上测试不同的应用。
* 一份test.py脚本，同时测试多台设备。

## 背景知识

[DevEco Testing Hypium(以下简称Hypium)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)是HarmonyOS平台的UI自动化测试框架，支持开发者使用python语言为应用编写UI自动化测试脚本，提供**控件定位能力、模拟输入功能、多设备并行操作、生成用例执行报告**等功能。

Hypium支持多设备并行执行测试用例，使用前先参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)完成步骤1到步骤5的安装。

## 解决方案

1. 场景一：多份test.py在多台设备上执行，新建多个main.py，通过main.py分别运行不同的test.py。
   * user_config.xml配置并行设备的sn。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/yKso0IafQdOyPoeBdJr1HQ/zh-cn_image_0000002658928845.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2F7320E3C9278955F61BA53480CF4B051607E4E381477F5A468289437C89E9B "点击放大")

   * 配置用例的json文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/xvwP4kpwREyX4v_QOyU0nw/zh-cn_image_0000002628409636.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2FA9A1CE2458EAB46F7989B617C0C36C15F80322CE59FFE465782031D037C74 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/wGqtXCdIQSqWYhlnXtuR2g/zh-cn_image_0000002658808895.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8152304C651912BBB03535DC5F2B89DA1AC818C7C57F07FACA228EDD3415EF16 "点击放大")
   * 新建main2.py，配置main和main2，对应不同用例和设备。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/D9IvgoA8R2KCcep-wLwO7w/zh-cn_image_0000002628569530.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E305C26EC7B7481BE896B040769E4675A5425C5C4F65B4C44C71E680A119567 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/foufYBWXTy2QWVZzAhvULA/zh-cn_image_0000002658928855.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=272AF4986A5148CD52C7BF299DF3812DF1416FF882B4D572D138F53B331EE94F "点击放大")
   * 运行main.py和main2.py。
2. 场景二：单用例在多设备上执行。
   * 新建项目时，点击左侧的DevEco Testing Hypium，选择双设备。或者用例里使用device1、device2区分设备。（如果大于2台设备，可以继续新增，如device3） ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/FaTgiRSGTmSFi2McZMLw4w/zh-cn_image_0000002628409640.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8984F7FBD1A60F9F1083D8BC92723CB5F705A14A11482BDEC9523263A9864062 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/cF3SC582SBSWkoc11ZXr-w/zh-cn_image_0000002658808899.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=4054DDB85545610E6611490C9A958B6A96834B383DADD7E4DA15CADD2B9D42B0 "点击放大")
   * 用例里面步骤分别对应不同设备（device1、device2）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/sBddAfvvSlOqIug6wvbr5A/zh-cn_image_0000002628569532.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4C082F6A8B1B7A208268160FC969467D54FD6C9EEED246840AE9FD516A5553F "点击放大")

   * user_config.xml配置并行设备的sn。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/xS5AF468TtGhNRdVBWBdcA/zh-cn_image_0000002658928857.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=D302AA29092EF6D595B73D7E1DA9938744A0838E467D66FA48CDD2D7D116B33F "点击放大")

   * 修改用例的json文件，增加设备（如果是新建项目选择双设备，默认已经配置2台设备）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/i8ctzw53SpKN8SXeCGW0_g/zh-cn_image_0000002628409642.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A0B857A485632722A6948829EC674208721DCED572678323A3FCAE55A44D079 "点击放大")

   * 配置main.py文件，指定运行设备sn号。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/cOAbRD7tSaqz0MGsPuBtvQ/zh-cn_image_0000002658808903.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAB9703107E13FE51B5982B1DC9DE2E222B07130456CAACF5B811024835447E0 "点击放大")

   * 运行main文件。

## 常见FAQ

Q：UiViewer如何实现多设备的连接和切换？

A：UiViewer最多支持同时对两个设备进行投屏，选中想连接的设备，设备编号一个设置为dev1，另外一个设置为dev2，点击确定，即可进行两个设备的投屏。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/kA_HLXqUTgOj4mjIE89b3g/zh-cn_image_0000002628569536.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F28129149DF90432FD58955FA9979510A97A6B5E1742D04BEAC1A899B9E3329 "点击放大")

如果要进行设备切换，点击右上角的设备切换，回到设备选择页面，重新进行选择即可。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/-9iATzpIQiCR6rO4WUji-Q/zh-cn_image_0000002658928861.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=173442BC620E0A9C6B025FB14F56C457E3481619828A3CCC2EF415CABE4CAF91 "点击放大")

Q：如何测试不同的应用。

A：Hypium测试的对象是设备，而不是指定应用。针对特定应用的测试，可以编写测试用例，通过start_app打开指定应用，再执行对应的用例。

Q：Hypium是否支持选定模拟器进行测试？

A：支持，不管是模拟器还是真机，在user_config.xml指定设备的sn即可。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user_config>
    <environment>
        <!-- type: 设备连接方式,usb-hdc表示使用hdc命令控制设备(默认) -->
        <device type="usb-hdc">
            <!-- ip: 远端设备地址,ip和port为空时使用本地设备,非空时使用远端设备 -->
            <ip></ip> 
           <!-- port: 远端设备端口号 -->
            <port></port> 
            <!-- sn: 设备SN号列表,SN之间用分号";"分隔,sn字段为空时使用所有本地设备,非空时使用指定的sn设备 -->
            <sn></sn> 
        </device>
    </environment>
    <testcases>
        <!-- 指定测试用例目录，为空则默认设置为当前项目下的testcase文件夹 -->
        <dir></dir>
    </testcases>
    <resource>
        <!-- 指定资源目录，为空则默认设置为当前项目下的resource文件夹 -->
        <dir></dir>
    </resource>
    <!-- 默认为INFO，如需更详细信息可设置为DEBUG -->
    <loglevel>DEBUG</loglevel>
    <devicelog>
       <!--在测试用例结束后额外后拉取以下路径的日志到报告下-->
        <dir>/data/log/tee;/data/log/test</dir>
        <!--控制hilog日志等级，默认值为INFO-->
        <loglevel>DEBUG</loglevel>    
        <!--控制是否在拉取日志后设备端的日志，默认值为true-->
        <clear></clear>                
        <!--控制是否抓取设备日志，默认值为ON，OFF时候上述两个标签不生效-->
        <enable>ON</enable>            
    </devicelog>
</user_config>
```

Q：Hypium是否支持不输出日志？

A：框架会进行正常的日志打印，并会在测试工程的reports目录或者指定目录生成日志。但可以通过user_config.xml把日志等级调到最高（ERROR），并把设备日志关掉，从而减少报告内容。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<user_config>
    <environment>
        <device type="usb-hdc">
            <sn></sn>
        </device>
    </environment>
    <testcases>
        <dir></dir>
    </testcases>
    <loglevel>ERROR</loglevel>
    <devicelog>OFF</devicelog>
</user_config>
```

