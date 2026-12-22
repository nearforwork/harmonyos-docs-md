# 堆栈可视化

在native调试窗口中，点击**Layout Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Dh1U3aNATF-RKUAKMNfuOw/zh-cn_image_0000002810592134.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=46E7CCB3C70A896FD1A0E6730A681B8EAA46D51DAE7913CB113E2E14A6FCEF4E)，勾选**Parallel Stacks**，打开并行栈视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/7QZYHV9iRqe1GieTJxtlDw/zh-cn_image_0000002810432140.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D18E31CA48AF48E47C429110E4EAE5E1E7784413452A81ED614CFE410C43DE1)

在程序停下时，并行栈视图可以同时展示多个线程的调用栈信息，合并重复调用栈，帮助您更好地理解程序的并发执行情况，以及发现潜在的多线程问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/2yUSd6SMTIKvNKmMeauvNQ/zh-cn_image_0000002810592136.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=50A2E2790EA274B839514853EB51270363F50B2F9988300FF961955094C56E1B)

## 调用栈跳转

您可以在视图上对某一个调用栈双击来跳转到对应堆栈，Frames页签中会随之跳转，此时可以查看该堆栈的变量等信息。

## 线程信息查看

在多个线程合并的位置处悬停鼠标，可以显示这些线程的具体信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/96znux8CSmCiEUsVhjNLqg/zh-cn_image_0000002838712069.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=14B77E598685F6238EDFDE3677A0108BFB0E24045B9DC9707935C0E8881ABB98)

