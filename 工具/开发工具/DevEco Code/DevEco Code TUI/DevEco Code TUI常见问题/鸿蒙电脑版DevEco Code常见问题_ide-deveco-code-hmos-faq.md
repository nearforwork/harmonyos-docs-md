# 鸿蒙电脑版DevEco Code常见问题

## 在鸿蒙电脑版DevEco Code执行命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/Hkk6A1XLRs23T0PXHF9wRg/zh-cn_image_0000002810591714.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F0CCD4FD97470D648D83A83AD769700BC492682A8B74C96AF6EC618AF4FEF4)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ou2l4UcZR1qEO2FRxDJEsg/zh-cn_image_0000002838711653.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E80F26ACC2CA9D71BF696EF268BF59324807A706924DD31007AAF5305AE6369)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/GzcjtmQNT82UEWB-xcXHDA/zh-cn_image_0000002838711655.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=77BE6CD0CF9CA08AA8C872800F60F6DA02679A6C1366EDA7E1E333F67522E9C2)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"无法运行来自非应用市场的扩展程序"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示"无法运行来自非应用市场的扩展程序"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/C8bR0OmWQVmVtiF71UaQqg/zh-cn_image_0000002838591631.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E1CB1E083A43ACA15F23F1F33420905656549FD525D8077A6BA14E31E5E379)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全** ，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/dOVFZ5srQGuqM2TKf2Ai1w/zh-cn_image_0000002810591718.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC596399C0E01FC92186EA73FDE65052E1AA545DB413363C47E1F0FD6919246F)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"由于网络问题，DevEco Code安装失败，请调整网络后再次尝试"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/ZTZVN03ZT1aDGh7lmyYv2A/zh-cn_image_0000002838711649.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF3F00DAA750A39D08340CB457FFA91C0CC242CFEC9387EA280C2EE82503A6E4)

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

* 升级： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/BNm1GxupQH6r6Vcvc1Uf4g/zh-cn_image_0000002810431720.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=74D9C1F471775EAFF97B3EA6D893C204AB1A2A8C48515C6B81A3154B358A4E47)

* 卸载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/iBtUDV_ySfW7oCLhmHUPWA/zh-cn_image_0000002838711647.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=17E6FA7FB93CEB95EE1CBA32ECF8C93B115299542675AB316CA04989C1C74362)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1NPCpetuQ2ax64L058annw/zh-cn_image_0000002810591722.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D53719494BDBCFB1502EBE4FB52AF361FDC1ED9CB8A13A94316CDF2D15E45527 "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/vph3gZTNSbiho8n1OvLnbg/zh-cn_image_0000002810591720.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=096905C40D93B0097825876972228C15F9FAA48D01B7E837FCE03B85429ECB52 "单击放大")

