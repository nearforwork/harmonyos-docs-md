# 打开APK游戏预约页

预约阶段的APK游戏可通过同公司、或同款的快游戏版本进行引流，允许玩家直接在快游戏内打开预约详情页进行预约。APK游戏首发后，将在WIFI网络下为已预约的玩家自动下载并安装。

## 前提条件

APK游戏已处于[预约阶段](https://developer.huawei.com/consumer/cn/doc/distribution/app/game-center-pre-order-0000001239342333)。

## 用户体验

玩家预约APK游戏的步骤如下：

1. 玩家点击快游戏界面的预约按钮。
2. 若未签署**华为应用市场** 相关协议，需**同意**相关协议。若已签署过相关协议，将不会弹出协议签署窗口。
3. 若**华为应用市场** 客户端较低，需**更新**至最新版本。客户端更新完成后，不会自动打开APK游戏的预约详情页，玩家需重新进入快游戏界面点击预约按钮。若客户端版本满足要求，将不会弹出更新窗口。
4. 在打开的预约详情页完成预约后，点击顶部的返回按钮返回到快游戏界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/LeOHjzi_T1izn04LIRxa2w/zh-cn_image_0000002366004296.png?HW-CC-KV=V1&HW-CC-Date=20261112T012632Z&HW-CC-Expire=31536000000&HW-CC-Sign=855A9E28FAABE6211BFA641CBCB6C188FDF2BC80D6D7A9836900883A45EE4809)

## 开发指导

快游戏调用[qg.reserveApp()](https://developer.huawei.com/consumer/cn/doc/games-references/games-api-quickgame-runtime-pre-orders-0000002399796689#section1584911596204)实现预约APK游戏能力。

```screen
// 替换成处于预约阶段的APK游戏包名
qg.reserveApp({
         packageName: "待预约应用的包名",
         success : function (data) {
                 console.log("reserveApp success data = " + JSON.stringify(data));
         },
         fail:function (data) {
                 console.log("reserveApp fail return data = " + JSON.stringify(data));
        },
});
```

