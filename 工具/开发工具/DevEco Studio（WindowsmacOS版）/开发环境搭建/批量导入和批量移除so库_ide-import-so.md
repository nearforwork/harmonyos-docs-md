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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/a0mzrvv7Rz2-L0iw4XMOBw/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5D72A2C0928BA82AADF69EEA2F38585DA6BCC07C8BA84A7AE1843191A5C76F0)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/6shi3_6MRGSBZAEZ_XrgWQ/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E1836A2E2F6CA2BA75D5765E8AA20E2DE766BF2FA276BAEA1C562B22681455)

2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/4F3HZIgcTse6EmE_YAX5dw/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F48E39A377C0352C625CB1DC69CD81AB0B7D5CE42E9C97D3EDD053553AE4EC6)

3. 在**External Libraries** 上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/hPxA0O8wST6TGqrOH8QTFg/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEA81CA544B80606031FF3462564FC7513BEBEDACED6D61A7437C15A6BF9E70D)

4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/davrFIkgSTWVPRCvfT1-bw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB279E9A3F7C514CF55C023B7D9430084DA589AA7DECC488EABE27CCCB44579B)

5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/gdWWWrdzRgC-wlbO_4SQWw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E70AA6AF8BB55C517FF212672DD8AD398B6BD38406DC4774460F65A03923FC0B)

6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/NxELzO_2SKekqD24C0c1fg/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E443EEF4592B3BC43026AF4F74E197DA548E772AC7D1A87136DEB6DDB712DB98)

7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/xAsFGjnNSJaSg3E5jguOLQ/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=85463691FA71DB96B049EC59067CA183386CD5376E84CA01569F6A58F98A0988)

8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/gf5GvrDoTraZCEyMRVM5AQ/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBAC8037D1B84BD8A611F8F49B58DACC9813305CE54652360863A08325D6E71)

## 批量移除so库

1. 点击左侧导航栏的****Project**** 展开工程目录，在****External Libraries**** 上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/ErlJhbncT-y90x_wMe5p_w/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6BB117C9F8C8DCC4F4F1B419376BBDE77118E1900504D2F30F970E02126F044)

2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/VgtltVggQtG0vwB5VUrKXA/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EF90265C93004916A8533C8E2475346AFD6E127698C6340745DD0E4DE13FF7C)

3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/14dyBcquR6KC1wPJsijKsQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F00C95FADB99C168EEF7069E67C353C81AC6619E8C06F881F5BEA3F533B8E81)

4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JEPxBmw0RouuXPoltJzc4w/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=023A0449B5B36120B88E25A02F4FDDA55CB14EB307E99FF6AC1D2F1C89328CC0)

