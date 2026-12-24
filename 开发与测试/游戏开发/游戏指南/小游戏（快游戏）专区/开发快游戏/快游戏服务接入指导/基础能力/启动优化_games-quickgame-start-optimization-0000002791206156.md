# 启动优化

为减少用户在进入游戏时的等待时间，华为快游戏提供了启动优化的能力，使用户可以更快进入游戏的可玩节点。

## 开发指导

当用户打开游戏启动后的界面时，游戏在后台加载可玩内容。当游戏进入可玩界面时，请调用[qg.notifyGameEvent](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-game-event-0000002666430396#section917310297396)接口上报小游戏加载完成gameLoaded事件。游戏加载完成gameLoaded事件上报节点示例如下，请根据游戏实际加载流程上报。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/nQcD70w6RiSPc8cjsgzPnQ/zh-cn_image_0000002821246263.png?HW-CC-KV=V1&HW-CC-Date=20261222T061830Z&HW-CC-Expire=31536000000&HW-CC-Sign=750CD32DE24A0DB505364C1354BE0B9B0AFFAFF52A19A650BD040328C375A326)

