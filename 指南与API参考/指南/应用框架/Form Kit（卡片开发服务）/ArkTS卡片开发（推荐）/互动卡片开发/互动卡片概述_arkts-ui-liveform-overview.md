# 互动卡片概述

从API version 20开始，支持互动卡片。互动卡片提供卡片动效能力，例如卡片破框动效，丰富信息提醒、浅层交互功能，显著提升用户体验。

## 使用场景

互动卡片包含两种类型：趣味交互类型互动卡片和场景动效类型互动卡片。

### 趣味交互类型

趣味交互类型互动卡片，提供卡片小游戏功能，当用户点击卡片时，开始体验对应卡片小游戏。当前仅支持基于[创新互动卡片](https://developer.huawei.com/consumer/cn/doc/doccenter-games/games-quickgame-interact-card-0000002317894952)开发。详细请参考[趣味交互类型互动卡片开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-liveform-funinteraction-development)。

**图1** 趣味交互类型互动卡片样例

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/Rk8FjHh9ToScEm94QpzP_A/zh-cn_image_0000002840625115.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083104Z&HW-CC-Expire=31536000000&HW-CC-Sign=59A13E44DED5538232E0A7CE88AF5AD5853419374EBE67E1EDC574F839B70A38)

### 场景动效类型

场景动效类型互动卡片支持实现动态效果。以天气卡片为例，当天气变为雷雨天气时，卡片激活并触发互动卡片动效。动效结束后，卡片恢复原有显示效果。详细信息请参考[场景动效类型互动卡片开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-liveform-sceneanimation-development)。

## 约束与限制

* 互动卡片作为卡片功能的增强，卡片自身业务不能强依赖互动卡片动效能力。

