# 查看App Killed（应用终止）日志

从DevEco Studio 6.0.2 Beta1版本开始，提供**AppKilled** 窗口，用于查看设备上应用终止的相关信息，包括应用异常退出的时间、进程名、是否前台应用、异常退出原因，点击**recordId**可以查看详细的FaultLog信息。

如需对问题进行排查处理，请参考[App Killed（应用终止）检测](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/appkilled-guidelines)。
> 说明
>
> 2in1、Tablet设备不支持查看APP_INPUT_BLOCK和THREAD_BLOCK_6S类型的数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/3JRqjPw6Q8-EXFPUJWT1qg/zh-cn_image_0000002821743511.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C66E003685753951F09F2E459E4F0DECC7D0CA0869532A65148DE2130A8B81)

支持按设备、应用和异常原因对信息进行过滤。从26.0.1版本开始，新增按类型批量过滤和按时间范围过滤。将不同的异常退出原因分为三大类，用户主动行为类、系统管理类和应用异常/崩溃类，点击大类名称可以全选该类别下的所有类型，默认会选择系统管理类和应用异常/崩溃类。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/NcM8FvVlSumYCOCeU9xSmg/zh-cn_image_0000002792863608.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A822EDC0D206BDC729021190D050F5B6589120BA19184CAFA0EF7F1CB3B3C03)

当设备产生新的异常退出记录时，DevEco Studio会弹出消息提示框，点击**Jump to Log**即可跳转至AppKilled窗口查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/txsAPlwFTA6tgVR_4ypSMQ/zh-cn_image_0000002821743515.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=F053C68E24D2473E76C5C98BAAA1396F0C3B44BDC7F4D87670B4EB92E97E194D)

