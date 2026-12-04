# 查看异步函数堆栈

从DevEco Studio 5.1.1 Beta1版本开始，开发者可通过打开异步堆栈跟踪开关、设置异步调用链深度来跟踪异步函数调用的顺序。
> 说明
>
> * 异步堆栈跟踪开关为全局设置，开启后所有工程都生效。
> * 修改异步堆栈跟踪开关或异步调用链深度后，需要重新启动调试或启动新的调试会话才会生效。
> * setTimeout函数异步堆栈不生效。
> * 异步堆栈不展示变量列表。

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build, Execution, Deployment > Debugger > Async Stack Traces(ArkTS)** 。
   * 勾选**Enable async stack traces**打开异步堆栈跟踪开关。
   * 设置异步调用链深度**Async call chain depth**大于0，才能在调试堆栈时展示调用链对应层数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/WFYDyK9ZQb2_dPBnqRLSPg/zh-cn_image_0000002821743833.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0814DB58A83ED0AAF221BE4C9F8A8DD3839754B0DC90DD9F918E4255B2FFCED)
2. 在异步调用链中设置断点，启动调试，命中断点后，堆栈列表将展示对应调用链层数。如果实际的调用链层数比设置的异步调用链深度小，则只展示实际调用链层数。每个异步调用链以**Async call from** 分隔，后面是调用函数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/cHgZcoPaTeiJQldRcWOp1w/zh-cn_image_0000002821823839.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=DAC12AE05AC5065C096DB21220FD6D59D257D863BCE02113C87EDEE1CDB16214)

