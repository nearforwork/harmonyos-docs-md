# devtool工具手动安装

**问题现象：**

devtool工具安装失败，例如下图中的错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/uQ8fXD7UTAytCdZRhFY3JQ/zh-cn_image_0000002811005712.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB2E99AAEDC7258B53609E0F8C378C3FD098AA6357AE41627754B1DF102E5DDC "单击放大")

或者

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/dLwwzuYTSnG5xiL6C_meTg/zh-cn_image_0000002811165682.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=199675B31923EC02D2FBA8DC91787133B9759B8DB4FAF4016C56C15BB5C9E581 "单击放大")

**解决措施：**

手动安装devtool到指定缓存目录。参考ascf缓存目录：

win："C:\Users\你的用户名\AppData\Local\ascf-cache\Cache"

mac："/users/你的用户名/Library/caches/ascf-cache"

下面以Windows为例，首先随便新建一个文件夹，在当前的文件夹下安装devtool工具，安装命令如下：

```bash
npm install chrome-devtools-built@1.20253003.0
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/m5YX0BuTSSi22b_defd0VA/zh-cn_image_0000002839125599.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8519230C83DCF59B017A0FAC256B3461C4702D11ED445FD64AACD7A4D256505 "单击放大")

进入到"node_modules"目录中，将"chrome-devtools-built"文件夹重命名为"chrome-devtools"并复制到缓存目录下即可。

