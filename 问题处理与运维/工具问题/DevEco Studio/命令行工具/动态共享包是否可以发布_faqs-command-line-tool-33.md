# 动态共享包是否可以发布

## 问题现象

动态共享包是否支持发布？是否支持源码发布？如何引用发布后的动态共享包？

## 背景知识

[HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)（Harmony Shared Package）是动态共享包，包含代码、C++库、资源和配置文件，通过HSP可以实现代码和资源的共享。HSP不支持独立发布上架，而是跟随宿主应用的APP包一起发布，与宿主应用同进程，具有相同的包名和生命周期。

* 应用内HSP：在编译过程中与应用包名（bundleName）强耦合，只能给某个特定的应用使用。
* 集成态HSP：构建、发布过程中，不与特定的应用包名耦合；使用时，工具链支持自动将集成态HSP的包名替换成宿主应用包名，并且会重新签名生成一个新的HSP包，作为宿主应用的安装包，这个新的HSP也属于宿主应用HAP的应用内HSP。

## 解决方案

* OpenHarmony三方库中心仓仅支持HAR共享包发布，不支持HSP共享包发布，如需在应用内共享HSP，从ohpm命令行工具1.3.0版本和ohpm-repo私仓1.1.0版本开始，可将HSP共享包以.tgz文件形式发布到ohpm-repo。
* HSP不支持源码发布，仅支持以.tgz文件形式发布到ohpm-repo。无法直接从私仓的HSP中拿到源码，HAR有源码模式，可以使用源码模式进行调试开发，参考[源码HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-har#section1031922925716)。
* 动态共享包HSP包不能直接发布在ohpm-repo内，需要以.tgz文件形式发布共享，以发布集成态HSP为例参考如下步骤：
  * 创建编译集成态HSP：
    1. 创建方-按如下步骤新建HSP模块publish_hsp： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/_QY21BfcQO6utaQRFLrdng/zh-cn_image_0000002658928951.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D5BC9E67D77F6EF4E9EE8AEB2B6BC9E3F60AF94D3A1E80CBDA14245F019B11 "点击放大")

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/O-WTz2hIRaeE3xloTd3aAw/zh-cn_image_0000002658808995.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=3401B908055CC5FC6D319600C9137921BA955D309CB6D9889B3BCE3FC734FE44 "点击放大")

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/1gAJvZVuTI68Nkz7aNkXcw/zh-cn_image_0000002628409730.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F33503FB0578F6180E2950FAC8713B70196CD7A1917AADFFF847BA6F4A99AC19 "点击放大")
    2. 创建方-[工程级build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app)中useNormalizedOHMUrl配置项设置为true。
    3. 创建方-[模块级build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile)中integratedHsp配置项设置为true。
    4. 点击工具栏右上角Product图标切换编译模式为release： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/O_WxBKHnQu6Xq9MEDWKpvg/zh-cn_image_0000002628569632.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6214760B94434C2F37B5CE35FB9C958744F36ABC09C68C4D21E2C4200D77083F "点击放大")

    5. 选中publish_hsp模块的根目录，点击Build图标，选择Make Module 'publish_hsp'启动构建可得到.tgz产物： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/YiVsztp9Rqaag4IifstT_w/zh-cn_image_0000002658928953.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A76AF1C389B7C630A7D2A3B1A78D96FF255044738D270B04B8E2B73F1762B932)

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/1HkLhTKNQjON5o0TY-WsMg/zh-cn_image_0000002658808997.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=D915AFCF09D5F872CC9BE2AE00FAFD64CC93EE072C4317AEC4398A800727B10F "点击放大")
  * 发布HSP： 使用[ohpm publish](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-publish)命令即可将publish_hsp-default.tgz上传至ohpm-repo私仓，私仓搭建参考[ohpm-repo私仓搭建工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo)：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/0JtR08jEQfifyo1-U2EbXw/zh-cn_image_0000002628409732.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E27068AF384FB7B93B2A74097D55B9F05C18392DC8D68836F46793F58678DCFE "点击放大")
  * 引用已使用的集成态HSP：
    1. 使用方-工程级build-profile.json5中useNormalizedOHMUrl配置项设置为true。
    2. 使用方-在主模块的oh-package.json5配置文件dependencies配置依赖私有库：publish_hsp: "1.0.0"。

