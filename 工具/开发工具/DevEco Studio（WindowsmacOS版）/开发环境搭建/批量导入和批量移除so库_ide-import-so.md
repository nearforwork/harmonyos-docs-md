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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/ak-P2X5mRreedlrzN-LHPQ/zh-cn_image_0000002821742721.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=7056514D9902B7EF405E1A1B96E16B5D423B7AF403EFBA096FC5053FF6538498)

## 批量导入so库

1. 点击左侧导航栏的**Project**展开工程目录，将需要导入的so库文件复制到模块的libs目录下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/tpHeRxQERTqbeyse-Arw6A/zh-cn_image_0000002793022776.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=75FCBF5499C73B3F2F1701FDEA850704F2837065FA27843C2BA0B9EAD1BFD9C1)

2. 点击**File > Sync and Refresh Project**进行工程同步。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/RC5hM2UOQp6L1H0yMdeQqg/zh-cn_image_0000002792862814.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2074644B1E63865C64B175C9EB4820AF568C17835C03F7EADF25E958A4954F)

3. 在**External Libraries** 上右键，点击**Import Source Code of .so Library**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/mJwqkDPETIubM5mSmKxHYQ/zh-cn_image_0000002792862804.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E6399D64FFA930FF41C44E74F9A60577BC61FF56D57403D16A2B0023EC099C0)

4. 点击**.so Mapping File**尾部的文件夹图标，打开文件资源管理器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/MmAMeV_qQmevuqsdcdebuw/zh-cn_image_0000002821822717.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CD0E8E7431BFA64CDECD5CC999DB1D07FF36C9C69614A9E50BCE3080F993389)

5. 选择CMake项目的配置描述文件codemodel-v2-xxxx.json（文件路径为构建目录路径/.cmake/api/v1/reply/codemodel-v2-xxxx.json），点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/G4RlfaOrSEC5-RLt4O8eRw/zh-cn_image_0000002821822719.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DD695C46444B3E3D32E90AA17B0E442A01C1A8FDE428AE32503AE4061D1F626)

6. 工具自动解析并展示匹配的so库，可选择单个或多个so库，也可在搜索栏输入关键字搜索，勾选后点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/BgJ-r85KRtqKsGxJ1Np3xQ/zh-cn_image_0000002821822711.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3E682D6F012BE4E3DB82D9B27C6C02641EF08AD559B6FB5F2C71DB369B320B7)

7. 导入完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/sT3sAIcNSWiNcwonfPTO6Q/zh-cn_image_0000002821822721.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=32C4FA336BD043055430827C2BB74C49F36ABED2B7A9D1E4F6623ADB1A584059)

8. 点击**File > Sync and Refresh Project**进行工程同步， 等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/7vXRuaHoQ6KG3ABQQ8o1Kg/zh-cn_image_0000002821742709.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=506E0BC91B65CD769B91822C38B13FDCD3E4501E322CAC62385B542779A1E1B6)

## 批量移除so库

1. 点击左侧导航栏的****Project**** 展开工程目录，在****External Libraries**** 上右键，点击**Remove SO**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/oXx7dRZMQOyhOeu1yCUFCg/zh-cn_image_0000002793022768.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8FC275A0D2A0ED81093F032A94F72CE47F496B61512892464550113153FA23C)

2. 在弹出的对话框中，列表仅展示已成功导入的so库，可直接勾选或通过搜索框过滤，选中需移除的so库，点击**OK**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/HRGqXGHPSlCfQ5w2azvHYg/zh-cn_image_0000002793022780.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D531551D0DAAEA9129637D36A1127C252E55AE4E2C25B54776A9B24E536AB35)

3. 移除操作完成后，点击**OK**确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/imUah7NbT9efTIFPb55MxQ/zh-cn_image_0000002793022774.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=78D42FD20C62252FFABEBF09E2F00B698A0E080481D7FF10113372C7A9347303)

4. 同步工程

   点击File，选择**Sync and Refresh Project**进行工程同步，然后等待索引完成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/95VNVFWySmqkJ9_OUir97w/zh-cn_image_0000002793022772.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=89B59F8DEE72DDA56B6B102A72EC453BBD1F2A009CAC6F8F28C8CDBAAA919568)

