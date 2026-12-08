# 宿主应用接入模式

为应对开发者接入系统分享能力时的不同诉求，Share Kit支持两种宿主应用接入模式。

|接入模式|接入方式&适用应用类型|效果图|
|:---|:--------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|全接模式|**直接使用系统分享面板** 适用于华为自研应用以及对分享方式区无商业诉求的开发者，可直接使用系统面板，降低开发成本。|直接使用系统分享面板 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Z63pFTSySS-druKePJ8s1w/zh-cn_image_0000002801148438.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B768E3E9CA206B17FDFA0D180DBBAE66A0E0C7469D867DEB2673250D1C6FA99)|
|半接模式|**开发者自行开发分享能力面板，并在分享面板中提供系统分享入口** 适用于分享方式区有商业诉求，或有自己独有的业务逻辑的开发者|左侧为自开发分享面板，同时提供系统分享入口，用户点击时调用系统分享面板 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/2vthzK-wQHKB0x_sHgYLsw/zh-cn_image_0000002829708293.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B9EF98CF92112EA0CEA0CC37976F19B894CC993129BBB57151163B7C8FD46D7)|

## 全接模式示例代码

[参考：手机应用发起系统分享开发步骤](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/share-mobilephone-app-share#开发步骤)

## 半接模式示例代码片段

> 说明
>
> 为了确保用户获得良好的分享体验，图标请使用HarmonyOS系统资源"$r('sys.symbol.share')"，文本使用"系统分享"，请勿自行更改。

```typescript
// 分享图标使用系统提供的Symbol格式图标
SymbolGlyph($r('sys.symbol.share'))
// 文本使用'系统分享'
Text('系统分享')
```

完整示例代码请参见：[samplecode-接入模式](https://gitcode.com/harmonyos_samples/share-kit_-sample-code_-clientdemo_-arkts/blob/master/entry/src/main/ets/components/AccessModel.ets)。

