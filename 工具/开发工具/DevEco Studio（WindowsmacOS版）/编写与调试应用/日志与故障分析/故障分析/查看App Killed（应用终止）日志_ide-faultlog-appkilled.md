# 查看App Killed（应用终止）日志

从DevEco Studio 6.0.2 Beta1版本开始，提供**AppKilled** 窗口，用于查看设备上应用终止的相关信息，包括应用异常退出的时间、进程名、是否前台应用、异常退出原因，点击**recordId**可以查看详细的FaultLog信息。

如需对问题进行排查处理，请参考[App Killed（应用终止）检测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appkilled-guidelines)。
> 说明
>
> 2in1、Tablet设备不支持查看APP_INPUT_BLOCK和THREAD_BLOCK_6S类型的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/YsKUJuP-RlmmIe0ktQb3pA/zh-cn_image_0000002821743511.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=166EDE420EF9A2FB2FA673FE3F3D875F1F1264A7CB8A472011A0024E17CF6B85)

支持按设备、应用和异常原因对信息进行过滤。从26.0.1版本开始，新增按类型批量过滤和按时间范围过滤。将不同的异常退出原因分为三大类，用户主动行为类、系统管理类和应用异常/崩溃类，点击大类名称可以全选该类别下的所有类型，默认会选择系统管理类和应用异常/崩溃类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/cSSvSim8SSSvRRMalG8YxQ/zh-cn_image_0000002792863608.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=5393A998D427ABDCC88B7A8B925FF86CC13DCE12F1ABF353413FC5CB3FE90CCA)

当设备产生新的异常退出记录时，DevEco Studio会弹出消息提示框，点击**Jump to Log**即可跳转至AppKilled窗口查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/DTkT64YsSiGUI9Xs6DvAfg/zh-cn_image_0000002821743515.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=52D94C8EB20BECA5E68776B85FEA1F1BBB8D34BC8EA62F518A30E2526FEA336F)

