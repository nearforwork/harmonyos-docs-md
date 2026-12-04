# 如何确认延迟任务WorkSchedulerExtensionAbility回调方法onWorkStart、onWorkStop实现是否正确、是否可以成功回调

延迟任务申请成功之后，需要等到条件满足后才可以执行延迟任务回调，为了快速验证延迟任务回调功能是否正确，可以通过以下hidumper命令手动触发延迟任务执行回调。

```powershell
hdc shell hidumper -s 1904 -a '-t com.hmos.workschedulerdemo MyWorkSchedulerExtensionAbility'
```

com.hmos.workschedulerdemo、MyWorkSchedulerExtensionAbility需要替换为需要查询应用的bundleName和abilityName。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/dN1cYiNdQ4OlJkB3NrvDxQ/zh-cn_image_0000002654835179.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=4438CBB45C2411865A7E2BAB5C3601A7F67D9F74C98635AC569E69DF69BDAB06 "点击放大")

