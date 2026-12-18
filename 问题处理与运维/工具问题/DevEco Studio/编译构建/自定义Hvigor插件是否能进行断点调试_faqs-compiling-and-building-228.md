# 自定义Hvigor插件是否能进行断点调试

## 问题现象

自定义Hvigor插件如何调试？

## 背景知识

* Hvigor允许开发者实现自己的插件，开发者可以定义自己的构建逻辑，并与他人共享，参考[开发Hvigor插件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-plugin)。
* Node.js的Inspector模块是用于启用和管理V8 Inspector的内置模块，它允许开发者通过Chrome DevTools远程调试和检查运行中的Node.js应用程序。

## 解决方案

* hvigorfile.ts文件暂时不支持在DevEco Studio调试。
* 可借助Node.js的Inspector模块通过Chrome DevTools进行断点调试，具体步骤如下：
  1. 在hvigorfile.ts通过open启动调试器并等待连接：

     ```screen
     import { hapTasks } from '@ohos/hvigor-ohos-plugin';
     import { HvigorPlugin, HvigorNode } from '@ohos/hvigor';
     import { open } from 'inspector';

     /**
     * open(port?: number, host?: string, wait?: boolean): void
     * port：用于监听检查器连接的端口。
     * host：用于监听检查器连接的主机。
     * wait：阻塞直到有客户端连接。
     */
     open(9229, undefined, true);

     // 自定义插件
     function customPlugin(): HvigorPlugin {
       return {
         pluginId: 'customPlugin',
         apply(node: HvigorNode): void {
           debugger
           console.info("hello customPlugin");
         }
       }
     }

     export default {
       system: hapTasks,/* Built-in plugin of Hvigor. It cannot be modified. */
       plugins: [
         customPlugin()
       ]      /* Custom plugin to extend the functionality of Hvigor. */
     }
     ```

  2. 打开Chrome调试页面：chrome://inspect/#devices： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/Z_Ts6pOdQeqI9dJlBnMmIA/zh-cn_image_0000002658928587.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=00306F504DCF23AC34F0B76EB8C835B301239A7AB4218B6F6ABD99749323F3CC "点击放大")

  3. 勾选"Discover network targets"，点击Configure按钮： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ivb8b74-RtSe76yCotWExQ/zh-cn_image_0000002658808637.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=99A9B7020DC87F59A2220E6710FAE9F169C2012F2070F44A21E37D8766748F87 "点击放大")

  4. 配置监听接口，勾选"Enable port forwarding"，点击Done： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/32ooGhh8SZGRFJS3aO2q_Q/zh-cn_image_0000002628569272.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=679D77980C77297E3E0B70E37DDC6433D57A29D16C90B3559C941EFB4C7D0E56 "点击放大")

  5. 回到DevEco Studio界面，执行构建： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/nnqyC0KdRayyvFHqtBwn-A/zh-cn_image_0000002628409366.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FCCB30383019B2960576862B05F55B1859AC4791ADFB0AA5BC543FB1A7D2D60 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Q8NBNB2yTDKBhci6ghmRZg/zh-cn_image_0000002658928589.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44AFEFDF7AF36432D373054C5FEE6D8F626936893F815B70D7180E07B7041F2 "点击放大")
  6. 切换至Chrome调试页面，点击"inspect"，即可开始调试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/PkwM64yMRwSuzQadg3uvdg/zh-cn_image_0000002658808639.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CC08772D3ABD8F70B122B16E671BBC8E841BF2308CA9BF8EEB7ADA843DE4A0B "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/pC6HX8WYQHmkuvTKsZ0nBg/zh-cn_image_0000002628569274.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B1649A22AB9BFAC57E334775F0E334CFFA9E24CCA6105E9091D8DBD23145D92 "点击放大")
  7. 调试如果开启了[守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon)，二次构建时会因守护进程还在出现以下报错，[关闭当前工程的守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon#section298519112359)重新执行步骤5即可：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/RW-TVnCGSce-EvF2Z04MPw/zh-cn_image_0000002628409368.png?HW-CC-KV=V1&HW-CC-Date=20261218T061638Z&HW-CC-Expire=31536000000&HW-CC-Sign=924A5E0FBF321F0C4A6569C9B522C6EEE5599EF68A595CBD9A6BFBBC813DE8FE "点击放大")

