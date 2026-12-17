# 性能优化：自定义插件和任务优化实践

## 概述

开发者可通过自定义插件和任务扩展构建能力，实现自动化构建步骤、定制化资源处理等需求。本文主要内容如下：

1. 通过自定义插件示例分析可能的性能问题并给出优化方案。
2. 通过自定义任务示例分析可能的性能问题并给出优化方案。

## 优化自定义插件

### 示例

开发者可以通过实现[HvigorPlugin接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section182865194515)的方式开发[自定义插件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-plugin)。下面示例在entry/hvigorfile.ts中定义一个插件，模拟开发者在构建Hap开始阶段下载必要资源的场景。

```ts
// entry/hvigorfile.ts
import { hapTasks } from '@ohos/hvigor-ohos-plugin';
import { HvigorPlugin, HvigorNode } from '@ohos/hvigor';

class MyCustomPlugin implements HvigorPlugin {
  pluginId = 'customPlugin';

  async apply(node: HvigorNode): Promise<void> {
    console.log('download start at', new Date());
    await new Promise<void>((resolve) => {
      setTimeout(() => {
        // 使用延时模拟耗时操作
        console.log('download end at', new Date());
        resolve();
      }, 5000);
    });
  }
}

export default {
  system: hapTasks,
  plugins: [new MyCustomPlugin()]
}
```

点击ReBuild Project构建工程，构建窗口输出日志如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/192kWLntQWiZcbniJ7olKg/zh-cn_image_0000002821822799.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=D53B5C3D9A9D7298B8E0AF46F1B968D50C61ED3D16A29C79E95F57BC50F65F75)

执行Sync时，也会触发下载操作。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/jevRPbI3TJKySVrHHrQ1OQ/zh-cn_image_0000002793022852.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=F025825301DD85DE477F8634461A0798E0DEAB8EF6CDB49B1EB88F8775462F24)

### 问题分析

HvigorPlugin的apply方法运行在构建[生命周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-life-cycle#section746253616316)的配置阶段（内部生命周期函数，开发者无法使用）。上述示例中，耗时的业务下载逻辑直接在apply方法中执行，apply方法无增量跳过机制，导致每次构建都必须执行，并且耗时的操作会阻塞主线程逻辑，影响开发效率。

### 优化方案

业务耗时的逻辑应避免直接在apply方法中执行，建议：

* 将业务逻辑放在明确的生命周期钩子函数中，如[hvigor.nodesEvaluated()](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section104511551152118)，确保业务在明确的阶段执行。
* 将业务逻辑注册为HvigorTask任务，使得业务在构建生命周期的执行阶段执行，并且可以选择使用任务的增量机制避免重复执行。

下面示例对上面实现进行改造，使用HvigorTask任务承载业务逻辑：

```ts
// entry/hvigorfile.ts
import { hapTasks, OhosPluginId, OhosHapContext, Target } from '@ohos/hvigor-ohos-plugin';
import { HvigorPlugin, HvigorNode, hvigor } from '@ohos/hvigor';

class MyCustomPlugin implements HvigorPlugin {
  pluginId = 'customPlugin';

  async apply(node: HvigorNode): Promise<void> {
    const hapContext = node?.getContext(OhosPluginId.OHOS_HAP_PLUGIN) as OhosHapContext;
    hapContext?.targets((target: Target) => {
      const targetName = target.getTargetName();
      // 把业务逻辑封装到任务里面，apply方法中不再执行下载操作，下载操作推迟到任务执行阶段
      node?.registerTask({
        name: `${targetName}@DownloadTask`,
        async run() {
          console.log('download start at', new Date());
          await new Promise<void>((resolve) => {
            setTimeout(() => {
              // 使用延时模拟耗时操作
              console.log('download end at', new Date());
              resolve();
            }, 5000);
          });
        },
        // 设置前置依赖任务，PreBuild任务会先于本任务执行
        dependencies: [`${targetName}@PreBuild`],
        // 设置后置依赖任务，本任务会先于CreateModuleInfo任务执行
        postDependencies: [`${targetName}@CreateModuleInfo`]
      });
    });
  }
}

export default {
  system: hapTasks,
  plugins: [new MyCustomPlugin()]
}
```

改造之后，Sync流程不会触发下载操作：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/R4GCmInyTGa7j-TtmINmDQ/zh-cn_image_0000002821822801.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B755A530A7A627707C07F74E8E9AC3C35D2224A64953E8DDB5CBCEB277D9804)

用户的业务逻辑在任务执行阶段执行：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/fwVJASLQRUqreLCmPGkZNw/zh-cn_image_0000002821822807.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A01615AC05C5CCCDC6886496B39C2DB266C7420255CFEA793928DD87196B3B8)

还可以进一步利用任务的增量机制优化增量构建场景，请参考下文介绍。

## 优化自定义任务

### 示例

开发者可以在hvigorfile.ts中通过[registerTask](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section6972141673518)接口注册[HvigorTask](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section2386634104512)的方式开发自定义任务。每个模块级hvigorfile.ts可注册多个任务，任务之间通过[dependencies](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section16299334294)（前置依赖）和[postDependencies](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section25972367914)（后置依赖）声明依赖关系。

下面示例在entry/hvigorfile.ts中注册两个HvigorTask任务，模拟开发者操作编译产物的场景。

```ts
// entry/hvigorfile.ts
// 注册两个自定义任务操作输出目录
import { hapTasks, OhosPluginId, OhosHapContext, Target } from '@ohos/hvigor-ohos-plugin';
import { getNode, hvigor, HvigorNode } from '@ohos/hvigor';

hvigor.nodesEvaluated(() => {
  const node: HvigorNode | undefined = getNode(__filename);
  const hapContext = node?.getContext(OhosPluginId.OHOS_HAP_PLUGIN) as OhosHapContext;
  hapContext?.targets((target: Target) => {
    const targetName = target.getTargetName();
    const buildTargetOutputPath = target.getBuildTargetOutputPath();
    // 注册自定义任务CustomTask0
    node?.registerTask({
      name: `${targetName}@CustomTask0`,
      async run() {
        await new Promise<void>((resolve) => {
          setTimeout(() => {
            // 使用延时模拟耗时操作
            console.log(`${this.name} Processing files in the directory:`, buildTargetOutputPath);
            resolve();
          }, 5000);
        });
      },
      // 设置前置依赖任务，SignHap任务会先于本任务执行
      dependencies: [`${targetName}@SignHap`],
      // 设置后置依赖任务，本任务会先于assembleHap任务执行
      postDependencies: ['assembleHap']
    });
    // 注册自定义任务CustomTask1
    node?.registerTask({
      name: `${targetName}@CustomTask1`,
      async run() {
        await new Promise<void>((resolve) => {
          setTimeout(() => {
            console.log(`${this.name} Processing files in the directory:`, buildTargetOutputPath);
            resolve();
          }, 5000);
        });
      },
      dependencies: [`${targetName}@SignHap`],
      postDependencies: ['assembleHap']
    });
  });
});

export default {
  system: hapTasks,
  plugins: []
}
```

点击ReBuild Project构建工程，构建窗口输出日志如下，端到端全量构建约15s。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/zW5B2v-wQtCaSfqZOFt2zQ/zh-cn_image_0000002792862894.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=5666928B587341F043CF28540C311EC6E46980C6F9CCC4FEF8A9B8E35CDEBDFA)

### 问题分析

以上示例代码存在两个问题，重复构建和串行构建。

* **问题一：重复构建**
  * 现象：两个自定义任务每次构建都会重新执行，即使源码未发生变化。表现为连续两次构建耗时基本相同，自定义任务显示为"Finished"状态，表示任务已执行完成。
  * 影响：每次构建都执行自定义任务，影响开发效率。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/SQdP9yBQR6WLvvfRO6yqpQ/zh-cn_image_0000002821822803.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=8930710A9CC3E73CDFE182FD8F9424B6F17E9F7EA29CE275154680EE37798370)
* **问题二：串行构建**
  * 现象：两个自定义任务没有相互依赖关系，但Build Analyzer显示CustomTask0和CustomTask1任务串行执行，并且在主线程中执行，阻塞主线程执行其他任务。
  * 影响：构建总耗时是多个任务耗时总和，构建时间长，且无法充分利用CPU。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/q7d6fhX9SJaSNy0zEgAaGQ/zh-cn_image_0000002792862892.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E11BA5019A91F7E571E4760BBE4237B11EC77C4D8EA72770918889C602DC18)

### 优化方案

针对上述问题，建议按照以下方案进行优化。

* **优化一：增量构建**

  使用增量机制，通过配置[input](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section2697112881011)或[output](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section131451256911)函数，声明任务依赖的文件或目录。Hvigor会记录这些文件/目录的元数据哈希值，仅在文件/目录发生变化时才执行任务。

  以增加input函数为例，优化后的示例代码如下。

  ```ts
  // entry/hvigorfile.ts
  // 注册两个自定义任务操作输出目录
  import fs from 'node:fs';
  import { hapTasks, OhosPluginId, OhosHapContext, Target } from '@ohos/hvigor-ohos-plugin';
  import { getNode, hvigor, HvigorNode, TaskInput } from '@ohos/hvigor';

  hvigor.nodesEvaluated(() => {
    const node: HvigorNode | undefined = getNode(__filename);
    const hapContext = node?.getContext(OhosPluginId.OHOS_HAP_PLUGIN) as OhosHapContext;
    hapContext?.targets((target: Target) => {
      const targetName = target.getTargetName();
      const buildTargetOutputPath = target.getBuildTargetOutputPath();
      // 注册自定义任务CustomTask0
      node?.registerTask({
        name: `${targetName}@CustomTask0`,
        async run() {
          await new Promise<void>((resolve) => {
            setTimeout(() => {
              // 使用延时模拟耗时操作
              console.log(`${this.name} Processing files in the directory:`, buildTargetOutputPath);
              resolve();
            }, 5000);
          });
        },
        // 增加input输入依赖配置
        input(input: TaskInput) {
          if (fs.existsSync(buildTargetOutputPath)) {
            // input.file方法声明任务依赖的文件或者目录，这里把buildTargetOutputPath目录加入增量判断集合中
            // 当buildTargetOutputPath目录内容未变化时，任务会被跳过执行
            input.file(buildTargetOutputPath);
          }
        },
        // 设置前置依赖任务，SignHap任务会先于本任务执行
        dependencies: [`${targetName}@SignHap`],
        // 设置后置依赖任务，本任务会先于assembleHap任务执行
        postDependencies: ['assembleHap']
      });
      // 注册自定义任务CustomTask1
      node?.registerTask({
        name: `${targetName}@CustomTask1`,
        async run() {
          await new Promise<void>((resolve) => {
            setTimeout(() => {
              console.log(`${this.name} Processing files in the directory:`, buildTargetOutputPath);
              resolve();
            }, 5000);
          });
        },
        // 增加input输入依赖配置
        input(input: TaskInput) {
          if (fs.existsSync(buildTargetOutputPath)) {
            input.file(buildTargetOutputPath);
          }
        },
        dependencies: [`${targetName}@SignHap`],
        postDependencies: ['assembleHap']
      });
    });
  });

  export default {
    system: hapTasks,
    plugins: []
  }
  ```

  无代码变更时，重复构建，结果如下，自定义任务显示为"UP-TO-DATE"状态，表示任务被跳过。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/hx3xdZa7QwCSitsVHZRpjg/zh-cn_image_0000002793022856.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C17ED2E1419C52F199B18E24067D6C3C6CA47EAD53B0BD7D355E022F508DDB6)
* **优化二：并行执行**

  对于耗时较长的任务，可通过[submitWorker](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-api#section94763341419)接口将任务分发到worker线程中执行，实现并行处理。

  使用场景：
  * 单个任务处理耗时较长（如大量文件压缩、代码转译）。
  * 多个同类型任务之间无依赖关系。
  * 需要充分利用多核CPU资源。

  优化后的示例代码如下。
  1. worker脚本实现。

     ```js
     // 在entry/scripts目录下创建custom-job.js
     async function runJob(workInput) {
       await new Promise((resolve) => {
         setTimeout(() => {
           console.log(`${workInput.taskName} Processing files in the directory:`, workInput.outputPath);
           resolve();
         }, 5000);
       })
     }

     exports.runJob = runJob;
     ```

  2. 修改run的实现，使用submitWorker加载custom-job.js脚本并提交到worker中执行。

     ```ts
     // entry/hvigorfile.ts
     // 注册两个自定义任务操作输出目录
     import fs from 'node:fs';
     import path from "node:path";
     import { hapTasks, OhosPluginId, OhosHapContext, Target } from '@ohos/hvigor-ohos-plugin';
     import { getNode, hvigor, HvigorNode, TaskInput, submitWorker } from '@ohos/hvigor';

     hvigor.nodesEvaluated(() => {
       const node: HvigorNode | undefined = getNode(__filename);
       const hapContext = node?.getContext(OhosPluginId.OHOS_HAP_PLUGIN) as OhosHapContext;
       hapContext?.targets((target: Target) => {
         const targetName = target.getTargetName();
         const buildTargetOutputPath = target.getBuildTargetOutputPath();
         // 注册自定义任务CustomTask0
         node?.registerTask({
           name: `${targetName}@CustomTask0`,
           async run() {
             // 提交custom-job.js脚本到worker中执行, 请确保该文件来源可信
             submitWorker(node, this.name, path.join(__dirname, 'scripts', 'custom-job.js', 'runJob'), {
               workInput: {
                 taskName: this.name,
                 outputPath: buildTargetOutputPath,
               }
             });
           },
           // 增加input输入依赖配置
           input(input: TaskInput) {
             if (fs.existsSync(buildTargetOutputPath)) {
               input.file(buildTargetOutputPath);
             }
           },
           // 设置前置依赖任务，SignHap任务会先于本任务执行
           dependencies: [`${targetName}@SignHap`],
           // 设置后置依赖任务，本任务会先于assembleHap任务执行
           postDependencies: ['assembleHap']
         });
         // 注册自定义任务CustomTask1
         node?.registerTask({
           name: `${targetName}@CustomTask1`,
           async run() {
             // 提交custom-job.js脚本到worker中执行, 请确保该文件来源可信
             submitWorker(node, this.name, path.join(__dirname, 'scripts', 'custom-job.js', 'runJob'), {
               workInput: {
                 taskName: this.name,
                 outputPath: buildTargetOutputPath,
               }
             });
           },
           // 增加input输入依赖配置
           input(input: TaskInput) {
             if (fs.existsSync(buildTargetOutputPath)) {
               input.file(buildTargetOutputPath);
             }
           },
           dependencies: [`${targetName}@SignHap`],
           postDependencies: ['assembleHap']
         });
       });
     });

     export default {
       system: hapTasks,
       plugins: []
     }
     ```

  并行效果验证：
  1. 通过Build Analyzer观察，CustomTask0和CustomTask1呈并行执行状态。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/lmFzXsAGQqCelAL7yqIaEQ/zh-cn_image_0000002792862886.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=231784773F08A1CA79024A4FA6EC5989DA867A9969379816668F32E26FA292F4)

  2. 编译构建耗时也得到优化，从一开始的端到端全量构建15s降到10s左右。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/ITsqNQEoTPS7r3PzpnBsQQ/zh-cn_image_0000002793022860.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=65928FBD59BD796CA2B84CB87AAED4A6375D4D63FA78F06D705175E7A1FC8EEB)

## 总结

开发自定义插件和任务时，可从以下几方面实践并验证优化性能问题。

1. 将复杂耗时的业务逻辑封装为独立的HvigorTask，并在插件的apply方法中进行注册。
2. 插件用于组织和管理HvigorTask，不过度参与具体执行。
3. 避免在hvigorfile.ts全局作用域编写同步执行代码，而是使用生命周期钩子函数（如nodesEvaluated）控制执行时机。
4. 自定义任务配置input，声明依赖文件；或者配置output，声明输出文件；连续构建时，确认未变化的任务已被跳过，构建结果显示"UP-TO-DATE"。
5. 耗时任务通过submitWorker分发到worker执行，通过Build Analyzer验证任务并行执行。

