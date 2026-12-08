# 运行应用时提示"appid **** is not in white list, to skip"

**问题现象**

运行应用时提示"appid **** is not in white list, to skip"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/0fEDOT9pTiKxBAxQgfwdtg/zh-cn_image_0000002801148114.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E794296767B2BD44B95232641AF28139C2798ECD55A963C4E9C48D35F38EDA6)

**解决措施**

出现此错误，是因为手机白名单中未包含当前应用。可按照如下步骤排查和解决：

1. 确认云侧是否已开通云函数和预加载服务。须确保已成功开通。

2. 确认日志中提示的APP ID前缀与云侧创建应用的实际APP ID是否一致。若两者不一致，可能使用了错误的签名方式。请更改为[关联注册应用进行自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)或者[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)方式。

3. 手机端进入"设置->系统->日期和时间"，关闭"自动设置"开关，将"日期"往后加1天，然后卸载应用重新安装，应用会自动更新白名单。

