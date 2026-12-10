# 打包配置（C#）

集成游戏联机对战C# SDK进行代码开发后，如果帧同步过程中使用UDP协议，您需要在游戏引擎导出的Android Studio工程（UDP协议当前仅支持Android平台下arm64-v8a架构）中进行如下配置。

1. 将SDK中"Plugins > Android > libs"路径下的aar包，拷贝到已导出的Android Studio工程xxxxxLibrary/libs中。如已自动添加，可跳过此步骤。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/q0nYPE2JRlCZI1Ae8Um9WA/zh-cn_image_0000002361511052.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6B19D7F6D23A90FB1BE7098CF1EB4892995D0EF2B5D0844B74C2D9120B41364)

2. 在工程的"xxxxxLibray > build.gradle > dependencies"中，添加如下依赖。如已自动添加，可跳过此步骤。

   ```screen
   // 添加NetworkKit依赖
   implementation(name: 'cronet-api-90.0.4430.82-h0.CBGCloud.WiseCloudPanshi.NetworkKit.r290', ext:'aar')
   implementation(name: 'cronet-common-90.0.4430.82-h0.CBGCloud.WiseCloudPanshi.NetworkKit.r290', ext:'aar')
   implementation(name: 'cronet-embedded-90.0.4430.82-h0.CBGCloud.WiseCloudPanshi.NetworkKit.r290', ext:'aar')
   ```

3. 在工程的"xxxxxLibray > src > main > jniLibs > arm64-v8a"中，添加libc++_shared.so动态库。 说明
   >
   > libc++_shared.so文件可以在NDK的安装目录（例如{NDK_HOME}/sources/cxx-stl/llvm-libc++/libs/arm64-v8a/libc++_shared.so）下查找。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/XrXyAg1aSGKSHTVDRttr9A/zh-cn_image_0000002361670912.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=42386BF8A065F3A856C35B2D11F1742CE942A26B951EC058C02689C6354D8A4F)
4. 在XxxxxPlayerActivity.java中添加如下代码。

   ```screen
   static {
       System.loadLibrary("network-common");
       System.loadLibrary("network-hwhttp");
       System.loadLibrary("sparkrtc-rtsa");
   }
   ```

