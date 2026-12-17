# 鸿蒙电脑版DevEco Code常见问题

## 在鸿蒙电脑版DevEco Code执行命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/7st0-O4_SvqcmarDkJQV_g/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=C116CC3BF3F55E297495C72B8F3295608A7F0F79895783307217C2D7A3C68738)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/7LHV5A2YSC2s1hCx020Qzw/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=54169B132548C3F9B6F15321256C6460F1924E08EC1DEE86E2FC6C681B4CF9FB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/ompdnsWaStefcp824KLCsQ/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC36D8070A2A2084574CEDA863954163BDE3BE7CC16AE8FC3DD73EBB779FD9AA)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"无法运行来自非应用市场的扩展程序"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示"无法运行来自非应用市场的扩展程序"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/jKjnyk5yQcKDExz0t3AjaQ/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DD497FB7C7CC06862A5BAC18E57FEDBCE0D366C0B078A5F25ECF58C94630315)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全** ，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/z_LTQWAwR1Gk1l5zenM4sA/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DBD80EAEB2E1D3EB1DAC25C5B723B242B75521FF9C1CBD7CCB07D7C3938AEB2)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示"由于网络问题，DevEco Code安装失败，请调整网络后再次尝试"

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/540zwXZfS4eCEVrQXlAvPw/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=674A9D3E10676FE77931E39666A25D2030010750CA8B23275654CC661AED66D2)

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

* 升级： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/LtIfwrxoTiW7_xFuskDplA/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=E04E6ED65E9619F981A6C3779DBD235A3D472221735DCDBF856EC2B72CCEDD48)

* 卸载： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/OUJXrHY5TBqcf64bZ0lA7A/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=82924C61EE49D39F292BD70FF686ABF467D4FA14837ADE4124CDC9C83F69CB34)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-install#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/XvOz20AhRGKjSH2YNb6shw/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=D652C8ECF276F8527B6CDF6216EB1B372CE70EDBD366925B3BC5A1DC97333727 "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/pWiz8QwxTs2WgiFT4g28Rw/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=598D31171B66F965B4D4CA80DF5D3B40FF55352EFEFB198B90682BB3AD242393 "单击放大")

