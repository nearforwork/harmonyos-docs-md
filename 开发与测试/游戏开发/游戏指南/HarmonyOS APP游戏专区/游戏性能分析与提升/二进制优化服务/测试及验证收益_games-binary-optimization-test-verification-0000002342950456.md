# 测试及验证收益

二进制优化主要优化SoC系统级芯片、DDR，优化后的效果体现在游戏过程中手机性能、功耗。游戏完成二进制优化后，您可以测试游戏、验证优化收益。

## 测试游戏

* 测试优化后游戏场景的功耗、性能。
* 测试游戏整体的稳定性、安全性、兼容性。

## 验证优化收益

验证整个游戏优化收益的步骤如下：

1. 获取**底电流** 。请把游戏优化场景截图当手机桌面壁纸，关闭手机所有的后台任务，调整屏幕亮度至最高并保持亮屏，由此测出无游戏运行时的系统底电流。 说明
   >
   > 因系统功耗影响因素较多，尤其是显示功耗影响较大，因此在收益测试过程中可以选择排除干扰。
2. 使用开源性能工具，例如[HiSmartPerf-Editor](https://developer.huawei.com/consumer/cn/doc/games-guides/games-hismartperf-tool-0000002287085461)，分别抓取整个游戏优化前、后的数据指标。请保持相同配置项、使用相同场景进行优化前、后的对比测试，抓取并填写[游戏优化效果验收报告](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20261026165840.36265756952901192162456301193237:50001231000000:2800:6979C454D4AC63B1544DBF6933DCCF3F31936F98C323DB88E672CF3001761DBA.xlsx?needInitFileName=true)中的数据指标。您可以优先选取**性能** 和**功耗** 相关指标作为主要测试指标，**CPU** 、**GPU** 、**DDR**相关指标作为参考数值。
3. 验收报告将会自动计算优化后的效果和收益。优化差异/效果计算公式如下：

   |优化数据||计算公式|
   |:---|---------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |优化差异绝对值||![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/8YlAm_ryRhulo_zXKXy_jw/zh-cn_formulaimage_0000001587508949.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DCE3ACA2CEE2996D1AC7317B89EA26CB0E6E9CCACB4B2AA2236EF7A93FDB8A3)|
   |优化效果|帧率|-|
   |优化效果|功率/电流|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/IC8-or4EQzCh22VIaKEDjA/zh-cn_formulaimage_0000001530025754.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D778D6B8B3E69DB5F08514EFA66CD758A27C26B65E00E2E119369708AB22910)|
   |优化效果|单帧功率|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/14hc1YttR06-MdJK9zDdRA/zh-cn_formulaimage_0000001530349222.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CC78D841924A23F498747F8B84E3CABCC19FEC114A8E7EF822FFC9D66A69FB2 "点击放大")|
   |优化效果|CPU、GPU、DDR核心参数|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/lmZsebICSyiowUxMyISILw/zh-cn_formulaimage_0000001580070141.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D64F731CD294887CE54A12698EB3766F38DBC5594529139EE7C49881AF370DD)|

