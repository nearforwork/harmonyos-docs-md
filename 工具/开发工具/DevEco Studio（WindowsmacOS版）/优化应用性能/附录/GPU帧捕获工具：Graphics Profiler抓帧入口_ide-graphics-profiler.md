# GPU帧捕获工具：Graphics Profiler抓帧入口

Graphics Profiler（图形性能调优）是专为GPU分析和优化提供的一种调试分析解决方案，可帮助OpenGL ES游戏或Vulkan游戏提升性能，分析绘制和计算问题。从DevEco Studio 6.0.0 Beta1版本开始，提供Graphics Profiler工具的抓帧入口，该工具用于对HarmonyOS手机设备进行调试，需使用调试证书。

## 约束与限制

该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

## 操作步骤

1. 将需要分析的使用OpenGL ES或Vulkan API接口开发的应用推送到设备，并确认应用完成安装。
2. 在DevEco Studio顶部菜单栏中点击View > Tool Windows > Graphics Profiler进入帧捕获页面。
3. 在帧捕获页面，可配置Ref All Resources和Verify Buffer Access两个参数，配置完成后点击Launch APP拉起应用。

   * Ref All Resources：默认关闭，在打开此选项后，抓帧时捕获所有活动资源，无论抓取的这一帧是否使用活动资源，都保存在Trace中。
   * Verify Buffer Access：默认关闭，设置校验Buffer是否可以访问。

   此处为可选配置，配置与否均可直接点击Launch APP拉起应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/cJo8fhmMRcC2xKovC68j2g/zh-cn_image_0000002821823837.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F38B357AE6698C8BC93E4B8BEFBE1B6F42CA30B1B096AE6675CB12D97BC9E3)

4. 在帧捕获界面拉起应用，成功建立连接后，Capture按钮点亮。设置抓帧数量，点击Capture按钮，等待帧捕获完成。

   * Scope：不可修改，默认为Frame。
   * Count：抓帧数量设置，范围为1-10帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/r2pI3P5qQi-9pdcD-9EpKA/zh-cn_image_0000002792863928.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1291512DF915EC1637D10D0E37B093E66F6F7014D4CF29A7426C45C57CCA652A)

5. 抓帧完成后，在下方显示界面中选择一条捕获帧，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/gZLCTd8mQverND4XVm5EeQ/zh-cn_image_0000002792863926.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B3CB3376D3C6A9A85F9F2527C85E496EB7B61CF88A6B1E6ACE70C243F7A3EFC)按钮，可自动打开Graphics Profiler工具解析捕获帧信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/Kr-SiOHRRLKHFIX9w4TW3w/zh-cn_image_0000002821743831.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=62493EE33D4A7A1BC220480D1FAAA33DD9A3E4B3FA1AFED563729CFBD456BF7D "单击放大") 说明
   > * 抓帧文件名格式为：[应用包名] _ [抓帧时间] _frame [帧号].rdc。
   > * Graphics Profiler工具一次只能解析一个rdc文件。

6. 若首次使用，需根据界面提示下载Graphics Profiler执行工具，并在菜单栏**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Tools > Graphics Profiler**中配置工具路径。默认路径为：工具安装路径/frame_profiler/FrameProfiler.exe（macOS中为工具安装路径/Contents/MacOS/FrameProfiler）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/xc4JT8hMS2WTAHmEHqOwzw/zh-cn_image_0000002821743829.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B32AFB17513EF42BD2C5B0A10E59D06A67873E39A93921A1B6E2A21F5C117C7)

