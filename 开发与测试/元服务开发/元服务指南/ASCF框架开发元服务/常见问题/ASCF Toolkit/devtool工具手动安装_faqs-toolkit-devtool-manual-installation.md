# devtool工具手动安装

**问题现象：**

devtool工具安装失败，例如下图中的错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/1X72wOOVTfSnAoVACVhbbA/zh-cn_image_0000002825519563.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=C745CD04DC044EFEC65EAD1754D16A79BC9EA38CF51BBDC3EB3C01700D1E31CF "点击放大")

或者

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/6IGgsEa4TsavA0xLQTDs1A/zh-cn_image_0000002797159564.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE263D0BE4DC9F054B5DB92E03056B54641AAE365287AD624EB9A63899BFF4AF "点击放大")

**解决措施：**

手动安装devtool到指定缓存目录。参考ascf缓存目录：

win："C:\Users\你的用户名\AppData\Local\ascf-cache\Cache"

mac："/users/你的用户名/Library/caches/ascf-cache"

下面以Windows为例，首先随便新建一个文件夹，在当前的文件夹下安装devtool工具，安装命令如下：

```bash
npm install chrome-devtools-built@1.20253003.0
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/Ikr9byEBTKamto22MwRv-w/zh-cn_image_0000002796999624.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=063D0D6EF75CD58054D5C59B8D96601A3A1B5E36F6DA3FEF310A5A042A82A65B "点击放大")

进入到"node_modules"目录中，将"chrome-devtools-built"文件夹重命名为"chrome-devtools"并复制到缓存目录下即可。

