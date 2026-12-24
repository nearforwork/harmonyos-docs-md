# 编译初始化报错"resource busy or locked, open 'xxx\outputs\build-logs\build.log'"

**问题现象**

在升级DevEco Studio至5.0.3.403版本后，打开旧工程时，可能会遇到以下错误：resource busy or locked, open 'xxx\outputs\build-logs\build.log'。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/7LwtDM5XQ6Sb1iMFw1cOfA/zh-cn_image_0000002654837925.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DCA3EE5DD4BA71F5BF526F68C9E5D8118233E780CA09EC227A4A2C8D5577B5F)

**问题原因**

初始化时，日志写入存在冲突，.hvigor目录中的build-log文件被占用，导致报错。

**解决方案**

* 方法一：点击编辑器窗口上方的Sync Now。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/kZusECeFQQqIuYGEO7PoRw/zh-cn_image_0000002624478616.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AF61E68F04C8DCB842C2DD1C61F5536A1554989BF3041F93225AFA9373A3B5E)

* 方法二：点击工具栏**File > Sync and Refresh Project** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/HiXUemH7T3OCxOz1v_usuQ/zh-cn_image_0000002654797973.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=3887F05F18A92CF07B49FF366454F1D685AC0129102E08F4D8A7A6D57408B0CB)
* 方法三：如果方法一和方法二无法解决问题，可以手动删除工程目录下的 .hvigor目录，然后重启并执行 Sync。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/N2OubVfnQC20wvEwLGxRMg/zh-cn_image_0000002624638522.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C7EB944C0D00C3C770B7DB0F6A8912E1BC2C40F7DAF32914429C4A4D1A5BEE)

