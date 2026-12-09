# PC设备视频暂停后恢复播放报错

## 问题现象

PC设备视频正常播放时，点击暂停后，再点击播放报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/LTALRwlUTneTyK1-Ie5zhg/zh-cn_image_0000002628552644.png?HW-CC-KV=V1&HW-CC-Date=20261209T083831Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8AA5CC217CDF5AEA4FFF513D05FE8B9AA15F7CD84F47AC50251CB447133810B "点击放大")

## 背景知识

[AVPlayer](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/media-kit-intro#avplayer)可以播放音视频，播控流程需要符合状态机逻辑，播放状态变化示意图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/bvWjoq6JSsaR4p9i5uOmMA/zh-cn_image_0000002658911963.png?HW-CC-KV=V1&HW-CC-Date=20261209T083831Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FEC782CE09AB066B2DD89C54059D47B6A0DC2AF4528269A8F92DFAF50CD8697 "点击放大")

## 问题定位

过滤Hilog日志中media_service媒体服务的日志信息，查看播放器流程是否正常，如果播放器状态变化与实际显示不符，说明播放器状态机回调处理时出现问题。

```shell
// 媒体服务日志显示播放器状态切换为inited状态
06-10 08:24:22.977  1737 64160 I C02B2B/media_service/PlayerServer: #1798 instance: 0xDB4240 change state to inited_state
```

```shell
// Callback State change说明播放器状态机回调变更，currentState is PLAYER_STATE_ERROR说明状态机切换发生错误
06-10 08:24:22.977  1737 64160 I C02B2B/media_service/PlayerServerTaskMgr: #212 0xDB43C0 task[preparing->prepared done] end
06-10 08:24:22.978  1737 64160 I C02B2B/media_service/PlayerServerState: #153 0xEEA6D8 Callback State change, currentState is PLAYER_STATE_ERROR
```

```shell
// 播放器状态机回调错误，返回unsupport interface错误信息
06-10 08:24:22.978  1737 64160 E C02B2B/media_service/HiPlayerCallbackLooper: (DoReportError(), 252): Report error, error type: 0 error value: 331350544
06-10 08:24:22.978  1737 64160 E C02B2B/media_service/PlayerListenerProxy: #91 player callback onError, errorCode: 331350544, errorMsg: unsupport interface
```

## 分析结论

界面截图显示暂停按钮状态，然而播放器实际状态没有进入paused状态，而是initialized状态，此时点击播放按钮，无法直接从inited状态变化到playing状态，从而导致播放器错误，日志信息中体现的当前状态为PLAYER_STATE_ERROR，说明在状态变化时发生了错误。

## 修改建议

[参考demo](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Media/AVPlayer/AVPlayerArkTSVideo/entry/src/main/ets/pages/Index.ets)中setAVPlayerCallback方法对于状态机逻辑的监听变化，避免状态的异常导致播放器报错。

