# DevEco CLI常见问题

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/zfal8LADRU2CWgyEZbDbpA/zh-cn_image_0000002821822649.png?HW-CC-KV=V1&HW-CC-Date=20261209T070907Z&HW-CC-Expire=31536000000&HW-CC-Sign=A80CEFB56AD6DA8F511A64020A6358CB1BBEF12995C66819F5F1A562AD5D0948 "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-install#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/55vOWpGoQJOj22-kn7EmZw/zh-cn_image_0000002793022708.png?HW-CC-KV=V1&HW-CC-Date=20261209T070907Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B7BEF1FE2803A664BB486C8D43D485EBE2EF0ADFF16EB46DA682AFFDDBD9582)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-install#section31836342457)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 在鸿蒙电脑执行npm install -g @deveco/deveco-cli@stable命令报错

**问题现象**

在鸿蒙电脑上执行npm install -g @deveco/deveco-cli@stable命令安装DevEco CLI时，有报错提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/0f2uDd8uQqqCCXyIfCTxQw/zh-cn_image_0000002793022710.png?HW-CC-KV=V1&HW-CC-Date=20261209T070907Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B58F912C8CDA5A10D8CA528807A9A2BE0A8B691B20D85756D66E43233010C68)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。

