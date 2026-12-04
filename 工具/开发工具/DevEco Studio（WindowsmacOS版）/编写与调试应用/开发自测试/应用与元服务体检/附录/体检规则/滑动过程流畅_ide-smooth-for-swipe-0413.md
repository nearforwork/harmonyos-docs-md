# 滑动过程流畅

## 规则详情

应用的滑动过程卡顿率≤5ms/s；满帧30FPS的游戏类、地图类和视频类的应用帧率应≥29FPS。

## 检测逻辑

* 开始时间：以APP_LIST_FLING滑动泳道为例，泳道的起点（如图标记1）。
* 结束时间：以APP_LIST_FLING滑动泳道为例，泳道的终点（如图标记2）。 其他滑动泳道标记如下：

  H:APP_SWIPER_SCROLL

  H:WEB_LIST_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Rwk50e-OS3KvLP98b79SEQ/zh-cn_image_0000002793022476.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB9AA2BCCFA46EB823FA602B2C01E63B73479E7BAF08342DD24210AC2FE4909)

* 查找滑动泳道：H:APP_LIST_FLING，如果是web页面，找H:WEB_LIST_FLING。
* 刷新率：查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/pORMrEolT8ijca31jzrweQ/zh-cn_image_0000002821742425.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D5378380AC99AAD84C2F78B673A4D6034A0956D11C492AA4A941D7C4411F451)

* 每帧标准时长(ms)：1000ms/刷新率。 总时长(s)：在以上泳道时间范围内，总时长 =【最后一个"H:Waiting for Present Fence xxxx" 时间（如图标记2）】 - 【第一个"H:Waiting for Present Fence xxxx" 时间（如图标记1）】。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/w5LACltvQp6pxdBv8gFcYw/zh-cn_image_0000002821822417.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8928D1BBE542853266C8B19764CA9CC585E400001CACDDE3F832F3D9F935A23)
* 实际每帧时长：【下一个H:Waiting for Present Fence xxxx的起始时间（如图标记2）】 - 【当前H:Waiting for Present Fence xxxx的起始时间（如图标记1）】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/e3BoKWTwTr-WIU_bt7q8og/zh-cn_image_0000002821822419.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7C95B073A7A5E466A71BCF3F403300049FC507ACCF4317B3E4DC29F29FCBEF3)

  每帧丢帧时间(ms)：max（【Waiting for Present Fence实际时长(ms)】- 【每帧时长(ms)】 * 1.5 , 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率(即流畅度) = 【每帧丢帧时间累计总和(ms)】/ 总时长(s)，须小于等于5ms/s。

