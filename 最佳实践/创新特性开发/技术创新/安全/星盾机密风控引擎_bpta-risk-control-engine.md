# 星盾机密风控引擎

## 概述

星盾机密风控引擎是HarmonyOS安全能力的重要组成部分，作为基于端侧机密空间的创新风控解决方案，在基于内核容器隔离安全的运行环境中运行，支持开发者灵活配置自适应风控策略，实现高效风险研判。该引擎既能保障用户数据隐私安全（数据不出机密空间），又能进行实时风险检测，为诈骗等关键风险场景提供全面安全防护，有效保护鸿蒙用户的财产与设备安全。

星盾机密风控引擎采用"云侧管理+端侧执行"的架构，功能原理如下：

* 云侧管理：应用在云侧管理台注册应用风险因子并配置风控策略规则，启用后可将策略配置加密下发至端侧设备；

* 端侧执行：端侧在机密计算空间中接收风险因子和风控策略配置，应用通过Device Security Kit的[riskControlEngine.importRiskFactors()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolengineimportriskfactors)接口写入业务风险因子数据，调用Device Security Kit的[riskControlEngine.getRiskControlResult()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolenginegetriskcontrolresult)接口执行策略规则，输出风险评估结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/bSBKvYWEROumr820V_4FfA/zh-cn_image_0000002810587160.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=36631890B89565898983D0839DB4BAEDF2EFD8563DBC2B5AF741041BD1CE44B7)

基于星盾机密风控引擎的架构设计，具备以下三个特点：

* 可算不可取：系统与应用的风险因子，应用可以用于策略规则的计算，但是无法将数据拿出到系统外；

* 可知不可见：系统与应用的风险因子，应用可以知道因子意义，但是其明文内容无法看到；

* 可用不泄露：系统与应用的风控策略或风控数据，在计算和使用过程中，不会被逆向泄露出去。

本文围绕星盾机密风控引擎，阐述诈骗场景识别、风险预警落地方案，覆盖涉诈全链路的检测与安全防护。

## 涉诈风险检测

### 场景描述

当前电信诈骗呈现跨平台、多链路的复杂特征，诈骗分子通常不会在单一应用内完成全部诈骗流程，而是跨多个APP和平台流转，因此需要联合多方应用与系统共同构建联防联控体系。

典型电信诈骗链路往往首先通过电话、短信、社交软件等各类通信渠道触达目标用户并获取信任，接着引导用户访问恶意URL或下载未知来源APP，最后利用虚假支付、远程协助等隐蔽方式诱导用户转账，完成诈骗闭环。面对这种跨平台诈骗模式，单一应用或系统的防护能力显得力不从心，需要星盾机密风控引擎实现跨应用、跨平台的协同防护。

本场景示例展示金融类应用基于星盾机密风控引擎，融合三方风险因子、系统风险因子进行联合风险决策。通过这种多方协作机制，各类应用均可接入星盾机密风控引擎，基于自有风险因子、系统风险因子及其他应用授权的风险因子，实现跨应用、跨平台的策略检测，构建全方位的反诈防护。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/PBgrZCwbQKKylCOBS5OkRA/zh-cn_image_0000002838707095.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F121EA2255501921D7FABD4D4A56708992D834A9249BD9118B5D8BAD4A0F0845)

### 实现原理

云侧管理：①通联类应用、金融类应用在平台注册各自风险因子的属性；②金融类应用作为策略执行主体配置多因子融合风控策略；③金融类应用将其云侧配置下发至端侧机密空间。

端侧执行：①两类应用在风险发生时通过调用接口将风险因子写入端侧机密空间；②金融类应用在关键节点（例如：转账）主动调用接口获取策略执行结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/JgiZmlCGRVq0ukn9a7vs2A/zh-cn_image_0000002810427168.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E6E5B23C56CDC656AF05B203247568920E881252A4FE6C0FB08E54F49BD6DE8)

### 开发步骤

在开发前，可参考指南中[星盾机密风控引擎](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-starshieldconfidentialriskcontrolengine)和API参考中[RiskControlEngine（星盾机密风控引擎）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api)。

1. [开通Device Security服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/devicesecurity-deviceverify-activateservice)中的星盾机密风控引擎。

2. 通过星盾机密风控引擎配置管理平台注册风险因子和配置策略。

   1、通联类APP和金融类APP注册风险因子，通联类APP将其风险因子授权给金融类APP，本场景主要涉及的风险因子： ①通联类风险因子：由通联类应用检测发现当前用户存在被诈骗风险；②系统风险因子：由系统检测出安装未知应用；③金融类风险因子：由金融类应用检测当前用户正在首次向陌生账户转账等异常行为特征。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/s43L0jlVQjmwwUsblVGDcA/zh-cn_image_0000002838587081.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F471FBFD3C95524E9C34D500009721E75144793F4541B3949B16576D57DA906)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/yiwOJkhJRZG6PGpcAj4Psg/zh-cn_image_0000002810587162.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EDA42EFD795FA46457667E944B72A48C315F8FBDA743395E11C285EF83AA026)

   2、金融类APP通过融合以上三个维度的风险因子，可在端侧机密计算环境中执行多因子联动策略，综合评估用户当前面临的诈骗风险等级。本场景的风控策略配置采用"一策略三规则"的设计，在实际场景中开发者可基于自有业务场景灵活定义：①策略配置：当前策略采用权重累加模式，即将三条规则的执行结果分值相加作为策略结果，同时通过策略结果映射将累加结果映射为0~3的风险等级输出，便于应用根据不同等级采取差异化应对措施；②规则配置：通过规则表达式描述风险因子的命中条件，当风险因子满足表达式定义的条件时，则返回预设的分值，该分值将参与策略结果的累加计算。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/YhW7CDCbTQ-F2btbLA1gKw/zh-cn_image_0000002838707097.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=9197F3DE386E57D0E586E65EB75E6BADCFABC2277729E0FB623231D8E9B237AA)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/Z_lirvLUQc62hqlsGV75Xw/zh-cn_image_0000002810427170.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AE44C2FDB37A199A63A0F43489FF83ECFCF2AE81B4EAA4EBA5F4942F0F839CD)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/QLXmgTWOQ0mIsMx68eACrA/zh-cn_image_0000002838587083.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=72CF8F12A0F307D01B81206CB01C6F493FBB27C6F8E55EAF23126EA9879DD6F0)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/2KjZ3nx0QRS6psRqlZ43aQ/zh-cn_image_0000002810587164.png?HW-CC-KV=V1&HW-CC-Date=20261218T073833Z&HW-CC-Expire=31536000000&HW-CC-Sign=854EDA803343C69451935EA3DD50FDC8148D032CD70A49FF1F554009CE3CA188)
3. 通过调用接口的方式，应用写入风险因子值和执行策略返回结果。

   1、调用Device Security Kit的[riskControlEngine.importRiskFactors()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolengineimportriskfactors)接口导入应用风险因子数据。

   风险因子写入机制分为两类：应用自有风险因子需要通过调用接口主动写入风险值，开发者可根据业务逻辑灵活控制写入时机；系统风险因子已预制至端侧系统，当系统检测到风险事件发生时，会自动更新风险值，无需主动写入。

   金融类APP导入风险因子：

   ```TypeScript
   let data: riskControlEngine.ImportData = {
     appFactorData: [
       { factorName: "isFirstTransfer", factorValue: true }
     ],
     nonce: base64.encodeToStringSync(randData.data)
   };
   try {
     await riskControlEngine.importRiskFactors(data);
   } catch (error) {
     hilog.error(0x0000, 'riskControlEngine', 'ImportRiskFactors failed: %{public}d %{public}s', error.code,
       error.message);
   }
   ```

   通联类APP导入风险因子：

   ```TypeScript
   let data: riskControlEngine.ImportData = {
     appFactorData: [
       { factorName: "isExistFraudRisk", factorValue: true }
     ],
     nonce: base64.encodeToStringSync(randData.data)
   };
   try {
     await riskControlEngine.importRiskFactors(data);
   } catch (error) {
     hilog.error(0x0000, 'riskControlEngine', 'ImportRiskFactors failed: %{public}d %{public}s', error.code,
       error.message);
   }
   ```

   2、金融类APP在转账环节调用Device Security Kit的[riskControlEngine.getRiskControlResult()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolenginegetriskcontrolresult)接口，传入策略名称，获取策略执行结果（需要对结果解析后才可使用）。

   本场景中策略执行结果会根据风险因子命中情况返回不同值，若三项风险因子全部命中（代表风险较高）则返回"3"，金融类APP可根据返回结果制定不同风险预警。

   ```TypeScript
   let rand = cryptoFramework.createRandom();
   let len = 32;
   let randData = rand.generateRandomSync(len);
   let base64 = new util.Base64Helper();
   const request: riskControlEngine.RiskControlDetectionRequest = {
     policyName: "antiFraudRiskEvaluation",
     nonce: base64.encodeToStringSync(randData.data)
   };
   try {
     await riskControlEngine.getRiskControlResult(request);
   } catch (error) {
     hilog.error(0x0000, 'riskControlEngine', 'ImportRiskFactors failed: %{public}d %{public}s', error.code,
       error.message);
   }
   ```

## 约束与限制

> 注意
>
> * 星盾机密风控引擎从API 26版本开始支持。
>
> * 星盾机密风控引擎依赖HarmonyOS开发者中心服务权限，开发者需在HarmonyOS开发者中心控制台申请开通服务权限并完成审批流程后方可使用。
>
> * 星盾机密风控引擎目前仅支持手机、平板和电脑，不支持的设备则会返回错误码801，Capability not supported。
>
> * 应用需要根据自身业务场景进行风险因子注册和创建策略，审批通过之后才能启用并下发端侧。

## 总结

本文主要介绍星盾机密风控引擎典型应用场景及实现步骤：在端侧机密计算空间中，金融类应用依托系统风险因子与App专属风险因子，灵活自定义风控策略，完成风险研判，实现多方联防联控。

**以电信诈骗识别为典型场景：**

1. 构建风控策略并下发至端侧机密计算空间；

2. 应用风险事件发生时，调用Device Security Kit的[riskControlEngine.importRiskFactors()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolengineimportriskfactors)接口，将专属风险因子写入端侧机密计算空间；

3. 应用在关键节点（支付/转账）环节调用Device Security Kit的[riskControlEngine.getRiskControlResult()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-riskcontrolengine-api#riskcontrolenginegetriskcontrolresult)接口，获取自定义风控策略结果用于业务决策，具体策略结果应根据应用的特定需求使用。

