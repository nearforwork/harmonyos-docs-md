# 转场操作流畅

## 规则详情

应用内转场过程卡顿率≤0ms/s；滑动过程卡顿率：动效时间内累计丢帧时间/动效时长。

## 检测逻辑

* 开始时间：以ABILITY_OR_PAGE_SWITCH转场泳道为例，泳道的起点（如图标记1）。
* 结束时间：以ABILITY_OR_PAGE_SWITCH转场泳道为例，泳道的终点（如图标记2）。 其他转场泳道标记如下：

  H:APP_TRANSITION_FROM_OTHER_APP

  H:APP_TRANSITION_TO_OTHER_APP

  H:APP_SWIPER_NO_ANIMATION_SWITCH

  H:APP_TABS_NO_ANIMATION_SWITCH

  H:APP_TABS_FLING

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/_z0mopp4SgaFyZsassaFyA/zh-cn_image_0000002792863232.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A1326BFEC54FD7A6DDB73EB9E53415B79A56213AF3B299C65C28877DB1A9EAB)

* 总时长(s)：【最后一个"H:Waiting for Present Fence xxxx" 时间（如图标记2）】 - 【第一个"H:Waiting for Present Fence xxxx" 时间（如图标记1）】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/EFW5AtaAQmCcEjgoJkA_PQ/zh-cn_image_0000002793023198.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=D173D6981B9F961E5091DD5547497894AA90457907E9F8BEA102F2354B6F3D48)


* 每帧时长(ms)：1000ms / 刷新率。
* 刷新率：在泳道范围内查找关键词H:RSHardwareThread::CommitAndReleaseLayers rate，如下图： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/7CQMGTYzTgKg6qZLG3La-w/zh-cn_image_0000002821823143.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=D46BC4F212D34B4922C278CD12A24FAAD10FC2282678927137EB421894E7BFE6)


* 每帧渲染实际耗时(ms)：【下一个H:Waiting for Present Fence xxxx的起始时间】 - 【当前H:Waiting for Present Fence xxxx的起始时间】如下图 【标记2 - 标记1】。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/3x0oYp18Rj-JXb6Y4ecFFQ/zh-cn_image_0000002821823147.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6F79DDAA99BA50311B02B22B7D59A792C15307ED1931AA5462D9EBA65E44B43)


* 每帧丢帧时间(ms)：max（【每帧渲染实际耗时(ms)】- 【每帧时长(ms)】 * 1.5, 0）；即每帧耗时大于标准耗时1.5倍时则判定为丢帧。

## 计算逻辑

卡顿率=所有【每帧丢帧时间(ms)】/ 总时长(s)，卡顿率小于等于0ms/s。

