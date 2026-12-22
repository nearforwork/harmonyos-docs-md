# 增量调试

对于大型应用来说，每次修改代码后需要重新构建、推包、安装，整个流程耗时较长。针对该场景，在DevEco Studio和命令行场景中分别提供增量运行调试功能，支持开发者在真机上调试应用时，修改代码后，会识别出代码差异，构建增量包，增量运行调试时只推送增量包，减少大型应用调试推包时间。
> 说明
>
> C++代码增量调试支持API 11及以上版本Stage模型的工程；ArkTS代码增量调试仅支持API 12及以上版本Stage模型工程的资源文件修改。

## 使用DevEco Studio增量调试

### 调试C++代码

1. 在工具栏中，选择调试的设备，并单击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/MXvfNbinRMqrIu9LcjrrrA/zh-cn_image_0000002838592059.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DBDAAA64F2A80646AB7B042F069B33D61950E374739ABB38775308C58E34629)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/54MEfx7AQTW7b_iqohwg3w/zh-cn_image_0000002838712071.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=060BCAD2942ECF6F8FB4E9C604D27320120E5FB4F9539904C2EDE94291E8255F)启动工程。
2. 在修改完代码后，点击**Apply Changes** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/7V8Wue2kQ-ydJxu2CFrVew/zh-cn_image_0000002838592053.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF91DF099CEB05D1F44D405D24009EDABD931A52D71EC684432843BF4704F362)推送增量包安装至设备。

   点击Apply Changes按钮后，DevEco Studio启动构建的增量构建任务，构建出增量包hqf。增量包构建完成后，将推送安装至设备。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/UQr8Gc3-TrOnhHicNqSt2g/zh-cn_image_0000002810432144.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5BA10A4C69910A2806B9EEE487E01DBC9042B4B0E991197F17F7149248C9920)
   > 说明
   >
   > 当前增量运行Apply Changes功能，不支持新建和删除代码文件，不支持修改装饰器相关的代码，不支持在代码中使用import新增引用文件。

### 调试rawfile/resfile资源

从DevEco Studio 5.1.0 Release版本开始支持增量调试rawfile资源。

1. 在工具栏中，选择调试的设备，并单击**Run** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/SwJGawvXSxWy87Wua40M7g/zh-cn_image_0000002838592055.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=0586406573BC948C50FFFB48A53A58C099B0D22B94A801AEC6F48C40A3D98331)或**Debug** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/DmyFcjNhTqq7gkZ-hxeUZw/zh-cn_image_0000002838592057.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8107C37A570F18026029C5E18C145E3FB5D0817FA3E64177DFBA8E79E06208F)启动工程。
2. 在工程的资源resources文件目录下的resfile或rawfile目录下，新增或者修改资源文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/ser4vUSERLeOWUZFMqJlbA/zh-cn_image_0000002810592138.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AB0B1C582DBBC9599D9A23711109671953B8C3AC85EFD6D10B04520A90CD0C2)
   > 说明
   >
   > 当前对rawfile/resfile资源的增量调试，仅支持代码中直接调用的资源文件。

3. 点击**Apply Changes** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/Ih-8-gsUS7Kq90uvcdMk5Q/zh-cn_image_0000002838712077.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E0829BB6D40E7860616FCB6F2CA3A3B5684FCA2758B63822ED5B6AAF16CFA80)推送增量包安装至设备。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/OeeWAUhtQGewaLGAIYwHHw/zh-cn_image_0000002810432142.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDC84362C0CAAB51D4AE9106A8FA1907CCC7049472ED68BE9AB19C94B454148E "单击放大")

1. 全量编译应用并安装到设备。

   ```bash
   hdc bm install {hap_path} // 安装包在电脑上，使用该命令，hap_path是安装包路径
   hdc shell bm install -p {hap_path}  // 安装包在设备上，使用该命令
   ```

2. 开发者通过独立的构建流程，识别出希望构建增量hqf包的so，根据ABI编译环境（可查看build-profile.json5的[abiFilters](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-cpp#section0721057575)字段），汇总到某一目录下，例如汇总在change_test目录下，编译环境是arm64-v8a，示例如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/h43F-xs_QuaQ8sGEZNtYSA/zh-cn_image_0000002810432146.png?HW-CC-KV=V1&HW-CC-Date=20261219T031102Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAA00EDD21605E50EC042131C12639946AC3448B96BFA947457EA624C8F1CD14)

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

