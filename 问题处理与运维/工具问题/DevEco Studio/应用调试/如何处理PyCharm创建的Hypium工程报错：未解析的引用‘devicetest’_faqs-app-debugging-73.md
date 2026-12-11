# 如何处理PyCharm创建的Hypium工程报错：未解析的引用'devicetest'

## 问题现象

Python已安装4个Hypium离线包，使用PyCharm创建的DevEco Testing Hypium工程报错，显示"未解析的引用'devicetest'"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/mW-dLVtTQhOU-LPHDAdezg/zh-cn_image_0000002628409430.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DA08B9993F637AEC9FFF60C031DD37332FB076772C21A4E055C659D35125A1B "点击放大")

## 背景知识

* [DevEco Testing Hypium](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)是HarmonyOS平台的UI自动化测试框架，支持开发者使用Python语言为应用编写UI自动化测试脚本。
* Hypium安装对xdevice有依赖，优先安装xdevice。请参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)。

## 问题定位

查看当前创建项目Python解释器环境是否成功安装如下包：

xdevice；

xdevice-aosp；

xdevice-devicetest；

xdevice-ohos；

* 方式一：打开PyCharm点击"File">"Settings"在"Project:YourProjectName">"Python Interpreter"部分。查看已安装包如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/xogcT4s1QEesaamZRsOnVw/zh-cn_image_0000002658808697.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=44755FBDC4E10CC55F72BD71A835553198C1B20E85738AE7FE371513A17073BA "点击放大")

* 方式二：在PyCharm中，打开Terminal（底部工具栏的Terminal图标）PyCharm会自动引导到当前虚拟环境。通过pip list命令方式查看已安装包如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/p1f-NHl_Qiaz-2yGembd2Q/zh-cn_image_0000002628569336.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFE22F1E0E2EFAEB2C93B66235687272594C7E7116B27D9ACA40C66ED332B4A5 "点击放大")

## 分析结论

按照安装向导执行命令python -m pip install XXXX，xdevice包会被全局安装放置在Python安装目录下的Lib\site-packages文件夹中，未安装到当前项目配置的虚拟环境导致依赖引用未解析。

## 修改建议

xdevice包需要安装到当前项目配置的虚拟环境中，才能解析引用'devicetest'。

* 方式一：在当前项目配置的虚拟环境安装xdevice包。打开Terminal执行命令，以下版本号仅做示例，请以实际版本号为准： python -m pip install xdevice-5.0.7.200.tar.gz

  python -m pip install xdevice-devicetest-5.0.7.200.tar.gz

  python -m pip install xdevice-ohos-5.0.7.200.tar.gz

  python -m pip install hypium-5.0.7.200.tar.gz

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/J9yKT7mpQ-K-PH-mwxEwbQ/zh-cn_image_0000002658928655.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E54B48DF999186A5864EC355D36D02DE3F13917A75B97648F7D5E835B28568 "点击放大")
* 方式二：切换已经安装xdevice包的虚拟环境。 打开PyCharm点击"File" > "Settings"在"Project:YourProjectName" > "Python Interpreter"。右侧Python Interpreter下拉框中选择了已安装xdevice包的解释器，点击OK保存设置关闭窗口。PyCharm将会自动切换到选择的虚拟环境，并且所有包管理和运行配置都会基于这个新的解释器。

  > 说明
  >
  > 此时命令行查看方式需要重启PyCharm。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/NH_0qOYTSu-XVsilATirmw/zh-cn_image_0000002628409432.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E3585A9EE2F34E5B323B73512B7C5F9B110DC7425F64F7E71248910ED164989 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/KhwwOVAARSqnIcvNinWpww/zh-cn_image_0000002658808699.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=274E2112E51A6A8CEA6FC0C752176D674458F1402CC896D411800504E05AA7F6 "点击放大")

## 常见FAQ

Q：如何卸载xdevice？

A：cmd执行命令：python -m pip uninstall hypium xdevice xdevice-devicetest xdevice-aosp xdevice-ohos -y

