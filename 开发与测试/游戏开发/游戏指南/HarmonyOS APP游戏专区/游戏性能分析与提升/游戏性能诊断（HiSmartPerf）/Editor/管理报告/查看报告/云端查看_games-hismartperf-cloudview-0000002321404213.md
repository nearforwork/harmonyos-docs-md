# 云端查看

将本地测试报告上传至云端后，团队账号可共同查看测试报告。
> 说明
>
> 测试报告中的**CPU trace**数据不支持上传云端。

## 上传报告

不同的[上传云端设置](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289#section54291923471)，上传操作有所不同：

* 若选择"自动上传"至云端，测试报告生成后将自动上传至云端指定的团队和项目下。
* 若选择"询问上传"至云端，您可在报告生成后弹出的窗口中指定团队和项目，或点击"+"前往HarmonyOS 开发者中心[创建项目和应用](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020#section05061127182614)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/23lLLcNHS7izj9yWOnbtvQ/zh-cn_image_0000002382054409.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF14B9A3ECAC0FF03302B0760CE781E1705BC5F933025C6545B5268C3266C78C)
* 若选择"不上传"至云端，您可在报告列表中，点击报告右侧的"上传"图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/QHcX_ZjiR8KeJXyFlCbTiA/zh-cn_image_0000002815776981.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE75E5961BA4322CD09102852EC792E3107A9B6CE7D31915FAF02212439BF7D7)

  在弹出的窗口中选择归属团队和归属项目，或点击"+"前往HarmonyOS 开发者中心[创建项目和应用](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020#section05061127182614)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/hcPfCB_6TfC2aSKRPaOCNA/zh-cn_image_0000002382054405.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ACD4571172755DCFCB7B60BD117D57A82D2C5B77B932DA528674DA225511531)

## 查看报告

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)， 选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/bZ-VLdEHRG603DLknGKEpg/zh-cn_image_0000002766534402.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=119D5301C8FEBBD0FBEE56E400D06F59205A7370C2C99A27DFE911321A6A3741)，在筛选列表选择需要查看报告的游戏。
2. 选择"质量和运维 > 游戏性能调优 > HiSmartPerf"，在"数据管理"页签下，您可以根据筛选条件查看已上传的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Z_Odo7GmTy23ynEmUuwZRA/zh-cn_image_0000002795814369.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCBBCE433432B77DDA4A8F815C80D2228A8E4662A96C8A527FF338204BC26EEB)

3. 在测试报告详情页，您可以点击页签查看数据项，数据项的详细解析请参见[数据解析](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-system-data-0000002321404217)。为了方便您对齐报告上、下曲线图的数据，您可以：
   * 随意悬停在任一曲线图的任一时间点查看数据，所有曲线图均会随之显示该时间点的数据，这样方便您纵向对比同一时间点的数据。
   * 左键点击任一曲线图的任一时间点，曲线图在该时间点会出现一条固定实线，您可以与悬停在其它时间点的数据进行横向对比。若想取消固定实线，您可以右键点击曲线图。
   * 框选任一曲线图的任一区间的数据后，支持展示该区间数据的平均值。
   * 拖动任一曲线图下方的时间轴，所有曲线图的时间轴随之变动。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/5NpeeyLRRhKQk0TzALPtoA/zh-cn_image_0000002382174109.png?HW-CC-KV=V1&HW-CC-Date=20261229T054033Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FB3F12667E93C359E69F20C192B980EA44E7285F2EC3396091E2C6CF09021EC)

