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

  2. 打开Chrome调试页面：chrome://inspect/#devices： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/Z_Ts6pOdQeqI9dJlBnMmIA/zh-cn_image_0000002658928587.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ACB3421779C6B6FFE99A69F642081CCAFF3C0794A8862482C626E09AF2ABD6A "点击放大")

  3. 勾选"Discover network targets"，点击Configure按钮： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ivb8b74-RtSe76yCotWExQ/zh-cn_image_0000002658808637.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C76F4F659BE3D9D38E3AD0445E5F632E5E01A6A4115EB6AC488D1A3CB0F0778 "点击放大")

  4. 配置监听接口，勾选"Enable port forwarding"，点击Done： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/32ooGhh8SZGRFJS3aO2q_Q/zh-cn_image_0000002628569272.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=81C42A0BAD73D1C7337E57CF24D68F1C0E8A10E487856F366DBC46079FEE319C "点击放大")

  5. 回到DevEco Studio界面，执行构建： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/nnqyC0KdRayyvFHqtBwn-A/zh-cn_image_0000002628409366.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7ECBCA416761E4E683058EE8D9EAC52A97A8AC9D4DADB7D182DD1288B4195FF "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Q8NBNB2yTDKBhci6ghmRZg/zh-cn_image_0000002658928589.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFE5916EDA36FE6786D0A2606CDB468FF9BC042911CD3778E4F17E7E7A2233C9 "点击放大")
  6. 切换至Chrome调试页面，点击"inspect"，即可开始调试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/PkwM64yMRwSuzQadg3uvdg/zh-cn_image_0000002658808639.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C211A57D5CA1EA50712416782E3FA134F131620089588E5080334CDAF8522B7 "点击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/pC6HX8WYQHmkuvTKsZ0nBg/zh-cn_image_0000002628569274.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=8122B3B8645D4783584C460E0E955BC71B6FB78B3FD514ECD08F8D8015C0AC40 "点击放大")
  7. 调试如果开启了[守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon)，二次构建时会因守护进程还在出现以下报错，[关闭当前工程的守护进程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-daemon#section298519112359)重新执行步骤5即可：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/RW-TVnCGSce-EvF2Z04MPw/zh-cn_image_0000002628409368.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B24111EF3BF799A71AD367B2954515A7F676C644A9E08294F1295A17B1D020D "点击放大")

