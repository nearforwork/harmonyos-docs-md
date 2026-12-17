# DevEco CLI常见问题

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Signal 5（core dumped）"

**问题现象**

DevEco CLI命令执行错误，提示"Signal 5（core dumped）"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/UJl3kz8jQs-o3uac-Q4Zqw/zh-cn_image_0000002821822649.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=A287C4DDCD539C21639E7CBABE0C343E079C7C2835D39566E88CC2BAD3B8C846 "单击放大")

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-cli-install#section31836342457)。

## 在鸿蒙电脑执行DevEco CLI命令时，提示"Permission denied：node"

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/LFsry0tXQIq1l9LkYBZ5Qg/zh-cn_image_0000002793022708.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=23EF8127CA435092E832A5235DEA3A4676A03C47D26F65D29859AEE762C6D782)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/di_ilruUR0iiKixdOhKgvA/zh-cn_image_0000002793022710.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=106C565E4E675A52CEB797184ED01AB808720302C301890344C77E9AE21CB75D)

**可能原因**

鸿蒙电脑版DevEco CLI只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-cli命令安装尝鲜版。

