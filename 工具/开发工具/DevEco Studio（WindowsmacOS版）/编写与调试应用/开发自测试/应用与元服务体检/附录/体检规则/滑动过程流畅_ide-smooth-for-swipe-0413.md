# 滑动过程流畅

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP_LIST_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP_LIST_FLING滑动泳道为例，泳道的终点（如图标记2）。 其他滑动泳道标记如下：

  H:APP_SWIPER_SCROLL

  H:WEB_LIST_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/e1O2krJcQ0WchkSn4xHt6A/zh-cn_image_0000002793022476.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECC5262259444211ED1701BB8C08C392BE5FDA07E6F764D3DF70E17ADC4DC55C)

* 查找滑动泳道：H:APP_LIST_FLING，如果是web页面，找H:WEB_LIST_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/V0a5Qy0NSXKDv7j3_M90bQ/zh-cn_image_0000002821742425.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF70FBB716357A557A38268A442A51B036FDEC234FA3495F994249A49F55D03C)

* 每帧标准时长(ms)：1000ms/刷新率。 总时长(s)：在以上泳道时间范围内，总时长 =【最后一个"H:Waiting for Present Fence xxxx" 时间（如图标记2）】 - 【第一个"H:Waiting for Present Fence xxxx" 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/Yq2LCUiGTMaLpITPvLn0ZA/zh-cn_image_0000002821822417.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=46D59BBBCE9105CB36D0B8F2A30F60CA1DAA8AC5A502313FBF953290B244AB63)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/9MwKd-sJTyG2RlR0lC3EVw/zh-cn_image_0000002821822419.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DCF720C8A9DD0E6A6096F35806C514C442179C6CE6C4E6FB393C72D7F700098)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 * 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。

