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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/14DCwNg9S669ZX4FbCg_8g/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEDD32C57984F026DEFB26ADD939D53719B9E2E0808053EE80AA86968FB54AEB)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/2owR071uQJy35_S_qWi5GA/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A3F7697BD63C2C98379B58ECFFF7A1C8F31DA7F7AF953C4D97B269100B67B8C)

2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/69tVtL3FQaeLFHRgIz623g/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DBEDE170C7F22AA9801628056932E39C2F8D7A9D0DFC7C63C88A9CABB8EBD06)

3. 在**External Libraries** 上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Vn2-LoBKT32gaObtV3mXOQ/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9EEFE2957011C91C55F9BEE092ABF583501A39E0BC840317E27545E2914BF9E)

4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/hX5O9bLaRx-cCDR7wQH2GA/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C6B7EC5045E65D06613CF85B16205E11EC59E55FBBD4D5ADA5878E43E750058)

5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/XdiRcHeMTwGO0v2BijUmYA/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E55D1454559AEDF2E7DC0D16A3CEDC73A223F5CD6C8B0295217B3992A9FEF60)

6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vZPQ97z_RaqnUgttYRpyDw/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=41A72AA2FE2FF537ED4B38A1A9B5DA6D3DE175897F50EF48D22B5582F35DB6EE)

7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/RBdZHsK0QGOcXaWppsWaWg/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=90CE380AF5E3D07DFD7468ED6238C3EE8EAE9E15793E570B6750951091022B2B)

8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/z8QTY4p-TIi0m72SuiiNgQ/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B25785049F4A5588E2CD211E99311128FFCAE5C86CA448592E4DC6B819BFCA7E)

## 批量移除so库

1. 点击左侧导航栏的****Project**** 展开工程目录，在****External Libraries**** 上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/pJcCcADqSI6mqvGbAWpZNA/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=55C0C1084021ABBA2D90CE042FC68DDF45912F4BD7B1FBD70FBCE5AECBF3B175)

2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/DRWBX3_TQcaiPb45fg_5jw/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B77DD3C3CBAC75B3857AC2E5B4B08559AA49B6A96F9E247B4F2A0C7126F2667)

3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/WYHUfMWiTTmay6GTBUvWrQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A294F77CE9A7CCF6586B32E2F53F2F78FD0BB90A87216829A9366D3FC86A1002)

4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/e8rGDj9VS6e2iLKlLif4rA/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=571F8DFA5364015801B10EDAB0F4D9F6503F87B91AC81210490FC31504357503)

