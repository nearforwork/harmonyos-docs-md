# 增量调试

对于大型应用来说，每次修改代码后需要重新构建、推包、安装，整个流程耗时较长。针对该场景，在DevEco Studio和命令行场景中分别提供增量运行调试功能，支持开发者在真机上调试应用时，修改代码后，会识别出代码差异，构建增量包，增量运行调试时只推送增量包，减少大型应用调试推包时间。
> 说明
>
> C++代码增量调试支持API 11及以上版本Stage模型的工程；ArkTS代码增量调试仅支持API 12及以上版本Stage模型工程的资源文件修改。

## 使用DevEco Studio增量调试

### 调试C++代码

1. 在工具栏中，选择调试的设备，并单击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/RVTs_CUISia4POS8l_-VGQ/zh-cn_image_0000002793023274.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E928BC08DCA00DB4225F613B6F0362FE81D1875713CD85CD2D4C781B6A5D9C7E)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Xusf2hCLSGiMF_-TpzdIyA/zh-cn_image_0000002792863310.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCBAB711089965533106A7F7DD1F40CB6B84ACE6E62AB9D4D0879D7CEC2F4310)启动工程。
2. 在修改完代码后，点击**Apply Changes** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/ibDyo-eaRr6X6Z7w1IYbLA/zh-cn_image_0000002792863312.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F09529029F79EC44A34AD662D9F7327516949F9366F9FCFCB106EC7189A1E2B)推送增量包安装至设备。

   点击Apply Changes按钮后，DevEco Studio启动构建的增量构建任务，构建出增量包hqf。增量包构建完成后，将推送安装至设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/x750j_LLSFOrPG4etd3Qig/zh-cn_image_0000002793023278.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=47E552599F3947E8F212EF2A5DB25813493782E8D5C06DDDA2FE8B2C5D1EC3B8)
   > 说明
   >
   > 当前增量运行Apply Changes功能，不支持新建和删除代码文件，不支持修改装饰器相关的代码，不支持在代码中使用import新增引用文件。

### 调试rawfile/resfile资源

从DevEco Studio 5.1.0 Release版本开始支持增量调试rawfile资源。

1. 在工具栏中，选择调试的设备，并单击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/RZHNt8b2TEua0-rxMbQeRQ/zh-cn_image_0000002821743225.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0026B979AD772CB6E745601EFF52DE4390DCBAAD5D94051AEE1DCEAF0B1A3F18)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/J0C5T1DATrWa_I_hb1GPxg/zh-cn_image_0000002821743219.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFA1F5E5D29D954816C3B1499A21FC7DF699F6C53A98377091CBA6C421CCFC32)启动工程。
2. 在工程的资源resources文件目录下的resfile或rawfile目录下，新增或者修改资源文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UYgQp2gIRQ2JLZOW9dTTIQ/zh-cn_image_0000002821743227.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BACD0BD1490DA11B37F28F4FDCDE6D1F365EFC2DBE82187460B19926D654D6E)
   > 说明
   >
   > 当前对rawfile/resfile资源的增量调试，仅支持代码中直接调用的资源文件。

3. 点击**Apply Changes** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/MtoiT8DQS123yeUFdGu89g/zh-cn_image_0000002821823227.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7E5B89D51C77B6FC9186440FE806734735099F5F58BD55B29657491BCCD7F1E)推送增量包安装至设备。

   点击Apply Changes按钮后，DevEco Studio启动构建的增量构建任务，构建出增量包hqf。增量包构建完成后，将推送安装至设备。

## 使用命令行增量调试

### 通过hvigorw构建hqf包

1. 检查待运行模块和依赖模块下是否存在build/config/buildConfig.json文件，如果不存在，先通过DevEco Studio全量运行工程，生成该文件。

   > 说明
   >
   > 如果已执行步骤1，则步骤2和3无需再执行。

2. 根据运行所需的模块，及模块的product、target，编写命令行执行HAP/HSP编译任务，如entry模块依赖HSP模块library：

   ```bash
   hvigorw --mode module -p module=entry@default,library@default -p product=default assembleHap assembleHsp --info --no-daemon
   ```

   关于命令行的使用指导请参考[hvigorw](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-commandline)。

3. 执行hdc命令安装HAP、HSP，关于hdc工具的使用指导请参考[hdc](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc)。

   ```bash
   $ hdc shell mkdir data/local/tmp/99c24fdc44694c05be12491d0a48e139
   $ hdc file send library-default-signed.hsp "data/local/tmp/99c24fdc44694c05be12491d0a48e139"
   $ hdc file send entry-default-signed.hap "data/local/tmp/99c24fdc44694c05be12491d0a48e139"
   $ hdc shell bm install -p "data/local/tmp/99c24fdc44694c05be12491d0a48e139"
   $ hdc shell rm -rf data/local/tmp/99c24fdc44694c05be12491d0a48e139
   $ hdc shell aa start -a {abilityName} -b {bundleName}
   ```

   * abilityName：应用的ability名称。
   * bundleName：应用包名。

4. 如果修改了HAP/HSP模块的rawfile或resfile目录下的资源文件，则需要在对应模块的build/default/intermediates/patch/default目录下新建changedFileList.json并写入修改的文件；如果修改了HAR模块的资源文件，则需要在依赖该HAR的模块下写入修改的文件，示例如下。

   ```json
   {
     "resources": {
       "resFile": [
         {
           "filePath": "D:\\MyApplication\\entry\\src\\main\\resources\\resfile\\test.txt",
           "resourcePath": "D:\\MyApplication\\entry\\src\\main\\resources"
         }
       ],
       "rawFile": [
         {
           "filePath": "D:\\MyApplication\\entry\\src\\main\\resources\\rawfile\\test.txt",
           "resourcePath": "D:\\MyApplication\\entry\\src\\main\\resources"
         }
       ]
     }
   }
   ```

5. 修改C++代码后，执行hqf打包命令，执行完成后可在entry和library模块的输出目录build/default/outputs/default中，找到对应的产物entry-default-signed.hqf和library-default-signed.hqf。

   ```bash
   hvigorw --mode module -p module=entry@default,library@default -p product=default assembleDevHqf --info --no-daemon
   ```

6. 执行hdc命令安装hqf。

   ```bash
   $ hdc shell mkdir data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708
   $ hdc file send library-default-signed.hqf "data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708"
   $ hdc file send entry-default-signed.hqf "data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708"
   $ hdc shell bm quickfix -a -f "data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708" -d -o
   ```

### 通过SDK工具构建hqf包

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/675mOFA0TwGSpl_Xdc-SZQ/zh-cn_image_0000002821743221.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8E2024D72A7722025921E88651169936C7076C9D53ED99855D07017C922CA98 "单击放大")

1. 全量编译应用并安装到设备。

   ```bash
   hdc bm install {hap_path} // 安装包在电脑上，使用该命令，hap_path是安装包路径
   hdc shell bm install -p {hap_path}  // 安装包在设备上，使用该命令
   ```

2. 开发者通过独立的构建流程，识别出希望构建增量hqf包的so，根据ABI编译环境（可查看build-profile.json5的[abiFilters](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-cpp#section0721057575)字段），汇总到某一目录下，例如汇总在change_test目录下，编译环境是arm64-v8a，示例如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/dwOlYqApQByTDL-ZnFx-hA/zh-cn_image_0000002821823225.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F9EAF2C42520F9AFDF1F3EE8C2D2898FC2C31155AC85B05292CC98C766837CB)

3. （可选）进行资源文件修改。如果修改了HAP/HSP模块的rawfile或resfile目录下的资源文件，则需要在对应模块的build/default/intermediates/patch/default目录下新建changedFileList.json并写入修改的文件；如果修改了HAR模块的资源文件，则需要在依赖该HAR的模块下写入修改的文件，示例如下。

   ```json
   {
     "resources": {
       "resFile": [
         {
           "filePath": "D:\\MyApplication\\entry\\src\\main\\resources\\resfile\\test.txt",
           "resourcePath": "D:\\MyApplication\\entry\\src\\main\\resources"
         }
       ],
       "rawFile": [
         {
           "filePath": "D:\\MyApplication\\entry\\src\\main\\resources\\rawfile\\test.txt",
           "resourcePath": "D:\\MyApplication\\entry\\src\\main\\resources"
         }
       ]
     }
   }
   ```

4. 提前准备与已安装应用一致的签名文件。

   可以从工程的build-profile.json5文件中获取到对应的签名文件。

5. 准备patch.json文件，示例如下。

   ```json
   {
       "app" : {
           "bundleName" : "com.ohos.quickfix",
           "versionCode" : 1000000, // 应用版本号
           "versionName" : "1.0.0",
           "patchVersionCode" : 1000000, // 补丁版本号，在每次进行增量调试前，将版本号+1，确保此次增量调试补丁包版本号大于上次增量调试补丁包版本号
           "patchVersionName" : "1000000"  // 与补丁版本号保持一致
       },
       "module" : {
           "name" : "entry",
           "type" : "patch",
           "deviceTypes" : [
               "phone",
               "tablet"
           ],
           "originalModuleHash" : "" // 待修复HAP包的sha256值，置空即可
       }
   }
   ```

6. 在hqf[打包工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/packing-tool#hqf打包指令)目录下（默认在DevEco Studio安装目录\sdk\default\openharmony\toolchains\lib下），执行命令打包，示例如下。

   ```bash
   java -jar app_packing_tool.jar --mode hqf --json-path D:\MyApplication\entry\patch.json --lib-path D:\MyApplication\entry\change_test --resources-path D:\MyApplication\entry\src\main\resources --out-path entry-default-unsigned.hqf --force true
   ```

   关于该命令中需要修改的参数说明如下，其余参数不需要修改：
   * **json-path** ：指定增量包信息patch.json路径，必选，参考[步骤5](#li13802124619204)。


   * **lib-path** ：指定希望构建打包的so路径，参考[步骤2](#li13802194642015)，注意路径不能带上ABI编译环境。
   * **resources-path**：指定希望构建打包的resources资源目录，包含rawfile和resfile目录。


   * **out-path**：指定输出hqf包路径。

7. 在签名工具目录下（默认在DevEco Studio安装目录\sdk\default\openharmony\toolchains\lib下），进行签名，示例如下。

   ```bash
   java -jar hap-sign-tool.jar sign-app -keyAlias "OpenHarmony Application Release" -signAlg "SHA256withECDSA" -mode "localSign" -appCertFile "OpenHarmonyApplication.cer" -profileFile "ohos_provision_release.p7b" -inFile "entry-default-unsigned.hqf" -keystoreFile "OpenHarmony.p12" -outFile "entry-default-signed.hqf" -keyPwd "123456Abc" -keystorePwd "123456Abc"
   ```

   关于该命令中需要修改的参数说明如下，其余参数不需要修改：
   * **keyAlias**：密钥别名。
   * **appCertFile**：申请的调试证书文件，格式为.cer。
   * **profileFile**：申请的调试Profile文件，格式为.p7b。
   * **inFile**：通过打包工具生成的未携带签名信息的hqf。
   * **keystoreFile**：密钥库文件，格式为.p12。
   * **outFile**：经过签名后生成的携带签名信息的hqf。
   * **keyPwd**：密钥密码。
   * **keystorePwd**：密钥库密码。

8. 安装增量hqf包。

   ```bash
   $ hdc shell mkdir data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708
   $ hdc file send entry-default-signed.hqf "data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708"
   $ hdc shell bm quickfix -a -f "data/local/tmp/3b7d97cdf4de41c4aecc465ff5069708" -d -o
   ```

