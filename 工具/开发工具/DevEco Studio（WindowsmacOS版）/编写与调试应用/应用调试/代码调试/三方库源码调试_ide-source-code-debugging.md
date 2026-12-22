# 三方库源码调试

三方共享包分为静态共享包HAR和动态共享包HSP，两种共享包的源码调试方式有所区别，具体请查看以下指导。

## 区分字节码HAR和源码HAR

HAR包分为字节码HAR和源码HAR，同时满足以下两个条件的是字节码HAR，否则是源码HAR，更多关于如何构建源码HAR和字节码HAR的指导请查看[构建HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-har)。

1. 查看HAR包的ets目录下存在.abc文件。
2. 查看HAR包的oh-package.json5文件，存在byteCodeHar字段并且值为true。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/aDQPB35XTIOCupyqYseOBQ/zh-cn_image_0000002838711215.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E43D51ED4B12EC1FB85B987C5A331CE8917FAE2419E46E61F35A1A347219A28)

## 字节码HAR调试

### C++代码调试

如果HAP/HSP引用字节码HAR包，同时HAR包中包含C++代码，参考以下步骤对该HAR包进行调试。

1. 点击**Run > Edit Configurations > Debugger** **>** **Symbol Directories** 页签，点击**+** ，添加带调试信息的so文件，so文件在{ProjectPath}/{ModuleName}/build/{product}/intermediates/libs/default/arm64-v8a路径下。 说明
   >
   > 在工程级或模块级build-profile.json5中添加strip字段并设置为false，可以生成带调试信息的so文件，具体请参考[配置CPP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-cpp#section2182144382320)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/dmQdFCsCQP-0GptNFUOGcQ/zh-cn_image_0000002810431306.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=F02F0FC8CAEBAABE9100D4A4162271B633BE6873C24772FE365BD93A4DB0DDCE)
2. DevEco Studio调试应用时会优先加载配置的so文件，本地so文件包含调试信息时，可以正常调试源码。由于so的源码文件信息为编译时的文件路径，若与本地的源码文件路径不一致时，需要关联源码文件，有两种方式：
   * 方式一：可以在**LLDB Startup Commands** 页签中添加命令做映射，示例如下。

     ```bash
     settings set -- target.source-map {old-path} {new-path}
     ```

     * old-path：编译时的文件路径。
     * new-path：本地的源码文件路径。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/rcG1mUKMR4W5WRipyeKliw/zh-cn_image_0000002810431296.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CF552F5EF12E32E811D0D47CFC0B33D26B68EABC96ACD8D6E34D9A1BB3A7922)
   * 方式二：当Step Into进入汇编代码后，会弹出源码关联的提示，请点击**Select file** ，选择本地对应C++源码进行关联。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/5nXDLhh0Q8uBuhP6Jq5FZQ/zh-cn_image_0000002838711233.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B67352DA705FAD5103CBF5F7E794BB00D1953871591F97B0734B70C342C163E)

### ArkTS代码调试

假如在工程A（HAR包工程）中以debug模式编译得到字节码HAR包，工程B（主工程）中引用该字节码HAR包，并且本地有HAR包的源码，要调试该字节码HAR，有两种方式：在主工程中调试或在HAR包工程中调试。
> 说明
>
> release模式编译的字节码HAR不支持调试。

* **方式一：在主工程中调试。**
  1. 在主工程中导入字节码HAR对应的模块，确保模块的层级目录与HAR包工程的保持一致，例如HAR模块都在工程根目录下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/JnHo5Q4sSHCrRWT-JjvzPw/zh-cn_image_0000002838711225.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6D41DD7037E65700B8E1950BA22871F36FB00C2A7CA60CE4F38D54A09E95B90)

  2. 导入成功后，由于debug模式编译的字节码HAR中包含[sourceMap](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-exception-stack-parsing-principle)，调试时默认会关联当前工程的源码，此时可以在HAR模块上直接添加断点。
* **方式二：在HAR包工程中调试，** **通过修改前缀配置进行attach调试。**
  1. 在HAR包工程新建一个entry类型的demo主模块，如果主模块已存在则跳过本步骤。
  2. 在demo主模块的oh-package.json5中配置对字节码HAR包的依赖。

     ```json5
     // demo主模块的oh-package.json5
     "dependencies": {
       "@ohos/test_stage_ets_library": "file:./lib/test_stage_ets_library.har",
     }
     ```

     > 说明
     >
     > 如果在demo主模块的oh-package.json5中，配置对字节码HAR模块的依赖，如file:../test_stage_ets_library，调试时可能导致断点无效。
  3. 在HAR包工程主模块中调用HAR模块的接口，确保编译后主模块的sourceMap文件中包含HAR模块的相关信息。
  4. 构建HAR包工程，打开主模块的sourceMap，根据HAR的oh-package.json5中的name进行查找，将Index文件的前缀路径记录为localUrl，例如以下的demo|test_stage_ets_library|1.0.0。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/F4apYtAORMujTVdApdT9Ag/zh-cn_image_0000002838591205.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F70A33795DB3EDFCA3E511DC8268193B8E79BABB658E877874B9E9DBDE668F0)

  5. 主工程应用在设备上运行起来后，在HAR包工程中通过attach方式对该应用进行调试，在Debug窗口获取程序加载时的前缀，记录为remoteUrl，例如以下的entry|@ohos/test_stage_ets_library|1.0.0。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/jPj0paVDSCyeKQbAk9FA1A/zh-cn_image_0000002810591292.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=11C281B96FA705391B6D53237D7C42F4CAECEE71845379886414B68381DFF9A4)

  6. 点击**Run > Edit Configurations > Debugger** **> ArkTS Source Pairs** ，点击**+** ，填写前两个步骤获取到的**remoteUrl** 和**localUrl** 。
     * remoteUrl：应用程序加载HAR包的前缀路径。
     * localUrl：本地生成sourceMap中HAR的前缀路径。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/tsOJVou-Qi6LkUAygXrncw/zh-cn_image_0000002810591306.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E41A2B70FEE7781753E6ED97F543CA640DBAF236EDD45D235847E1854D08E28)
  7. 在HAR包工程中重新通过attach方式对主工程应用进行调试，此时可以在HAR模块上添加断点进行调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/Qg8Q381jRBu_YWgGvH31kw/zh-cn_image_0000002810591296.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C86E5475E77504C87E5B43B35DBE7570697F214413AABBFD34EE135012FEC20)

  > 说明
  >
  > 如果在HAR包工程中同时配置[Symbol Directories](#section177418333199)和ArkTS Source Pairs，可同时attach调试ArkTS和C++断点。

## 源码HAR调试

### C++代码调试

如果HAP/HSP引用源码HAR包，同时HAR包中包含C++代码，可参考[字节码HAR](#section177418333199)进行调试。

### ArkTS代码调试

工程中引用源码HAR包，对该HAR包进行调试，根据本地是否有源码，调试方式分别如下：

* 如果HAR包在本地没有对应源码，此时应用构建打包时引用的源码来源是工程级oh_modules目录下的源码，只能针对oh_modules下的源码进行调试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/DrizU2GFTWSI6Ws66zsRWw/zh-cn_image_0000002838711227.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A436E2061C98308EE19D51E865F9DB07CB92C0D3C382F956C61B97BA5E252F81)

* 如果HAR包在本地有对应源码，调试时可关联本地源码以实现对源码的调试，有两种方式。
  * 方式一：参考[字节码HAR调试](#section1035165781918)。
  * 方式二：当Step Into进入oh_modules中的ets代码后，会弹出源码关联的提示时，请点击**Choose Sources** ，选择本地对应ets源码进行关联。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/yoMtvVZ0TxCYZv1RQHRPrA/zh-cn_image_0000002838591217.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7016A03499B6319DAA09A71B28F83A95A92E7263BC2A1F693362DAC0D45C1BD)

## HSP源码调试

如果要调试HSP源码，需要将源码置于本地工程模块下，参考[字节码HAR的方式一](#li17359570194)进行调试。

