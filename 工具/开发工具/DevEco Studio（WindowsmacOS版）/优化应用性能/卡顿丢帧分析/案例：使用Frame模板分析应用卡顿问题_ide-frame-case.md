# 案例：使用Frame模板分析应用卡顿问题

本案例介绍如何判断应用存在卡顿帧，再通过调用栈和Trace信息分析应用运行逻辑，找出应用卡顿的原因。

应用卡顿分析基础功能请参考[Frame分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame)。

## 分析步骤

分析应用卡顿类问题步骤如下：

1. 确认是否存在卡顿帧。
2. 若存在卡顿帧，根据调用栈和Trace等信息进一步确定问题点。

## 分析Frame数据

### 分析应用是否存在卡顿

1. 框选Frame泳道，窗口下方的**Statistics**区域中会以进程维度对选定时间段内的Frame信息进行统计，当Jank Count大于0时，说明存在卡顿帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/rlnubHKYS52rurJ7eN3ejA/zh-cn_image_0000002793023586.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=152E83E725D106977F17C9DB4A3FEB83AC2C7B50183C79B07CA89CFB2B8EAD49 "单击放大")

2. 找到**Statistics** 区域中存在卡顿帧的进程，点击进程名称后方跳转按钮，跳转到**Frame List**区域。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/xoyEqBfWQXi7HtXukZakYw/zh-cn_image_0000002793023588.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE6030673C350D123225CFF7DA177F10F0B5EA957AADB58E0250A0C7E2B675F "单击放大")

3. Frame List区域会展现该进程对应的Frame列表。在Frame List区域中对卡顿丢帧类型（Jank Type）进行升序排序，单击Frame List页签中任意一卡顿帧，直接跳转到该帧且泳道上该帧被反选。

   > 说明
   > * 在带**RS Frame** 和**App Frame**标签的子泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。
   > * AppDeadlineMissed：App侧的卡顿。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/omxLWH69RXCfdxMagJiI4A/zh-cn_image_0000002821743523.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=32FF7B3DD2EF956DB57E531FF545A90C0DF388FDD6B4605F46A3C82F5DDF0C5D "单击放大")

4. 点选该卡顿帧，窗口下方的**Details**区域中显示卡顿帧的关键信息。右侧应用进程前方跳转按钮可以跳转到应用进程Trace。

   * Expected Duration：一帧绘制的期望耗时。与fps的大小有关，如fps为120，对应的Vsync周期为8.3ms，即App侧/Render Service侧的帧耗时，一般需要在8.3ms以内。
   * Actual Duration：一帧绘制的实际耗时。

   如下图，可以看到该帧的期望耗时为8ms 330μs，实际耗时为44ms54μs，远远超过了期望耗时，因此被识别为卡顿帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/saadea5fTua3mue0xO6SmA/zh-cn_image_0000002821743535.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=71BADA4611BE000031B33897491A7ED163314F74A373EA08D2C337F7BCA74B68 "单击放大")

5. 框选该异常帧时间范围，结合**ArkTS Callstack** 泳道、**Callstack** 泳道和**Trace**等信息进一步分析异常点。

### 案例：分析应用卡顿原因

1. 找到并框选要分析的异常帧，查看**ArkTS Callstack**泳道分析ArkTS侧耗时函数。优先查看主线程调用栈，即线程号与进程号一致的ArkVM子泳道。可以看到ArkTS侧一些方法的耗时。
2. 查看下图调用栈，除(program)外，其他调用栈耗时小于一帧绘制的期望耗时8.3ms（被调优的设备fps为120），因此该卡顿帧主要分析调用栈(program)的耗时。

   (program)代表程序执行进入纯Native代码阶段，该阶段无ArkTS代码执行，也无ArkTS调用Native或者Native调用ArkTS情况，一般很难通过这里分析出有效的信息，需要切换到Callstack泳道看具体的调用栈信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/dIV2ooQQQsmftrKgqeHOuQ/zh-cn_image_0000002821823541.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5588540EC0C002B198E780C7946227123BB39EF1CEF7B99A9DD49D7C15FBF79 "单击放大")

3. 切换到**Callstack**泳道，查看Callstack泳道的主线程（线程号与进程号一致）子泳道，滑动观察下方Heaviest Stack区域"%"列中占比最大的函数调用栈，Category中亮色代表开发者调用栈，灰色代表系统调用栈，可以看出下图中耗时主要在系统侧的so，无法识别具体异常原因，接下来进一步分析应用进程Trace。

   > 说明
   >
   > 也可通过底部的"Call Trees"选择框来隐藏系统调用栈，减少干扰信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/k-45_652Q8eP3W3zweMsSw/zh-cn_image_0000002793023592.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2C15589C8ED53EA229EE39B12992216C5AE18B53E36C2268E0A8A9D7CFBEDA9 "单击放大")

4. 切换到应用进程Process泳道，查看主线程（线程号与进程号一致）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/u2Rusj40SyeOvCnfHT6ipw/zh-cn_image_0000002821823531.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAE7D3AE666B65AE2123428370CC838A82628DE35AB3E2FBDDF4B5D3015385A2 "单击放大")

5. 窗口下方详情区可查看到Trace统计信息列表，逐层展开耗时最长的Trace，定位到主要耗时是在3次H:CreateImagePixelMap。接下来进一步分析这3次H:CreateImagePixelMap耗时的原因。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/nC1vH1U5Rpm2WEn4EY223Q/zh-cn_image_0000002792863624.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=41D8DEE4858D0A41CD498BF32D035C9ED600108A50A5E864D201B4665035D1A3 "单击放大")

6. H:CreateImagePixelMap和图片加载相关，再结合业务代码查看，可以看到是因为同步加载网络图片，建议修改为异步加载。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/SbiO-OT9TqKkeS8JofPgQQ/zh-cn_image_0000002793023598.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=74D831ED3406DA4B525DE927ADE221D2392E56EEA94AC06FAE457CE31C040C82 "单击放大")
   > 说明
   >
   > 一般情况下，图片加载流程会异步进行，以避免阻塞主线程，影响UI交互。不建议图片加载较长时间时使用同步加载。

