# 元服务SKILL开发指南

元服务SKILL 是鸿蒙生态中实现"服务即对话"的核心能力载体。它重新定义了元服务的开发与交互范式：开发者将元服务中的核心功能拆解为可独立调用的接口与展示组件，通过元服务SKILL的标准化框架进行封装、打包、发布与上架，最终在鸿蒙系统中以自然语言对话的方式直接响应用户意图。

元服务SKILL是ASCF框架的扩展，采用了相同的开发范式和工具，支持ArkUI元服务和ASCF元服务。ASCF框架开发可以参考[ASCF开发指南](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-overview) 。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/e6PEmrFrQaGJcEO3JDDP4Q/zh-cn_image_0000002782633510.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE174C9ABDF0E8A098ECFE6A78380E93C1B82AA54686A0A8178578CCD7F9E47 "单击放大")

## 开发准备

ASCF工具链从1.0.18版本开始支持元服务SKILL。参考 [获取ASCF插件](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-plugin) 安装或升级版本。

## 开发元服务SKILLS

基于元服务项目创建ascf/ascf_src/文件夹后，将SKILLS源码放到该目录。查看 [元服务SKILL开发规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-development) 和 [元服务SKILL设计规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-design) 了解详细的元服务SKILL开发规范。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/XmmvQQoMRS2FYaQX9GirBw/zh-cn_image_0000002811993075.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD8944ECA05A718C8355AD316FB74C828BDBA612E5B2646FA36E24E95E074337)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/H8jyfLZdRo-4lRqi01ybeg/zh-cn_image_0000002812072971.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC5AD027903704D0B8F825D4B373A21CA4F279A951229A66722D64F5964240F5 "单击放大")
3. 构建后，手机上能看到运行效果。有异常可以查看日志定位问题。或者联系技术支持人员。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/3YhOt2ArQRGd5bdrFFwTpw/zh-cn_image_0000002782793448.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=53A97BAC5D44D83E1FC5D68711060E868633ED3EE86BD605F73C278125A94A27 "单击放大")

### 热加载方式调试运行

为了提升开发调试效率，元服务SKILL模式也支持热加载方式调试运行，参考 [热加载](https://developer.huawei.com/consumer/cn/doc/atomic-ascf/ascf-assistant#热加载开关) 开启并使用。

### 调试页面和JS逻辑

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/vzz9R4-8QKaTp7FAphUahw/zh-cn_image_0000002782633512.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=98378973657C053300B2691037232CD9298B26B6E61C9706BF2D7A67FF3E6875 "单击放大")

动图演示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/D1eAM301TUadm-Y5annlCQ/zh-cn_image_0000002811993077.gif?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=55C3D13C259F707AACBDBFD6FD01852CBB8344124F304E0381DA4C17F8D8842D "单击放大")

### 基于小艺真机调测SKILLS功能

本地编译打包后，可以将SKILLS包上传到小艺开放平台，利用真机调测功能端到端验证功能。详细请参考 [真机测试](https://developer.huawei.com/consumer/cn/doc/service/skill-real-machine-testing-0000002592771628)。

1. 将build/outputs/default/skills.hap上传到小艺开放平台Skill中：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/l4Jski_UTkmJQq0CV6h3fg/zh-cn_image_0000002812072973.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=B74131D4A4403E90EBD311EAB77606D8D0E3CA93EDE420BE332FC5459C6D7421 "单击放大")
2. 选择skill后，开启真机调试功能。（说明：当前仅支持单个skill开启，需开启多次，后续会优化）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/CAm3eJi8SSKu727_1aYT4A/zh-cn_image_0000002782793450.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7596BE8D4E7C48315CE8F095A943183F571738EE8372BB361D5FD76ADF312FD)
3. 开启真机调试功能后，安装小艺App的调测版本，即可端到端调试元服务SKILLS功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/cR1XELJvRJSxI4IUaVlkDQ/zh-cn_image_0000002782633514.png?HW-CC-KV=V1&HW-CC-Date=20261204T123200Z&HW-CC-Expire=31536000000&HW-CC-Sign=0302A091FE7EEB6FBE4D197FD000C3E0F0B76EEB59E7681E1232ECF408E09680 "单击放大")

## 打包发布

元服务SKILL作为元服务的分包，打包发布同元服务的打包发布的流程和方法。

1. 使用vscode插件中ctrl+shift+p命令，"Build ASCF App"命令实现编译构建App包。

2. 将App包提交到AG发布上架。发布之前请做好自检。

## 分发元服务SKILL到小艺

1. 将build/outputs/default/skills.hap导入到小艺开放平台中，详细请参考小艺开放平台指导 [导入Skill](https://developer.huawei.com/consumer/cn/doc/service/import-skill-0000002592931542)。

2. 提交上架审核，详细请参考 [上/下架流程介绍](https://developer.huawei.com/consumer/cn/doc/service/skill-process-introduction-0000002623211171) 。

* **[元服务SKILL开发规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-development)**   
* **[元服务SKILL设计规范](https://developer.huawei.com/consumer/cn/doc/atomic-guides/skill-design)**   
