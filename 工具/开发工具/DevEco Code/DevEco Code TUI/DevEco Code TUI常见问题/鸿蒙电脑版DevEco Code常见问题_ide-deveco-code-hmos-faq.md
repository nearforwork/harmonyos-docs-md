# 鸿蒙电脑版DevEco Code常见问题

## 在鸿蒙电脑版DevEco Code执行命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/MXkcYd4jSuCH2zLy0IQCgQ/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=18C9084D5A2BC23D909047C439F3EF11B622212A466C9EB367C0E4C66CBF4BD7)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/DRIwBz6ISNSRMgM2klrzsQ/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=57936A91A1A24125A96D019E95DA7FA42E33574009853669EE4596F328296507)

**可能原因**

在鸿蒙电脑终端Shell和DevEco Studio中使用DevEco Code时，登录信息独立存放。

当终端Shell和DevEco Studio交叉使用DevEco Code时，在一个平台登录，需先清除另一个平台的登录信息。

**解决措施**

1. 在终端中执行以下命令清除登录信息。

   ```screen
   deveco auth reset
   ```

2. 打开环境变量配置文件。

   ```screen
   vim ~/.zshrc
   ```

3. 添加XDG_CONFIG_HOME环境变量，使鸿蒙电脑终端Shell和DevEco Studio中的DevEco Code的登录信息存放到同一个位置。

   ```shell
   export XDG_CONFIG_HOME=~/.config    # ~/.config用户可自定义为其它路径
   ```

## 在鸿蒙电脑执行npm install -g @deveco/deveco-code@stable命令报错

**问题现象**

在鸿蒙电脑上执行npm install -g @deveco/deveco-code@stable命令安装DevEco Code时，有报错提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/GhVQFdtCTYi6HASbV64K3w/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC25E1B592465CC66BF7D6F23422A6EA1C908D4F6BDBF157DDF5CA92EF0928E1)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"无法运行来自非应用市场的扩展程序"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示"无法运行来自非应用市场的扩展程序"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/3LQnQz4rQ2S-RYLgkyhLPA/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AB6DB6BE7C90F59679D736DC4E81A8E6C73E75FA36E33346339C302160EFBA5)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全** ，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/Ud76Lny7S0axii2k75oaNQ/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E92F1A5D9490C5F6D4CA5F0E5FC88AD70BD3BE21F04CB54EAF1FAF70877A016)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"由于网络问题，DevEco Code安装失败，请调整网络后再次尝试"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/HEf0XAU4SyC4h3v9rHkj_A/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E0E2C1B30935314CB3013ADDB94FAB737D1DD18524B1E50C83E90C063F8EB9)

**可能原因**

原因一：安装时，使用npm官方源或淘宝镜像源外的其他镜像源，导致安装失败。

原因二：安装时使用npm官方源，由于国内网络访问npm官方仓库速度较慢，导致安装失败。

**解决措施**

方式一：安装时使用淘宝镜像源，提升访问npm仓库速度。

```screen
npm install -g @deveco/deveco-code --registry=https://registry.npmmirror.com
```

方式二：将全局替换为淘宝镜像后，再执行安装命令，提升访问npm仓库速度。

```screen
npm config set registry https://registry.npmmirror.com
npm install -g @deveco/deveco-code
```

## 在鸿蒙电脑DevEco Studio中升级或卸载DevEco Code失败

**问题现象**

在鸿蒙电脑DevEco Studio中升级或卸载DevEco Code失败，显示method为unknown。

* 升级： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/_IN0Tq6UQLmKaEftOqxivw/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6C7113B3A1481129C2BD83B13BC60A5B49C364132EAF0B2AEC296EF6A4AA812)

* 卸载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/O3EN1BWjTCSx_LxkZc_Cqw/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC7159590670F0346EFCA0192854C25D95743141BEEAF5545FEE081EE2A7A494)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/2dKrpWuUR7WdtZDuyyWe1A/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A54AAFE5F2C66C3354FFF15E123BE2103CC536537D8EFE9277C6C897F84B916 "点击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/1XbdHD7zRfy38Bp_o59eww/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=609113C01118B1AA8916C1D972F682D8F24E9A767CABD2DE8FBF0F43D08505DA "点击放大")

