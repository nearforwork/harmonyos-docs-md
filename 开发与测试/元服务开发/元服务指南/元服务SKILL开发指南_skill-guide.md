# 元服务SKILL开发指南

元服务SKILL 是鸿蒙生态中实现"服务即对话"的核心能力载体。它重新定义了元服务的开发与交互范式：开发者将元服务中的核心功能拆解为可独立调用的接口与展示组件，通过元服务SKILL的标准化框架进行封装、打包、发布与上架，最终在鸿蒙系统中以自然语言对话的方式直接响应用户意图。

元服务SKILL是ASCF框架的扩展，采用了相同的开发范式和工具，支持ArkUI元服务和ASCF元服务。ASCF框架开发可以参考[ASCF开发指南](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-overview) 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/jVW7n_m2QMKwckgz3j6P-w/zh-cn_image_0000002782633510.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=BECB82701CFA87C59AA601E541374250E8A2CDE462A3A852C0AF867AC716BA21 "点击放大")

## 开发准备

ASCF工具链从1.0.18版本开始支持元服务SKILL。参考 [获取ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-plugin) 安装或升级版本。

## 开发元服务SKILLS

基于元服务项目创建ascf/ascf_src/文件夹后，将SKILLS源码放到该目录。查看 [元服务SKILL开发规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-development) 和 [元服务SKILL设计规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-design) 了解详细的元服务SKILL开发规范。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/8KyJTXMOSamPYu7HYbgrsA/zh-cn_image_0000002811993075.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BFA3F8258AA3764709E478C31AF3A3931E689F96F5B306CC9F122B17B8B097C)

### ArkUI元服务首次配置

在hvigor/hvigor-config.json5配置文件中添加依赖，sync更新依赖

```json
"dependencies": {
  "@atomicservice/ascf-toolkit-hvigor-plugin": "~1.0.18-beta.0 || ~1.0.18"
}
```

然后在hvigorfile.ts文件中添加插件配置

```js
import { appTasks } from '@ohos/hvigor-ohos-plugin';
import ascfPlugin from '@atomicservice/ascf-toolkit-hvigor-plugin';

export default {
  system: appTasks,
  plugins:[
    ascfPlugin(),
  ]
}
```

在调测过程中如果本地运行启动报错：the dependent module does not exist，错误码：95683052，可参考[在DevEco Studio调试运行ASCF元服务的时候报错](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/faqs-plugin-debugging-error)进行解决。本地调试需开启"手机-设置-开发者选项-打开元服务豁免"豁免域名管控。

如果当前项目useNormalizedOHMUrl不是true，则需先切换后才能运行。

切换方法：打开工程级配置文件 build-profile.json5，找到对应节点app.products[].buildOption.strictMode.useNormalizedOHMUrl，将配置项修改为true。详细请参考 [useNormalizedOHMUrl配置说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section13181758123312) 和 FAQ [编译报错"The useNormalizedOHMUrl settings of packages xxx and the project useNormalizedOHMUrl: xxx do not match"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-faqs#section1585241711814)。

ArkUI元服务开发调试元服务SKILL场景下，需使用 [ASCF 开发助手（VSCode）](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-assistant) ，其提供了完整的开发调试能力。

## 调试运行

本地调试运行元服务SKILL，需要配置LLM大模型环境变量，用于Agent调测。

1. 配置环境变量：（当前仅支持OpenAPI格式的api，设置好环境变量后需重新启动工具，不重启电脑情况下需执行hvigorw --stop-daemon）

   ```bash
   set ASCF_LLM_ENDPOINT=https://api.deepseek.com/v1
   set ASCF_LLM_API_KEY=sk-***
   set ASCF_LLM_MODEL=deepseek-v4-flash
   ```

2. 本地编译构建运行

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/7QY7GCpNTLiL2LKgRSpShQ/zh-cn_image_0000002812072971.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=80BD588070FA3DF1F8725AA10EE35BB3E6CDCB56FD5C007C5CBDD79FB36DC959 "点击放大")
3. 构建后，手机上能看到运行效果。有异常可以查看日志定位问题。或者联系技术支持人员。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/hXsHtyL5Qly_gFd7uhONNg/zh-cn_image_0000002782793448.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=39B8EBD055E317F5AE8F0694052AC3CFCBBE1EEDDB90E467EE96F031A56040B2 "点击放大")

### 热加载方式调试运行

为了提升开发调试效率，元服务SKILL模式也支持热加载方式调试运行，参考 [热加载](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-assistant#热加载开关) 开启并使用。

### 调试页面和JS逻辑

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/sgx6aPesSE2cZrUlNP1a7g/zh-cn_image_0000002782633512.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=85535EBCDB80CE92A19520D24F092570AC18F8A7AFF449380514E8DD05983B0A "点击放大")

动图演示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/wPJTY8sZSv-IInC2oTN26w/zh-cn_image_0000002811993077.gif?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=B651380370413CCEE9919BF40B9FA6EEA4244E3577915F4C4E069CB4314613AB "点击放大")

### 基于小艺真机调测SKILLS功能

本地编译打包后，可以将SKILLS包上传到小艺开放平台，利用真机调测功能端到端验证功能。详细请参考 [真机测试](https://developer.huawei.com/consumer/cn/doc/service/skill-real-machine-testing-0000002592771628)。

1. 将build/outputs/default/skills.hap上传到小艺开放平台Skill中：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/8UZ18NSZT9CSNMGIMUBrWg/zh-cn_image_0000002812072973.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA99663CA0BD97F3068EA350D5D2AD1C5B289EDB6931B5AA907C8CE12E08AE2A "点击放大")
2. 选择skill后，开启真机调试功能。（说明：当前仅支持单个skill开启，需开启多次，后续会优化）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/NaIcs7JQSnKyHUFR--vLnA/zh-cn_image_0000002782793450.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF2DB44ED39FFD92AE1616D744BA52433C291038F0804D8151C9B569AF7FD64)
3. 开启真机调试功能后，安装小艺App的调测版本，即可端到端调试元服务SKILLS功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/K6qFWeqKRqCqes616p9CIA/zh-cn_image_0000002782633514.png?HW-CC-KV=V1&HW-CC-Date=20261127T071530Z&HW-CC-Expire=31536000000&HW-CC-Sign=088C895A76BB50315E18AF744E4CF833ACC7977F7E35ADD8722BCE2CD3779D7F "点击放大")

## 打包发布

元服务SKILL作为元服务的分包，打包发布同元服务的打包发布的流程和方法。

1. 使用vscode插件中ctrl+shift+p命令，"Build ASCF App"命令实现编译构建App包。

2. 将App包提交到AG发布上架。发布之前请做好自检。

## 分发元服务SKILL到小艺

1. 将build/outputs/default/skills.hap导入到小艺开放平台中，详细请参考小艺开放平台指导 [导入Skill](https://developer.huawei.com/consumer/cn/doc/service/import-skill-0000002592931542)。

2. 提交上架审核，详细请参考 [上/下架流程介绍](https://developer.huawei.com/consumer/cn/doc/service/skill-process-introduction-0000002623211171) 。

* **[元服务SKILL开发规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-development)**   
* **[元服务SKILL设计规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-design)**   
