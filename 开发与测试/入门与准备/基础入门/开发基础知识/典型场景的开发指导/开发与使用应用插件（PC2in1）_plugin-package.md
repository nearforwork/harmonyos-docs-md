# 开发与使用应用插件（PC/2in1）

插件包是基于[HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)的共享包组件，用于扩展宿主应用（加载并运行插件的应用程序）的功能。插件通常由第三方开发者或宿主应用开发者创建，旨在为宿主应用提供额外的特性或服务，例如专业设计软件通过插件为不同行业提供定制能力。插件运行依赖系统能力，例如调用ArkTS接口、使用Ability组件等。若插件自身不依赖系统能力，则可沿用应用原有的插件打包方式，无需采用HSP形式。插件不能独立运行，必须依赖宿主应用提供的运行环境和功能支持。

## 需要权限

宿主应用使用插件需申请ohos.permission.kernel.SUPPORT_LOCAL_PLUGIN权限，具体申请方式请参考[声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions-in-acl)。

```JSON5
"requestPermissions": [
  {
    "name": "ohos.permission.kernel.SUPPORT_LOCAL_PLUGIN"
  }
]
```

## 开发应用插件

本章节介绍如何在DevEco Studio中完成应用插件包的工程配置、签名设置与编译打包，帮助开发者快速构建可被宿主应用集成的HSP插件包。

### 工程配置

1. 插件包本质上是动态共享包HSP，参考[创建HSP模块](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hsp#section79378499185)在工程中创建插件模块plugin。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/zmucJf6wQq2GASFdT7LYWA/zh-cn_image_0000002834384157.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B84B2CD1985DB97FE62981FB304AD223AB1C2B3BC9F382ABC830711EAACC003C)
2. 在[app.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-configuration-file)中配置bundleType字段为appPlugin，该字段表示当前包为应用的插件包，bundleName为插件的包名。

   ```JSON5
   {
     "app": {
       "bundleName": "com.example.plugin",
       "vendor": "example",
       "versionCode": 1000000,
       "versionName": "1.0.0",
       "buildVersion": "1",
       "icon": "$media:layered_image",
       "label": "$string:app_name",
       "bundleType": "appPlugin"
     }
   }
   ```

3. 选择DevEco Studio菜单栏中的File > Project Structure，在Signing Configs页面勾选Automatically generate signature。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/irI8CLROSBmsuAMGmGbpcA/zh-cn_image_0000002805984466.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=B474CA4CF866E97FD048AB6999849C4C829E7E92C32B3D5079179E987115E975)

### 编译打包

1. 选中工程目录中插件模块的文件目录，通过DevEco Studio菜单栏的Build > Make Module ${libraryName}进行编译构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/a9UClSdHRo67GjmVCHzGrA/zh-cn_image_0000002834464153.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3002440128F6615308354D4D036076E0BB12B1A4028E4642FF95876AFE29873)
2. 编译完成后，会在工程目录中生成对应的产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/efy0rIuJR4Gu3iAbmiNaog/zh-cn_image_0000002806144400.png?HW-CC-KV=V1&HW-CC-Date=20261215T061716Z&HW-CC-Expire=31536000000&HW-CC-Sign=D479BFB909B5EC299EEF6823756D34A8D977DF6C2514A52B5B9AD3EC8CC8B48B)

## 使用应用插件

本章节介绍宿主应用如何安装、更新和卸载应用插件，以及如何通过调用插件接口将插件能力集成到宿主应用中。

### 安装或更新插件

1. 将插件包HSP放在宿主应用可访问的目录下，例如/storage/Users/currentUser或者宿主应用自身的沙箱目录。

2. 在宿主应用的[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)配置文件的requestPermissions字段中申请ohos.permission.kernel.SUPPORT_LOCAL_PLUGIN权限。

3. 参考以下示例代码，在宿主应用中调用[installLocalPlugin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-pluginbundlemanager#pluginbundlemanagerinstalllocalplugin)接口安装插件。

   ```TypeScript
   import { pluginBundleManager } from '@kit.AbilityKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   // ...
   let pluginPaths: string[] = ['/storage/Users/currentUser/plugin.hsp'];

   pluginBundleManager.installLocalPlugin(pluginPaths)
     .then(() => {
       console.info('installLocalPlugin success');
     }).catch((err: BusinessError) => {
     console.error(`installLocalPlugin errData is errCode:${err.code}  message:${err.message}`);
   });
   // ...
   ```

> 说明
>
> * 更新插件后，依赖宿主应用重新加载或重启宿主应用生效。
> * 如果插件包HSP放置在/storage/Users/currentUser目录下，宿主应用还需要额外申请ohos.permission.READ_WRITE_USER_FILE权限。

### 查询插件

在宿主应用中调用[getAllLocalPluginInfoForSelf](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-pluginbundlemanager#pluginbundlemanagergetalllocalplugininfoforself)接口查询插件的信息。

```TypeScript
import { pluginBundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...
pluginBundleManager.getAllLocalPluginInfoForSelf().then((data): void => {
  console.info('getAllLocalPluginInfoForSelf plugin data is' + JSON.stringify(data));
}).catch((err: Error): void => {
  const businessErr = err as BusinessError;
  console.error(`getAllLocalPluginInfoForSelf errData is errCode:${businessErr.code}  message:${businessErr.message}`);
});
// ...
```

### 卸载插件

在宿主应用中调用[uninstallLocalPlugin](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-pluginbundlemanager#pluginbundlemanageruninstalllocalplugin)接口卸载插件。

```TypeScript
import { pluginBundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...
let pluginBundleName: string = 'com.example.plugin';

pluginBundleManager.uninstallLocalPlugin(pluginBundleName)
  .then(() => {
    console.info('uninstallLocalPlugin success');
  }).catch((err: BusinessError) => {
  console.error(`uninstallLocalPlugin errData is errCode:${err.code}  message:${err.message}`);
});
// ...
```

## 调用插件能力

本章节介绍如何使用插件中提供的功能。应用可以通过import的方式引用插件。

```ts
import native from 'plugin';

export function nativeMulti(a: number, b: number): number {
  let result: number = native.multi(a, b);
  return result;
}
```

该场景下，开发者可以使用插件包的上下文获取插件资源。通过[createPluginModuleContext](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-application#applicationcreatepluginmodulecontext19)接口创建context，然后从context中获取相关信息。

```ts
import { AbilityConstant, UIAbility, application, common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    let moduleContext: common.Context;
    try {
      application.createPluginModuleContext(this.context, 'com.example.pluginBundleName', 'pluginModuleName')
        .then((data: common.Context) => {
          moduleContext = data;
          console.info('createPluginModuleContext success!');
        })
        .catch((error: BusinessError) => {
          let code: number = (error as BusinessError).code;
          let message: string = (error as BusinessError).message;
          console.error(`createPluginModuleContext failed, error.code: ${code}, error.message: ${message}`);
        });
    } catch (error) {
      let code: number = (error as BusinessError).code;
      let message: string = (error as BusinessError).message;
      console.error(`createPluginModuleContext failed, error.code: ${code}, error.message: ${message}`);
    }
  }
}
```

