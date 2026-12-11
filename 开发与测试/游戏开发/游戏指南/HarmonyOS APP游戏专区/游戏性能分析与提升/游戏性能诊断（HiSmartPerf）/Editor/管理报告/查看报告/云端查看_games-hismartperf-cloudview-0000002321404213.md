# 云端查看

将本地测试报告上传至云端后，团队账号可共同查看测试报告。
> 说明
>
> 测试报告中的**CPU trace**数据不支持上传云端。

## 上传报告

不同的[上传云端设置](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-setting-0000002321517289#section54291923471)，上传操作有所不同：

* 若选择"自动上传"至云端，测试报告生成后将自动上传至云端指定的团队和项目下。
* 若选择"询问上传"至云端，您可在报告生成后弹出的窗口中指定团队和项目，或点击"+"前往HarmonyOS 开发者中心[创建项目和应用](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020#section05061127182614)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/23lLLcNHS7izj9yWOnbtvQ/zh-cn_image_0000002382054409.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=94B29F6D4CA42AB96C6A8D4EDAF644A8B0A094DECCC7CF16B8A936C760128EAF)
* 若选择"不上传"至云端，您可在报告列表中，点击报告右侧的"上传"图标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/QHcX_ZjiR8KeJXyFlCbTiA/zh-cn_image_0000002815776981.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=284842458FEDF713BE90D750DBA0A2F42D3F5AE04E8090A33D675874910D82DB)

  在弹出的窗口中选择归属团队和归属项目，或点击"+"前往HarmonyOS 开发者中心[创建项目和应用](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-preparation-0000002286788020#section05061127182614)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/hcPfCB_6TfC2aSKRPaOCNA/zh-cn_image_0000002382054405.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=832C99D0857A7EA284FAD3C4BF3DFB853BD75312441A16BDFA71471CF9278948)

## 查看报告

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)， 选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/bZ-VLdEHRG603DLknGKEpg/zh-cn_image_0000002766534402.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5FADCADF88522773AEDE146BF7AE1746A02B060E19D78EB1696608EE0597A2F)，在筛选列表选择需要查看报告的游戏。
2. 选择"质量和运维 > 游戏性能调优 > HiSmartPerf"，在"数据管理"页签下，您可以根据筛选条件查看已上传的报告。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Z_Odo7GmTy23ynEmUuwZRA/zh-cn_image_0000002795814369.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=793B0F863ED4150AEB4264906B41A41A96F9886D251EEC79CF8F38665192C1BD)

3. 在测试报告详情页，您可以点击页签查看数据项，数据项的详细解析请参见[数据解析](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-system-data-0000002321404217)。为了方便您对齐报告上、下曲线图的数据，您可以：
   * 随意悬停在任一曲线图的任一时间点查看数据，所有曲线图均会随之显示该时间点的数据，这样方便您纵向对比同一时间点的数据。
   * 左键点击任一曲线图的任一时间点，曲线图在该时间点会出现一条固定实线，您可以与悬停在其它时间点的数据进行横向对比。若想取消固定实线，您可以右键点击曲线图。
   * 框选任一曲线图的任一区间的数据后，支持展示该区间数据的平均值。
   * 拖动任一曲线图下方的时间轴，所有曲线图的时间轴随之变动。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/5NpeeyLRRhKQk0TzALPtoA/zh-cn_image_0000002382174109.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E79575D52726C4E95219B4E291B8916745B126A6F66EE69A239EE5BC395917C)

