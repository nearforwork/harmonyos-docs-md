# 滑动过程流畅

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP_LIST_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP_LIST_FLING滑动泳道为例，泳道的终点（如图标记2）。 其他滑动泳道标记如下：

  H:APP_SWIPER_SCROLL

  H:WEB_LIST_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/6enqhTwOS5Ot5TE6Faw5lg/zh-cn_image_0000002838711633.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4ABF708ADD2D027DBAEB37D4CB41A97C03236477736BFFCFAA31F47F12B2527)

* 查找滑动泳道：H:APP_LIST_FLING，如果是web页面，找H:WEB_LIST_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/d8anSn4pQSWoJTGiUwY2Ow/zh-cn_image_0000002810431706.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=162C4B62654297A903DE6CE1BC9538A9778461CF0100F0D048615D3B1D5F8D72)

* 每帧标准时长(ms)：1000ms/刷新率。 总时长(s)：在以上泳道时间范围内，总时长 =【最后一个"H:Waiting for Present Fence xxxx" 时间（如图标记2）】 - 【第一个"H:Waiting for Present Fence xxxx" 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/5JXMDK5PRMSHCaon9Lqypg/zh-cn_image_0000002810591702.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4091EEEA994B7D2C46E872411A9E57EAABFE7959ED8C037EC96D1886909EA38)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/GA2hk-RiSOOsoGN9cQ-rrA/zh-cn_image_0000002838711629.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A95CB1316F7536CC06CE5860481F823E844BAB36138C30E8033029342415950)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 * 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。

