# 批量导入和批量移除so库

从26.0.1版本开始，DevEco Studio支持批量导入和批量移除基于CMake工程构建生成的so库。若当前工程引用了其他工程模块构建的so库，开发者在当前工程中批量导入so库后，可直接查看so库的源码，实现代码阅读、断点调试与问题定位等功能，避免在多个工程间来回切换，提升开发效率。

## 使用说明

导入其他工程模块so库时，DevEco Studio根据so库的CMake工程的构建信息，将so库的源码关联到当前工程。

CMake工程的构建目录中需包含compile_commands.json文件、CMake File API的请求文件、CMake File API的响应文件，具体说明如下：

|文件|说明|
|:--------------------|:------------------------------------------------------------------------------------------------------------|
|compile_commands.json|编译数据库文件，用于记录每个源文件的编译命令、头文件路径和宏定义。 存放路径：构建目录/compile_commands.json。|
|CMake File API的请求文件|用来通知CMake在配置阶段所需的构建信息。 存放路径：构建目录/.cmake/api/v1/query/codemodel-v2。|
|CMake File API的响应文件|由CMake在配置阶段自动生成，以.json格式文件描述构建系统的结构信息，提供给DevEco Studio解析，实现代码阅读、断点调试与问题定位等功能。 存放路径：构建目录/.cmake/api/v1/reply/。|

执行如下命令生成compile_commands.json文件和codemodel的相关文件：

1. 在工程目录内创建构建目录，如build_ohos。

   ```screen
   mkdir build_ohos
   ```

2. 创建CMake File API的请求文件。

   ```screen
   cmake -E make_directory build_ohos/.cmake/api/v1/query
   cmake -E touch build_ohos/.cmake/api/v1/query/codemodel-v2
   ```

3. CMake配置。

   ```screen
   cmake -S entry/src/main/cpp -B build_ohos -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -DCMAKE_TOOLCHAIN_FILE="deveco安装目录/deveco-studio/sdk/default/openharmony/native/build/cmake/ohos.toolchain.cmake" -G Ninja
   ```

4. 编译。

   ```screen
   cmake --build build_ohos
   ```

5. 构建目录结构如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/Y6R25rAWQO2IcjOle09wpw/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=59D0419CB46D474E5714B99FA70BCA644B0FB3743019C9327B44FB0C25E2400B)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/uMFERhSqQxC-eX-PWEGTUg/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C8BCB1D7E81F890226ACD4430ED777C5128CC01B6F678178A3C2B3F95E4B5EB)

2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/JsFra4RjT9CbPIjDSb0TLA/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=612EF2B0CF5B20CAB4A73D29EA725C89A20B64A52885202F76E4CABD4F24699A)

3. 在**External Libraries** 上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/2lDFE2k5TQ607lDL8r1Hww/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F51691A1989B5A4491A8E128A74158DDC1A7E1F6D3A7643F9C876FC5D52A32C)

4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/7Yj23ypGRaWaHGbczPvOYw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=76118EDB71FD98FDF2B6A4BB37B1887B80DC43E08F4AD35A91D6C3E670A19068)

5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Nb8opIACQYOJfqJEg7c5bw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=5364602ED16D77CE263313A7B67299B36F62F571DA237D4D00A1DD2D7F18C81F)

6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/s9OZSBIYQHuoY7nxcG2mfw/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=226C95F614A9716EBCDC902727BF74CA42E914C3B6FDFBA54D908D01ED50F0D4)

7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Ph0PF2AoTTuVrB32VAyT6A/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9FB4B3A7A3D114976290D15CD108F89F17D821576CEF9404327A4344D95FA84)

8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/qyIi2TdZSD-aZfG3uFfpeg/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BEAF3CB598476B90A2A94BEFDD5FC32DC1419E83976C4362A11206C93812AB3)

## 批量移除so库

1. 点击左侧导航栏的****Project**** 展开工程目录，在****External Libraries**** 上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/4MMYPqyYSz2Ukvgt4IxQ1Q/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D9FCC1559BDB806FDADF93487856235C3FA1BEF50FBFEB15F2FF7FB19954826)

2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/3YbTx3YNTWa0RIlMyFu6HQ/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2C5751B8FC784AF8F6C1A40C818DCCB0BF50951C6B5D3CDD4244B418FD338C2)

3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/G8QqH1sXRmSL2jzzetuw2w/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=90222858079C18BAC904B015B7AD15C9BB30674650C95461B829CABC16E7D68E)

4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/R6onfWMHSXSW2ZuPidI-_A/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261229T071834Z&HW-CC-Expire=31536000000&HW-CC-Sign=334AEE33B78935A0A0C36A90847700E464A75C3B5BBCEDF005430E055877C0B7)

