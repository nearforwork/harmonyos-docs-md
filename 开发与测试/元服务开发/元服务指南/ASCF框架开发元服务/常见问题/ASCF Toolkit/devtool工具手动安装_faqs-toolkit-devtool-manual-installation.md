# devtool工具手动安装

**问题现象：**

devtool工具安装失败，例如下图中的错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/-FOnlZ7ASpCS8OIYU4-tkw/zh-cn_image_0000002807143282.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E1D3FB1A4F8466E2D9D15FDCB8C47D8F10FC16D116146C4EB57549C6BBDD12E "单击放大")

或者

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/eiOZZ5-IQ76YbK_i6kHY_w/zh-cn_image_0000002807303216.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8C7EA9AC866194F20297C71572E150F541476C5D2CE57D4026F653BB9A0C627 "单击放大")

**解决措施：**

手动安装devtool到指定缓存目录。参考ascf缓存目录：

win："C:\Users\你的用户名\AppData\Local\ascf-cache\Cache"

mac："/users/你的用户名/Library/caches/ascf-cache"

下面以Windows为例，首先随便新建一个文件夹，在当前的文件夹下安装devtool工具，安装命令如下：

```bash
npm install chrome-devtools-built@1.20253003.0
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/2vu3SWmoQ8OFrVfDdS5g5A/zh-cn_image_0000002835422947.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=95903BEACE455DC64641733CEC387AFFE4CA5C8AF7839C7D3BBD787D5EE10882 "单击放大")

进入到"node_modules"目录中，将"chrome-devtools-built"文件夹重命名为"chrome-devtools"并复制到缓存目录下即可。

