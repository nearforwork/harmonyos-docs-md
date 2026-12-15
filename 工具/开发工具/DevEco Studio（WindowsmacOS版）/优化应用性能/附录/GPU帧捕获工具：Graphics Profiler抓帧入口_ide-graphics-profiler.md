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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/MJAFKZ5DSGu-rRLQ5CNbfg/zh-cn_image_0000002821823837.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9CC18D96370D9EAEAF5F343AB0E5BA6208C1E4CF62113A65569765AA32B8084)

4. 在帧捕获界面拉起应用，成功建立连接后，Capture按钮点亮。设置抓帧数量，点击Capture按钮，等待帧捕获完成。

   * Scope：不可修改，默认为Frame。
   * Count：抓帧数量设置，范围为1-10帧。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/jmSWLLLxQq2m2lg7jmKRxQ/zh-cn_image_0000002792863928.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA87257A2F1D92664D7BBC68D2A22CA0D9DCFAA4AD9A9F34EB6FD483BBBF402)

5. 抓帧完成后，在下方显示界面中选择一条捕获帧，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/CiHIyHRfQ-yev_LdUPvQtg/zh-cn_image_0000002792863926.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=71FE6D082DD500643D8048051F6FCF7E5E97675BABF10E120B69485D680F4D16)按钮，可自动打开Graphics Profiler工具解析捕获帧信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Ygo_NjdITc62Pbofp6yJDg/zh-cn_image_0000002821743831.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=1529EAE8B351DEE1FF9500553E231ED3C48DD67BCAB605EE3C4B2DE9275E9A03 "单击放大") 说明
   > * 抓帧文件名格式为：[应用包名] _ [抓帧时间] _frame [帧号].rdc。
   > * Graphics Profiler工具一次只能解析一个rdc文件。

6. 若首次使用，需根据界面提示下载Graphics Profiler执行工具，并在菜单栏**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Tools > Graphics Profiler**中配置工具路径。默认路径为：工具安装路径/frame_profiler/FrameProfiler.exe（macOS中为工具安装路径/Contents/MacOS/FrameProfiler）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/byqSy6ziRVufXrvtrz1a7w/zh-cn_image_0000002821743829.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB82B3585B85841AD59D2C81AF239C9880D720437CF632ADE9BB011D8E31B28B)

