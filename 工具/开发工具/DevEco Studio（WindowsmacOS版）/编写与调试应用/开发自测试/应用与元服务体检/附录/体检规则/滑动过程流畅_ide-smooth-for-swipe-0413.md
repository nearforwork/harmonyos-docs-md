# 滑动过程流畅

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP_LIST_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP_LIST_FLING滑动泳道为例，泳道的终点（如图标记2）。 其他滑动泳道标记如下：

  H:APP_SWIPER_SCROLL

  H:WEB_LIST_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/3YIuc-giRfGbjcLyChLT_A/zh-cn_image_0000002793022476.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CB31AC9C840415348A79AB419F5EF76CD70A78F190F5200B9F0839D72F123E9)

* 查找滑动泳道：H:APP_LIST_FLING，如果是web页面，找H:WEB_LIST_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/hXTLIJ3PQ9Wg5LriKzqxcA/zh-cn_image_0000002821742425.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C8B464CD0E69406C93691B542EFB45D3680BF24EC94D7FE3FA95A3337F650B)

* 每帧标准时长(ms)：1000ms/刷新率。 总时长(s)：在以上泳道时间范围内，总时长 =【最后一个"H:Waiting for Present Fence xxxx" 时间（如图标记2）】 - 【第一个"H:Waiting for Present Fence xxxx" 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/I8hvr8HWSB-YXE7HzTer-g/zh-cn_image_0000002821822417.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF888C812274AEE1B1A56E6D52A09D3CE61DFE91747101EE214A6DB3B28A4DF5)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/S5vGpOpZQ-CysTaIb8FBfQ/zh-cn_image_0000002821822419.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A08FDF2CD8429FC46F03E8F180D911C25F3AB1B8763A98D95C8EF70CE879ACEF)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 * 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。

