# Mac安装Python不修改环境变量

1. 下载官方Python Mac系统安装包，推荐使用 [3.11.7](https://mirrors.huaweicloud.com/python/3.11.7/python-3.11.7-macos11.pkg)。

2. Mac版本自定义安装可以不修改环境变量，请查看文档：[在 macOS 上使用 Python](https://docs.python.org/zh-cn/3/using/mac.html)不勾选UNIX command-line tools和shell profile updater。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/RAarpQZ8SNqtN3fd0rRYMg/zh-cn_image_0000002654838147.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABDFB0E64729DE0B09576831ADF67AF4FD73A187A074151F7DF8DC1D5D8CF80F)

3. 关闭DevEco Studio修改other.xml配置 。

```powershell
cd ~/Library/Application\ Support/Huawei/DevEcoStudio6.0/options
```

```powershell
vi other.xml
```

输入： /python，定位到location.python.path这一行, 修改后面的python路径为/Library/Frameworks/Python.framework/Versions/3.11/bin

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/Xoi6ZgIUR32hyoMqypPS7g/zh-cn_image_0000002624478828.png?HW-CC-KV=V1&HW-CC-Date=20261216T093753Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A4BB3EE95B4F34F6F7B3BAE59A7870196C6A13FE5AE586327F966CC8B287547)

