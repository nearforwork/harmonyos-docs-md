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
2. 打开hypium安装目录的下面文件夹：hypium-5.1.5.300.tar.gz\hypium-5.1.5.300\hypium\advance，发现的确没有pop_up_window_handler模块。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/YZO8MRTRQzmYWOevJUYijw/zh-cn_image_0000002658803279.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB8DE401D7EC2591222E201931BA938E45C4072262ED972A610ECC6DF166D8A1 "点击放大")

## 分析结论

5.1.5.300版本的hypium无pop_up_window_handler模块，导致在使用该模块时报错。

## 修改建议

通过DevEco Testing客户端场景化性能测试获取安装包。操作如下：

1. 进入DevEco Testing客户端-场景化性能测试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/2eiTIUCbQwqFYRm2YDRpRA/zh-cn_image_0000002628404020.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=581DB27621498CAA6B815998B7355B9F40294633EBF240897ED03D0CFD30A76B "点击放大")

2. 选择自定义场景测试，点击获取安装包后，出现新的文件夹目录： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/FPQnEoSRTnC3GkiOP_RJeA/zh-cn_image_0000002628563920.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF6D184152AC34FE21EC7245EBE2B6A75A9DD66390177AE6CAAF58F9B4C1524D "点击放大")

   hypium-6.0.1.20b0.tar.gz中存在pop_up_window_handler模块：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/6xcY7FXlScG2yaYPbfZIBA/zh-cn_image_0000002658923235.png?HW-CC-KV=V1&HW-CC-Date=20261230T011926Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A3F889FCF7D3CB82AE266566089CF76A7BF89D5A19FD755ABCB6C875DF62F6 "点击放大")
3. 根据[自定义性能脚本测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-perf-python-guidelines)重新安装hypium并运行自定义性能Demo。

## 常见FAQ

Q：基于[应用UI测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines)执行测试用例，报错ModuleNotFoundError: No module named 'telnetlib'。

A：检查Python版本是否是3.10版本，其他版本可能会出现兼容性问题。

## 总结

自定义性能脚本测试（基于Python）需要hypium_perf能力，目前需要使用DevEco Testing客户端获取安装包，并按照[自定义性能脚本测试（基于Python）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-perf-python-guidelines)指导进行构建性能脚本。

