# 开发指导

下面通过单团队、元服务分包和应用支持按需加载开发场景详细介绍一下开发态代码复用的开发流程：

1. 创建应用工程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/OXVI_Z0XSqW60i_if24CpQ/zh-cn_image_0000002152570144.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D84738098E1DD295A4FC6495C27694255F97B4CC1B87617EAB63FF61DE9CB8F "单击放大")


2. 在工程根目录的build-profile.json5文件中新增一个元服务的product。

   ```json
   {
       "name": "atomicServiceHsp",
       "compatibleSdkVersion": "5.0.0(12)",
       "bundleName": "com.atomicservice.5765880207853289681",
       "bundleType": "atomicService",
       "runtimeOS": "HarmonyOS"
   }
   ```

   > 说明
   >
   > 需要将元服务product的bundleName替换成开发者自己在HarmonyOS 开发者中心申请的元服务的bundleName。


3. 创建元服务product的签名文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/7tq5iel5RSWKY0cxIa2LGw/zh-cn_image_0000002152570148.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C03FB6120B6C8E34051348CC44D90A65E401DEA0C8A950DD312961F689B34DA2 "单击放大")


4. 配置元服务product的签名文件。

   ```json
   {
       "name": "atomicServiceHsp",
      "signingConfig": "atomicServiceHsp",
       "compatibleSdkVersion": "5.0.0(12)",
       "bundleName": "com.atomicservice.5765880207853289681",
       "bundleType": "atomicService",
       "runtimeOS": "HarmonyOS",
       "icon": "$media:app_icon"
   }
   ```


5. 在工程的AppScope目录右键新建元服务product的资源目录resourceAtomicServiceHsp，以及新增元服务product的label和icon对应的资源文件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/IyHCVMycTyOuWXDZrvwDYw/zh-cn_image_0000002152570152.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EB818BA8C86F07E7D4295722E8082862345761673077B1DC4A66559C0D848AF "单击放大")


6. 在工程根目录的build-profile.json5文件中配置元服务product产物的资源目录、label、icon和version。

   ```json
   {
       "name": "atomicServiceHsp",
       "signingConfig": "atomicServiceHsp",
       "compatibleSdkVersion": "5.0.0(12)",
       "bundleName": "com.atomicservice.5765880207853289681",
       "bundleType": "atomicService",
       "runtimeOS": "HarmonyOS",
       "icon": "$media:app_icon",
   "label": "$string:app_name",
   "versionCode": 1000000,
   "versionName": "1.0.0",
   "resource": {
   "directories": [
   "./AppScope/resourceAtomicServiceHsp"
   ]
   }
   }
   ```


7. 切换当前工程选择的product为元服务的product ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/wGMfQLmdQOSUMpnpIoNTWg/zh-cn_image_0000002188008989.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=E80FB20DD602397DFF512D6D43F5F7EACB0C4A3CFC6B41E25D9F60AAD9025160 "单击放大")


8. 创建元服务的相关模块。 atomicServiceHsp模块：entry类型模块，作为元服务的入口，模块包含UIAbility。

   hsp模块：shared类型模块，承载元服务首页的实现，并可以作为共享模块被应用复用。

   subPkgHsp模块：shared类型模块，承载元服务分包页面（元服务二级页面），并可以作为共享模块被应用复用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/HkfZ0uWFSCKQeR7XOJ7w7Q/zh-cn_image_0000002188008993.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D41ED1307CFDF27C0475BCF7707F8FACF6239BF3769658E7A73A3649172EA22 "单击放大")


9. 实现元服务的所有页面。 在atomicServiceHsp模块中实现空页面：

   ```ts
   // src/main/ets/pages/Index.ets
   @Entry
   @Component
   struct Index {
     pageStack : NavPathStack = new NavPathStack();

     build() {
       Navigation(this.pageStack){
       }
       .hideNavBar(true)
     }
   }
   ```

   在hsp模块中实现元服务首页：

   ```screen
   // src/main/ets/components/PageOneHsp.ets
   @Builder
   export function PageOneHspBuilder() {
     PageOneHsp()
   }
   @Component
   struct PageOneHsp {
     pathStack: NavPathStack = new NavPathStack()
     build() {
       NavDestination() {
         Column() {
           Button('元服务hsp分包页面').margin({ top: 20 })
         }
       }
       .title('元服务hsp首页')
       .margin({ top: 100 })
       .onReady((context: NavDestinationContext) => {
         this.pathStack = context.pathStack
       })
     }
   }
   ```

   在hsp模块的resources/base/profile/router_map.json配置[系统路由表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-navigation-jump#配置路由表)信息：

   ```json
   {
     "routerMap": [
       {
         "name": "PageOneHsp",
         "pageSourceFile": "src/main/ets/components/PageOneHsp.ets",
         "buildFunction": "PageOneHspBuilder",
         "data": {
           "description" : "this is PageOne"
         }
       }
     ]
   }
   ```

   在hsp模块的module.json5文件中配置系统路由表：

   ```json
   {
     "module": {
       "name": "hsp",
       "type": "shared",
       "description": "$string:shared_desc",
       "routerMap": "$profile:route_map",
       "deviceTypes": [
         "phone",
         "tablet"
       ],
       "deliveryWithInstall": true,
     }
   }
   ```

   在subPkgHsp模块中实现元服务二级页面：

   ```ts
   // src/main/ets/components/SubPkgPageOneHsp.ets
   @Builder
   export function SubPkgPageOneHspBuilder() {
     SubPkgPageOneHsp()
   }
   @Component
   struct SubPkgPageOneHsp {
     pathStack: NavPathStack = new NavPathStack()
     build() {
       NavDestination() {
         Column(){
           Text('这是元服务hsp分包页面').margin({ top: 100 })
         }.width('100%').height('100%')
       }
       .title('元服务hsp分包页面')
       .margin({ top: 100 })
       .onReady((context: NavDestinationContext) => {
         this.pathStack = context.pathStack
       })
     }
   }
   ```

   在subPkgHsp模块的resources/base/profile/router_map.json配置系统路由表信息：

   ```json
   {
     "routerMap": [
       {
         "name": "SubPkgPageOneHsp",
         "pageSourceFile": "src/main/ets/components/SubPkgPageOneHsp.ets",
         "buildFunction": "SubPkgPageOneHspBuilder",
         "data": {
           "description" : "this is SubPkgPageOneHsp"
         }
       }
     ]
   }
   ```

   在subPkgHsp模块的module.json5文件中配置系统路由表：

   ```json
   {
     "module": {
       "name": "subPkgHsp",
       "type": "shared",
       "description": "$string:shared_desc",
      "routerMap": "$profile:route_map",
       "deviceTypes": [
         "phone",
         "tablet"
       ],
       "deliveryWithInstall": true,
     }
   }
   ```


10. 配置元服务分包依赖关系和预加载关系，并实现跨模块页面路由。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/m3LeGf9aQgusx0gh0mjNVg/zh-cn_image_0000002188008985.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E56C00C3604B9B86CFC6D320BB1DF147831EE701E26D1FBE63D5778A38920B "单击放大")

    > 说明
    > * atomicServiceHsp模块是首页空页面，首页的加载依赖hsp模块，所以需要在atomicServiceHsp模块的oh-package.json5页面中配置dependencies依赖关系，在分发阶段atomicServiceHsp模块构建的hap包和依赖的hsp模块构建的hsp包会同时下载安装。
    > * [元服务分包](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-subpackage-loading)的目的是为了减小元服务包大小，并且subPkgHsp模块和其他模块不存在强依赖关系，所以subPkgHsp模块和其他两个模块之间不需要配置dependencies依赖关系，分发阶段subPkgHsp模块构建的hsp包可以单独下载安装。
    > * 为了避免出现元服务首页首次路由到元服务分包页面会有1-2秒的分包加载等待时长问题，需要在atomicServiceHsp模块的module.json5文件中配置[预加载](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-preparing-for-loading)subPkgHsp模块。

    在atomicServiceHsp模块的oh-package.json5页面中配置依赖关系：

    ```screen
    {
      "name": "atomicservicehsp",
      "version": "1.0.0",
      "description": "Please describe the basic information.",
      "main": "",
      "author": "",
      "license": "",
      "dependencies": {
    "hsp": "file:../hsp"
    }
    }
    ```

    在atomicServiceHsp模块的Index.ets页面中增加自动路由到hsp模块的PageOneHsp.ets页面的逻辑代码：

    ```screen
    // src/main/ets/pages/Index.ets
    @Entry
    @Component
    struct Index {
      pageStack : NavPathStack = new NavPathStack();

      build() {
        Navigation(this.pageStack){
        }.onAppear(() => {
    this.pathStack.pushPathByName("PageOneHsp", null, false);
    })
        .hideNavBar(true)
      }
    }
    ```

    在hsp模块的PageOneHsp.ets页面，增加点击按钮路由到subPkgHsp模块的SubPkgPageOneHsp页面的逻辑代码：

    ```ts
    @Builder
    export function PageOneHspBuilder() {
      PageOneHsp()
    }
    @Component
    struct PageOneHsp {
      pathStack: NavPathStack = new NavPathStack()
      build() {
        NavDestination() {
          Column() {
            Button('元服务hsp分包页面').onClick(() => {
    this.pathStack.pushPathByName("SubPkgPageOneHsp", null, false);
    }).margin({ top: 20 })
          }
        }
        .title('元服务hsp首页')
        .margin({ top: 100 })
        .onReady((context: NavDestinationContext) => {
          this.pathStack = context.pathStack
        })
      }
    }
    ```

    在atomicServiceHsp模块的module.json5文件中配置预加载subPkgHsp模块：

    ```json
    "atomicService": {
      "preloads": [
        {
          "moduleName": "subPkgHsp"
        }
      ]
    },
    ```

    到此为止，我们的元服务就已经完成开发了，下面我们看一下如何将元服务的代码复用到应用中。


11. 编辑工程根目录的build-profile.json5文件，将元服务hsp模块和subPkgHsp模块applyToProducts到应用的product（default），实现代码复用。

    ```screen
    {
        "name": "hsp",
        "srcPath": "./hsp",
        "targets": [
            {
                "name": "default",
                "applyToProducts": [
                    "default",
                    "atomicServiceHsp"
                ]
            }
        ]
    },
    {
        "name": "subPkgHsp",
        "srcPath": "./subPkgHsp",
        "targets": [
            {
                "name": "default",
                "applyToProducts": [
                    "default",
                    "atomicServiceHsp"
              ]
            }
        ]
    }
    ```


12. 在entry模块的Index.ets页面实现点击按钮跳转到元服务首页的功能：

    ```ts
    // Index.ets
    @Entry
    @Component
    struct Index {
      pageStack: NavPathStack = new NavPathStack();
      build() {
        Navigation(this.pageStack) {
          Column() {
            Button('应用通过hsp复用元服务代码').onClick(() => {
    this.pathStack.pushPathByName("PageOneHsp", null, false);
    })
              .margin({ top: 20 })
          }
        }
        .title('应用首页')
      }
    }
    ```

    这样就完成了应用和元服务开发态代码复用开发。

