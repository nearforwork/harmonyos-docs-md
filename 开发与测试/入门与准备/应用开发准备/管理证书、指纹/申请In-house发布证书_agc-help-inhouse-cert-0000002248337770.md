# 申请In-house发布证书

在发布In-house应用时，您需要使用In-house发布证书和In-house发布Profile手动签名后，才能编译构建正式发布包。请参考本文档申请并下载In-house发布证书。
> 说明
>
> 每个账号仅可申请1个In-house发布证书。

## 前提条件

* 您已准备好[证书请求文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual#section1245916381106)。
* 账号已完成[In-house分发资格申请并审核通过](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-0000002281532696#section6267104872410)。
* 您的账号角色已[获取"访问发布类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/Elfq0IIXRo-nzNJ_v8E6ew/zh-cn_image_0000002725239734.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4312FAEF0778517C3DCCBC41620F556C7352816DFE3F20839721C32FC1C289FA)

3. 在弹出的"新增证书"窗口填写要申请的证书信息，点击"提交"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/rUEHK6DMQQ22rrO11jP0ow/zh-cn_image_0000002748530383.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=77116E0848E30C61204FD408B916234461E65AB74D1325192421F8028D4FDA48)

   |参数|说明|
   |:------------|:-----------------|
   |证书名称|自定义证书名称，不超过100个字符。|
   |证书类型|选择"In-house发布证书"。|
   |选取证书请求文件（CSR）|上传准备好的证书请求文件。|

4. 证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续发布签名使用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/BN7RtLP7S_S2reqCEYfpnw/zh-cn_image_0000002724270458.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=0647918245A0C1FB335DBB8AD06C5016F58F8A66D83335334077E18BCBC1AC1B)

   > 注意
   > * 证书申请成功即为"生效"状态。若证书状态变为"失效"或"已吊销"，表示当前证书已不可用，且通过此证书申请的Profile也会全部失效或吊销。您需要重新申请证书与Profile。
   > * 证书一旦废除将不可恢复，且通过此证书申请的Profile也会全部失效，请谨慎操作。

