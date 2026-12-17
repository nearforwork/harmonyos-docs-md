# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/CJWeSjCoTuOu3Njkay6YDw/zh-cn_image_0000002821823051.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FF99B6045EBB5D1217C62A24CE9EC94494AFEE23E9FF381600AA4198CB904A9)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/jve6dtmoTqSV1XG4SCN03A/zh-cn_image_0000002821743049.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=52F47290E50109CBEC64F36A730C312C08DA59AD67ED44CDD50B0F925CC156E8)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/VafyjmU3SB6_aU8IctwOLg/zh-cn_image_0000002821823047.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AE1EAF2DBD1259D9AFBD40CD0098A09FABEAAAD4AA36848C88B716EDDCC0997)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/cRzOKE9jTsaWtgdDHtOCzQ/zh-cn_image_0000002793023100.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B889A20A5774ED5FCC708EF1462E20710607FBEA5D06216AC4C44BBACB3673D)

