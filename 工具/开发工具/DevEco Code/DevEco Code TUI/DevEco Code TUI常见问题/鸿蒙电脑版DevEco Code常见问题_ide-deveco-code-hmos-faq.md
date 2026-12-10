# 鸿蒙电脑版DevEco Code常见问题

## 在鸿蒙电脑版DevEco Code执行命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/CUz0DcegTje3meFJjhpaQQ/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=947D63EFC788CFFE9C70D1303B52D4E5FB326D181C7BFA51AD53738A2A0C78E2)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/s3Vdb8m7RFWx0wyC9IkKqw/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C75F1CEE636C0B6A9EA78E896896AA8EB7CF93A178F2AF1CA0CD92BF2B88B59)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nkSU-1bXSNeX4j7ND1Tcrw/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=05432A6EB32BC3290CFE8835BA33F517918B0A8B3A1A6E91F52E063FDE9B3AC2)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"无法运行来自非应用市场的扩展程序"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示"无法运行来自非应用市场的扩展程序"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/ecasPmcwTf6o4DmDPXHo6Q/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=940C9749A51136369FED4C5D0CAAEFDF7EC7261E4E6AA004E5959483680C0EDF)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全** ，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/7SiximXFTgOJc75ZeOQvLg/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4512F4BFFE0D296095290EE15C45BA44EA9D96EA8BF26E98526222BF3D2E9ED4)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"由于网络问题，DevEco Code安装失败，请调整网络后再次尝试"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/WePmHQJQR0WN_V7q6b1_-A/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=15965BD554AD41F4F2DCB3D4A52ABEACEDA3A64A627E0E23766899CBC1EE9675)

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

* 升级： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rorUwPQGQVerowN4uC5sGA/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2F8DD3088D3B9DAF3D6F1CBE32B62A88437CD073E98739332FE02C74F2C66DE)

* 卸载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/dSyFw6_RQTWd-nderN5lqA/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6510604530C83167807470356689FCDF67EA58F8213A4CD3A8C2342C18DFF140)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/IKoDvHWUSeO5cc96hBmFXw/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7E3367F61AAB06B0BD188B412C353D08D6F1EA5CCA6640ECC89AF08C796CBCA "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/CbjGoo1OQfajXEd7QExEfA/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=44629EB9AFABF36372E064A294FBC6801E71300AA1C00B70CE0E9F0BA1611C93 "单击放大")

