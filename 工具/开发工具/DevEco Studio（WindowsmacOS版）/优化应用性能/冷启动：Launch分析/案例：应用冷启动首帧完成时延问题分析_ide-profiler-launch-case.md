# 案例：应用冷启动首帧完成时延问题分析

应用冷启动首帧完成时延是指从用户点击桌面应用图标离手开始，到应用进程首帧绘制结束的时间。本案例介绍如何找到应用冷启动首帧完成时延起止点，以及如何通过调用栈和trace信息分析应用运行逻辑，定位应用冷启动首帧完成时延超预期的原因。

应用冷启动分析基础功能请参考[Launch模板基本操作](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-launch)。

## 分析步骤

分析冷启动首帧完成时延类问题步骤如下：

1. 确认应用冷启动首帧完成时延起止点。
2. 框选应用冷启动首帧完成时延起止点位置，查看耗时是否超预期。
3. 若超过预期，根据调用栈和trace信息进一步确认问题点。

## 录制Launch模板数据

1. 连接设备后，点击应用选择框选择需要录制的应用，选择**Launch** 模板，点击**Create Session**或双击Launch图标即可创建一个Launch录制模板。
2. 创建模板后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/CAvJ1ykhSamqol9ecS_Gsw/zh-cn_image_0000002793023370.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=D13B27298936DAC8832E70EEC297E84D70B698D3780B3CD4D716E0B9646A5AB2 "单击放大")切换启动模式为![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/dbrm0KlJRBy11iQ-S5k77Q/zh-cn_image_0000002821823277.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1284258C0EFB87D181BAAC18BEF1FADE7D8B384ABC7CD8F2111484E352B4C46 "单击放大")手动启动。
3. 在工具控制栏中点击齿轮图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/AF1ucoJkQL-E5Y0CKCaP0g/zh-cn_image_0000002792863374.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=43737C3CFFDD9C4C2F68F6C29F4E99CD3BEAADA80DF02C9D44F05A33A61224CB "单击放大")后勾选Hitrace > multimodalinput。用于采集多模子系统的trace信息，这部分信息会包含硬件传递过来的离屏信号，即多模子系统收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/q5bpPsvyTyyiTH13unLuFg/zh-cn_image_0000002793023334.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84574AB75C0F6E6EFF01137007D5DDFD1D08AA48D4490CAB50FABCD3E8EF15D "单击放大")

4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/DPdt3dCrTfegvXOY5vXhLg/zh-cn_image_0000002821743295.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=774BCC4D339F0B3EF3B8E0E9258282FC405CA96BF167D05050E153E91BF4150F "单击放大")即开始录制。等待界面出现弹窗提示启动应用后，需要手动点击设备上的应用图标启动应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/0hD_KxuSS2KQzqzXqPJQVA/zh-cn_image_0000002792863376.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0794CF3465A423002164907863BAEDF9C0485F910F12FB8EBCE32954B4F514 "单击放大")

5. 待右侧泳道全部显示recording则表明正在录制中，等待应用冷启动结束后可以点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/ZpbKxm3OTA6zdqOaGLHzKg/zh-cn_image_0000002793023362.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C075CA21E15FE0BEEE1B5ABA1CB37FD2EBDD030D98BABFD4CF2B05B4E2D3112 "单击放大")

## 分析Launch数据

### 确认首帧完成时延起止点

**冷启动首帧完成时延起点确认：**

首帧完成时延起点是用户点击桌面应用图标离手的时刻，即多模子系统收到硬件传递过来的离屏信号的时刻。

由于离屏信号对应的trace点耗时较短且不方便记忆。因此，需要优先找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）来辅助定位首帧完成时延的起点位置。具体步骤如下：

1. 找到桌面进程收到点击离手事件的trace点（H:DispatchTouchEvent）。在Profiler面板点击搜索框选项区选择**Search Unit Data** 搜索泳道数据，在搜索框中输入H:DispatchTouchEvent后回车，通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/Se9CneXNS6yro73y3MuCKQ/zh-cn_image_0000002792863388.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6BB5ECBC0F1099EBF019D4B675C81169F722A3154B7B237F694D271FD641F2E "单击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/BISBLZIgQDW1fvpoixCk3A/zh-cn_image_0000002821743299.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0A41B06897F6CDED2A7C5715825AC5875E28646FE9589A5E5E7413912B5F47B "单击放大")按钮切换搜索结果，找到桌面进程泳道（ohos.sceneboard）中type=1（0：手指按下；1：手指抬起；2：滑动）的H:DispatchTouchEvent点并添加标记，为方便后续查找，可以通过双击标记，在弹出的标记属性框中修改标记描述为点击离手事件。该trace点就代表桌面进程收到点击离手事件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/F2yDbqO_QGmHlL-E03AW2Q/zh-cn_image_0000002792863384.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=75A1612F04EEBA6E1BDFEAEA80AA766A9DD9E28500E3622C099730383B5CC1D6 "单击放大")

2. 搜索多模子系统泳道（mmi_service）。点击搜索框选项区选择**Search Units搜索泳道** ，在输入框中输入mmi_service后回车，该泳道可能有多条，需要通过点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Ztn_MDBbTcq4LBX4NZtWbA/zh-cn_image_0000002821823301.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=38A5D592EAEBA58CF4C59B2F95D3C1AF7C4E8DDC1317BC48ED41535933A398EA "单击放大")或者![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/JwecDbhTQiaDVXudSX3WFQ/zh-cn_image_0000002821743297.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D8224A1163171DA8809439F21E9EBE4DFF2EDD0991051553DEE5281B42317A3 "单击放大")按钮切换搜索结果，找到包含trace片段的mmi_service泳道。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/pAIlhVKgQruXPHoJAswoQA/zh-cn_image_0000002792863368.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=2915800FDAC7188CB3ADF9C997419C473BE5DF4389B2FD3723273C4D602CCAF8 "单击放大")

3. 借助桌面进程收到点击离手事件trace点，继续定位多模子系统收到点击离手事件的trace点。

   在mmi_service泳道中找到位于点击离手事件标记位置前方的CPU Running条块（此段时间表示多模子系统正在运行），在该条块下方找到H:service report touchId:{id}, type: up（或H:service report pointerId:{id}, type: button-up）的trace点并添加标记，然后修改标记描述为首帧完成时延起点。该trace点代表的是多模子系统收到点击离手事件，即冷启动首帧完成时延的起点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/2ksNSZHpRtieiuwZqn2w3g/zh-cn_image_0000002821743287.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=36575C426431A83E9EC9700FEC8DDC8E0049026F8964FD44E7BD3CB15098C013 "单击放大")

**冷启动** **首帧完成** **时延止点确认：**

首帧完成时延止点是应用进程启动后收到的首个硬件垂直同步信号的时间点，即Render Service（统一渲染服务进程）将应用首帧渲染结果呈现到屏幕上的结束点。定位首帧完成时延止点具体步骤如下：

1. 找到应用进程启动后的首个垂直同步信号trace点H:ReceiveVsync，这个trace点代表应用的首帧开始绘制。选择应用进程子泳道，点击搜索框选项区选择**Search Unit Data** 搜索泳道数据，在输入框中输入H:ReceiveVsync后回车，找到第一个H:ReceiveVsync点。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/uYDiXyNZQqmSCBrrt051Rw/zh-cn_image_0000002793023364.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=09B572B2C9682954DF84BCDC1061F0071F85A3E82E063C049C247AC6B6122AFA "单击放大")
2. 应用进程启动后收到首个垂直同步信号时，会通知Render Service进程进行图形渲染，因此需要优先找到应用进程通知Render Service进程进行图形渲染的三个trace（H:FlushMessages > H:SendCommands > H:MarshRSTransactionData）。由于这三个trace耗时较短，不便查看，因此需要使用搜索功能来确定。框选H:ReceiveVsync trace点，点击搜索框选项区选择**Search Units Data**搜索泳道数据，在输入框中输入FlushMessages后回车。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Ydw2SEBMQJu45XLw70_tkw/zh-cn_image_0000002821823291.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=29844EDECFD874CBE99BE8089FEA87DB477140A527233478871113DAEA0C72DF "单击放大")

3. 找到trace点H:FlushMessages（代表绘制消息） 后，继续在该trace点下方逐层分析，先找到trace点H:SendCommands（代表发送绘制指令给Render Service进程进行图形渲染），在下方再找到trace点H:MarshRSTransactionData（代表发送了绘制指令），这3个trace点就代表应用进程通知Render Service进程进行图形渲染的流程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/LgKzmqszTEWoI5JH0Dg7Rg/zh-cn_image_0000002821743315.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A761D5B0B4BF104470E6373F92E6DD90CDCB65F6A86F29B665FD56377D4827D "单击放大")

4. 接着需要找Render Service进程收到应用进程首帧渲染通知的trace点，点击H:MarshRSTransactionData条块，"Slice Detail"区域可以查看该trace详情，包括trace名称、所属进程等。点击"Slice Detail"区域中Name后方跳转按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/cjlmyFqaQpWMPGF7sMvtWg/zh-cn_image_0000002821743289.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BBCBFA1EB35ADDE0510A57A51FBE42F74192CC327B00BB3381453A57036B110)跳转到render_service泳道的H:RSMainThread::ProcessCommandUni trace点并添加标记，然后修改标记描述为收到渲染通知。该trace点就代表Render Service进程收到应用进程首帧渲染通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/53w2IyfBS02AGFIXFXeEuQ/zh-cn_image_0000002792863378.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0517FCDF7B6C1F354230971108F63D5C632C4CE2B42029E37775B97CB8CD82 "单击放大")

5. 接着找到Render Service将应用首帧提交硬件上屏的trace点，该操作在Render Service送显线程（CompThread）中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入CompThread后回车，查找位于收到渲染通知标记位置后方的第一个H:CommitLayers并添加标记，然后修改标记描述为提交硬件上屏。该trace点代表Render Service将应用首帧提交硬件上屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/TxnP_-R7Ry6cw-Tmq-l9rQ/zh-cn_image_0000002793023360.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=269FD6592643331EC7614D938BE581E6B5020622F6F194E04F91CD5AE9775492 "单击放大")

6. 最后找到Render Service将应用首帧渲染结果呈现到屏幕上的trace点，该操作在PresentFence中完成。点击搜索框选项区选择**Search Units**搜索泳道，在输入框中输入PresentFence后回车，查找位于提交硬件上屏标记位置后方的第一个H:Waiting for PresentFence，该trace点代表Render Service将应用首帧渲染结果呈现到屏幕上，trace点的结束位置就是冷启动首帧完成时延的止点，在此处添加标记并修改标记描述为首帧完成时延止点。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/e9thUvrMTPGlr9m1RztjOQ/zh-cn_image_0000002821823293.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F62DEEF7085FB079DB3E14CE2B078B3CD84763E03334AC122E1211F24B55801 "单击放大")

### 案例：应用首页加载耗时较长导致应用冷启动首帧完成时延不达标

> 说明
>
> * 本案例基于应用进程启动过程中，在Ability的生命周期回调函数中做了耗时操作。
> * 预期冷启动首帧完成时延不超过600ms。

框选应用冷启动首帧完成时延起止点位置，通过框选区间的时间长度看出，冷启动首帧完成时延超过800ms，比预期的600ms长。

切换到应用进程Process泳道，查看主线程（线程号与进程号一致）的trace。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/mR0r04kbTBynae8s1rWc4g/zh-cn_image_0000002793023350.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E7A63D120500728D1BA811517878F28DF71B1F60D71E9EC248575F9CEF810A5 "单击放大")

下方详情区展示Details信息，包括trace名称、起始时间、持续时长。将持续时间（Duration）降序排序，可以看到主要耗时在H:void OHOS::AbilityRuntime::UIAbilityThread::HandleAbilityTransaction，该阶段主要是AbilityStage/Ability的启动生命周期在执行相应的回调。从这里可以看出，是因为AbilityStage/Ability启动生命周期的回调执行时间较长。接下来需要分析调用栈，通过调用栈分析回调执行时间长的原因。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/RrU9sl4hR6uKsusa1v0KVQ/zh-cn_image_0000002793023366.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB7D86D4C6F489D5E7927B92635063BE8460A2BE6C04C37C77B310B1E8BAAA1 "单击放大")

接着切换到ArkTS Callstack泳道分析ArkTS侧耗时函数。优先查看线程号与进程号一致的ArkVM子泳道（该泳道为主线程调用栈），可以看到ArkTS侧一些方法的耗时。从下图中可以看到ArkTS侧无函数执行，需要切换到Callstack泳道看ArkTS和Native混合函数调用栈。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/ITEXQEhNTTGEicK5FH1qRQ/zh-cn_image_0000002821743279.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F173F357E58240DA1CFE26CB77F470F1486A99D44461E4B7B01D53C9C077020 "单击放大")

最后切换到Callstack泳道，查看Callstack泳道的主线程（线程号与进程号一致）子泳道，查看下方Heaviest Stack区域，滑动观察权重占比最大的函数调用栈，定位到耗时主要是EntryAbility.ets文件下第79行代码引起，双击该栈帧可以直接跳转到源码文件的对应位置上。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/1lgJqyezSiOsHWOYS4Itjg/zh-cn_image_0000002821743281.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=19746D906057D424BC374776BFA1C796BE739C9CABB54EABEA9F028905DDC2BA "单击放大")

结合业务代码查看，可以看到是因为在EntryAbility.ets文件下onCreate()中做了耗时操作。耗时操作建议通过异步任务延迟处理或者放到其他线程执行，以降低主线程负载，缩短应用冷启动首帧完成时延。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/5Vp4Erf0TkSRDtMDIT16rA/zh-cn_image_0000002793023336.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=145DFB858543DB3AE00719745224B8D226B8D164EA60F5AE1926346EEE68099F)

更多应用冷启动优化方案，请参考[应用冷启动时延优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-application-cold-start-optimization)。

