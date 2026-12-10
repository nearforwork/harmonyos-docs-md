# 测试验证收益

动态渲染SDK通过获取和汇总系统和游戏状态信息，识别玩家所处的环境和游戏场景，例如玩家挂机场景（如静置挂机、运动挂机）、环境光昏暗场景、系统组件（如虚拟键盘）覆盖游戏画面、物体（如手掌）覆盖游戏画面等场景。

SDK返回针对这些场景的分辨率、帧率和屏幕亮度建议，由游戏引擎根据建议调整渲染分辨率、渲染帧率和屏幕亮度，以降低游戏发热，提升玩家手机续航。

## 测试游戏

* 测试优化后游戏场景的功耗、性能。
* 测试游戏整体的稳定性、安全性、兼容性。

## 验证优化收益

验证整个游戏优化收益的步骤如下：

1. 获取**底电流** 。请把游戏优化场景截图当手机桌面壁纸，关闭手机所有的后台任务，调整屏幕亮度至最高并保持亮屏，由此测出无游戏运行时的系统底电流。 说明
   >
   > 因系统功耗影响因素较多，尤其是显示功耗影响较大，因此在收益测试过程中可以选择排除干扰。
2. 使用开源性能工具，例如[游戏性能诊断（HiSmartPerf）](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-0000001873208929)，分别抓取整个游戏优化前、后的数据指标。请保持相同配置项、使用相同场景进行优化前、后的对比测试，抓取并填写[游戏优化效果验收报告](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20261026165858.31785174695227917899468377456464:50001231000000:2800:4F712516E4E29CCE7DD1B28603A4597D78FF3FC7B7BDDDD8A0D9E58D31A5ED98.xlsx?needInitFileName=true)中的数据指标。您可以优先选取**性能** 和**功耗** 相关指标作为主要测试指标，**CPU** 、**GPU** 、**DDR**相关指标作为参考数值。
3. 验收报告将会自动计算优化后的效果和收益。优化差异/效果计算公式如下：

   |优化数据||计算公式|
   |:---|---------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |优化差异绝对值||![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/XEScd-UjRleY8XaAOlscgw/zh-cn_formulaimage_0000002678415895.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DBD678C78DE53A6B697E3D2BB7E9AD73281FA82141389C430E2523019B78026)|
   |优化效果|帧率|-|
   |优化效果|功率/电流|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/x6bwhiy0Qe--9D41GrrsbQ/zh-cn_formulaimage_0000002648176294.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=365D0195745F81D380754993C9E21DF6F03A90E2CD70ED01219A22A8C287740E)|
   |优化效果|单帧功率|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/V5O_uxCeRpexlTCjaxZ4eg/zh-cn_formulaimage_0000002678415897.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=C48066AE77C8ED3CC886FB8D8247719A984775F126FE5D4A997A01D8A3818688 "点击放大")|
   |优化效果|CPU、GPU、DDR核心参数|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/dsGAWG4RQRyLpDnXxmjNsA/zh-cn_formulaimage_0000002648176296.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=21BD884E301D2845FBA168951268034DE078C4EB0B8C7C12494FC194BD374CAC)|

