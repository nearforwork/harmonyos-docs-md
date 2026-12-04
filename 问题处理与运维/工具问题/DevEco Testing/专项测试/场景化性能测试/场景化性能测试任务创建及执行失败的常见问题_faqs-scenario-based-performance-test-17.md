# 场景化性能测试任务创建及执行失败的常见问题

## 问题现象

pycharm中运行官网的Demo，hypium版本是5.1.5.300，提示如下错误：

```py
from hypium.advance.pop_up_window_handler import PopWindowService
ModuleNotFoundError: No module named 'hypium.advance.pop_up_window_handler'
```

## 背景知识

[自定义性能脚本测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-perf-python-guidelines)：支持开发者使用Python语言为应用编写自动化测试性能脚本，在DevEco Testing提供的场景化性能测试进行性能指标检测并查看测试报告。本指南主要介绍性能测试脚本的开发。

## 问题定位

1. 根据报错hypium.advance.pop_up_window_handler import PopWindowService ModuleNotFoundError: No module named 'hypium.advance.pop_up_window_handle，推断当前hypium框架中没有pop_up_window_handler这个模块。
2. 打开hypium安装目录的下面文件夹：hypium-5.1.5.300.tar.gz\hypium-5.1.5.300\hypium\advance，发现的确没有pop_up_window_handler模块。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/YZO8MRTRQzmYWOevJUYijw/zh-cn_image_0000002658803279.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C75D1624FBAD6C2B229716CF0DD55473A3A307AAD855AF58A123A7D8CEEF815 "点击放大")

## 分析结论

5.1.5.300版本的hypium无pop_up_window_handler模块，导致在使用该模块时报错。

## 修改建议

通过DevEco Testing客户端场景化性能测试获取安装包。操作如下：

1. 进入DevEco Testing客户端-场景化性能测试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/2eiTIUCbQwqFYRm2YDRpRA/zh-cn_image_0000002628404020.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D2A70F8695296DC85A347F8169BBEF70EFB1D03530E20A3683E86BDF037D51 "点击放大")

2. 选择自定义场景测试，点击获取安装包后，出现新的文件夹目录： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/FPQnEoSRTnC3GkiOP_RJeA/zh-cn_image_0000002628563920.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=02DFF50CC3CAE2DC70BDCDE11A9BF57A30F79A9E75C0AB09334401D8A1D68279 "点击放大")

   hypium-6.0.1.20b0.tar.gz中存在pop_up_window_handler模块：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/6xcY7FXlScG2yaYPbfZIBA/zh-cn_image_0000002658923235.png?HW-CC-KV=V1&HW-CC-Date=20261119T014904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0828B9985F5A8F94E92320515506C2023E6D2A1CFEBED5ADD7EB539784DB7B15 "点击放大")
3. 根据[自定义性能脚本测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-perf-python-guidelines)重新安装hypium并运行自定义性能Demo。

## 常见FAQ

Q：基于[应用UI测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines)执行测试用例，报错ModuleNotFoundError: No module named 'telnetlib'。

A：检查Python版本是否是3.10版本，其他版本可能会出现兼容性问题。

## 总结

自定义性能脚本测试（基于Python）需要hypium_perf能力，目前需要使用DevEco Testing客户端获取安装包，并按照[自定义性能脚本测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-perf-python-guidelines)指导进行构建性能脚本。

