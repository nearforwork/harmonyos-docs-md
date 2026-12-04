# 创作端A2A模式Agent

## 何时创建

端侧Agent是指部署在用户设备本地运行的Agent，能够充分利用你HarmonyOS APP内的能力，让用户在小艺内使用你的Agent时，尽可能的复用端侧应用内Agent的体验。

✅推荐场景：

你已经有成熟的端侧应用Agent，希望将自己的Agent通过小艺APP为用户提供服务，获得系统级入口能力。

## 创建步骤

端A2A模式Agent的接入分为两大块：APP端实现和平台配置。

### 第一步：APP端实现

**前置条件**

* 已开发HarmonyOS APP并在HarmonyOS开发者中心发布。
* APP已有可呈现给用户对话使用的Agent。
* DevecoStudio支持AgentExtensionAbility（API版本24和26.0.0创建方式不一致，详情见下文）。
* 端A2A在手机侧运行和测试，手机设备也要满足支持API24及以上版本。

**APP端的A2A接入准备**

APP端只需增加一层接入适配，不需要重写已有Agent。接入由三个文件共同完成：AgentExtensionAbility、module.json5和agent_config.json。

**创建AgentExtensionAbility**

1. （API版本24以上）在entry目录，右键选择"New > ArkTS File"，新建一个文件并命名为AgentExtAbility.ets，并且在Module中的module.json5中注册AgentExtensionAbility。
2. （API版本为26.0.0及以上）可参考[应用内Agent开发接入](https://developer.huawei.com/consumer/cn/doc/service/agent2agent-inapp-0000002735604994)。

**在module.json5中注册**

```screen
{
  "name": "AppAgentAbility",
  "srcEntry": "./ets/agentextability/AppAgentAbility.ets",
  "type": "agent",
  "exported": true,
  "metadata": [{
    "name": "ohos.extension.agent",
    "resource": "$profile:agent_config"
  }]
 }
```

这里的name是真实Ability名称，稍后要如实填写到AgentCard和小艺开放平台的"**应用服务名称** "，**若不如实填写则无法进行通信**。

**创建AgentCard**

在resources/base/profile/agent_config.json中描述Agent，具体可参考[AgentCard定义规范](https://developer.huawei.com/consumer/cn/doc/service/agentcard-0000002765284425)。

```screen
{
  "module": {
    "name": "entry",
    "type": "entry",
    "description": "$string:module_desc",
    "mainElement": "EntryAbility",
    "deviceTypes": [
      "default"
    ],
    "deliveryWithInstall": true,
    "installationFree": false,
    "pages": "$profile:main_pages",
    "abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "description": "$string:EntryAbility_desc",
        "icon": "$media:layered_image",
        "label": "$string:EntryAbility_label",
        "startWindowIcon": "$media:icon",
        "startWindowBackground": "$color:start_window_background",
        "exported": true,
        "skills": [
          {
            "entities": [
              "entity.system.home"
            ],
            "actions": [
              "ohos.want.action.home"
            ]
          }
        ]
      }
    ],
    "extensionAbilities": [
      {
        "name": "AgentExtAbility",
        "icon": "$media:icon",
        "description": "agent",
        "type": "agent",
        "exported": true,
        "srcEntry": "./ets/agentextability/AgentExtAbility.ets",
        "metadata": [
          {
            "name": "ohos.extension.agent",
            "resource": "$profile:agent_config",
          }
        ]
      }
    ]
  }
}
```

### 第二步：平台配置

**在小艺开放平台创建端A2A**

按照如下顺序完成模式选择、应用关联、AgentCard导入、保存和真机发布。

**新建Agent并选择"端A2A模式"**

进入"新建项目→Agent"，选择与APP部署方式匹配的开发模式。HarmonyOS应用接入选择"端A2A模式"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/l6fdCnvKR6-OjqPPqjxllQ/zh-cn_image_0000002746745526.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D205A59A09BF8957A7E973D1681F22E875C0E7E6FED0BB176383BD1ACD03E1E "点击放大")

**关联HarmonyOS应用**

在"应用信息"步骤点击"选择应用"，从当前开发者账号下可用的HarmonyOS应用中选择目标APP。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/RV4YijjKTsSKeo580ZuX-w/zh-cn_image_0000002776956512.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BB5FB557AF56D4E9033FE53A69AA1A204E31961798FDA67BB196636ABBE1399 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/IkquKIFGRi2Wr5mEjhtxgw/zh-cn_image_0000002746746382.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE3983E1A14D5BA11E91CCF0A81B9F2FB2243384C07161FC88D488BE8ECE7BD "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/yVkEQOqXQHGYtk0JgYl6jA/zh-cn_image_0000002746907826.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=960DAD545FAF919C6AD9966D41FE62F56AAB6300023B293E4C290EF2CECAF1D6 "点击放大")

**填写应用服务名称**

平台需要"应用服务名称"来定位APP内的AgentExtensionAbility。**要准确填写module.json5中type=agent那一项的name，否则无法进行通信**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Cu2QCBjzSs6hNUdaCgfZYQ/zh-cn_image_0000002776346999.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=529B235B754CEE705584A3DA84891C0C59FC0A9278D60CC261718B33CDEC25C0 "点击放大")

**导入AgentCard并创建Agent**

创建Agent时，在AgentCard步骤点击"手动导入"，上传APP工程中的agent_config.json。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/0gubQlErTI2krq4tXcW9jg/zh-cn_image_0000002776347017.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DF71737DB4D1DD5E027CB61BB0296E7F580B818B6FC443A29358919A59B2809 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/a7kMHjDITCmbti8uDBPEXg/zh-cn_image_0000002746908102.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D83251E94456CBB62EA02522279FE1BD9EFB1AA8613D5C05CDCEE43241D2757 "点击放大")

文件解析完成后，在"选择Agent"下拉框中选择要接入的Agent，再点击"确认创建"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/9Z8eOp1HRNCwRlDrlrhJoQ/zh-cn_image_0000002746908528.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8758C6B2C9AEAFE254AC1F4682A48FBD16FCDA92EF9A9DAE63F949DDDF4D113 "点击放大")

**创建后核对基础信息**

创建完成后进入"配置→基础信息"，核对关联应用、包名、服务名称和AgentCard信息。这里的按钮用于"重新选择"应用或"重新导入"AgentCard。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/lbsAy63jTN6JgjS78L81kA/zh-cn_image_0000002772814523.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E16ADC77E4A63B7AEB9F844121422CA4CB362A26B856486D857527A12E2188D "点击放大")

**按需配置端插件权限**

如果Agent需要使用位置、文件、电话、闹钟、联系人或图库等端侧能力，在"配置→端插件权限"中添加对应权限。如无需要可不进行配置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/TrnyRshuSI-pgvRvtL1Feg/zh-cn_image_0000002743138484.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0328E53A676A0DB0DB95F6009035400148F64521B6CFCA3138D01C8C90516EC5 "点击放大")

**完成可选的对话体验配置**

"编排"页还提供快捷指令、背景图片和角色声音等配置。它们用于完善体验，不是端A2A最小链路的必填项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/gK84sBmtSeqJZ4IhICqSsQ/zh-cn_image_0000002812553091.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=00A984B904BC441F3F7D4CE69209053395D63B5F194885850961AED1A047985E "点击放大")

* 快捷指令适合配置用户高频使用的功能。
* 背景图和角色声音仅作用于用户体验层面，对A2A是否连通不产生任何影响。

**保存并发布真机测试**

完成配置后先点击页面右上角"保存"，通过点击"真机测试"按钮进行真机测试。端Agent模式不支持云侧调试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/f7-rVs-XTcOgRI3ITtKYiw/zh-cn_image_0000002783236434.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=03CC1DEE955709342FCF9F0AF200513C78050A782C23B6005C24166F27F130E3 "点击放大")

**配置真机测试用户组**

在Agent左侧进入"测试白名单"，创建或启用真机测试用户组，并确认当前华为账号已加入用户组。发布真机测试时选择需要生效的用户组。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/6-5QMjJ7Tuy4GmCECjdSaw/zh-cn_image_0000002743141220.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3547849BA48B3BEB3BA320838B7C8A08FB84B8AF5B21E5C44B244CA6E5274A "点击放大")

**发起第一次对话**

在测试真机的小艺对话列表中找到刚发布的Agent，真机测试的Agent会带有"开发中"的标志，第一次可只验证一问一答。确保小艺和APP消息已经互通，若消息无法互通，请检查消息是否按照[A2A协议](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/hmaf-a2a-protocol#导入模块)定义规范。如小艺APP中未检测到最新版本的Agent，请重启小艺APP以刷新进程，待Agent数据同步完成后，再行使用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/VnDShZcdTiW1DyHRV-t05w/zh-cn_image_0000002806912709.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=80FC580F00DDC4082DF82CCC5CCD2DD1C00F8E7275A40D81FFBC7823E0D7C59A "点击放大")

**错误调试，如果对话中信息无响应，同时查看DevEcoStudioHiLog**

手机端不显示详细接入错误，可能对话发出后无任何响应，因此对话失败时，请同时打开DevEcoStudio的Log/HiLog，选择测试真机和APP进程，并按接入层TAG过滤。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/qDzg_yIQR6SZ21Xvg8ht1Q/zh-cn_image_0000002735787042.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C53540312DFC8D65B496A9F78A88D56985B0970629C91B56309FBD10FBB3D8A "点击放大")

正常情况下能够看到onConnect、onAuth、onData和sendData success。出现onData说明消息已经进入APP；出现sendData success说明APP已经回包。

如果对话正常，则会显示开发者预设的信息，祝贺你，端A2A接入成功，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/70l3PQsIRxGE2uJ8Rly8ag/zh-cn_image_0000002746749572.png?HW-CC-KV=V1&HW-CC-Date=20261123T082030Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E21112C7BFEA09B2469F6F534EB6092FB28D999321282E8F53894E3FA7889A4 "点击放大")

**接入完成检查**

* APP已有Agent能独立处理文本并返回结果。
* AgentExtensionAbility已创建并在module.json5注册。
* AgentCard的Bundle、Module、Ability映射与工程一致。
* 最新HAP已安装到测试真机。
* 平台已关联正确APP，并填写真实应用服务名称。
* 创建Agent时已导入AgentCard，配置已保存。
* 真机测试版本已发布，当前账号在有效测试用户组内。
* HiLog能看到onData和sendData success。
* 小艺能显示APP Agent的真实回答。

