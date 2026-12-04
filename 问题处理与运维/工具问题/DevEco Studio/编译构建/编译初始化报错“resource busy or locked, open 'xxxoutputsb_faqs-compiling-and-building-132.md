# 编译初始化报错"resource busy or locked, open 'xxx\outputs\build-logs\build.log'"

**问题现象**

在升级DevEco Studio至5.0.3.403版本后，打开旧工程时，可能会遇到以下错误：resource busy or locked, open 'xxx\outputs\build-logs\build.log'。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/7LwtDM5XQ6Sb1iMFw1cOfA/zh-cn_image_0000002654837925.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=A22690FEC0A5D7BE823E9029A668350285C3B9C456434C0486E647ADB019C5D9)

**问题原因**

初始化时，日志写入存在冲突，.hvigor目录中的build-log文件被占用，导致报错。

**解决方案**

* 方法一：点击编辑器窗口上方的Sync Now。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/kZusECeFQQqIuYGEO7PoRw/zh-cn_image_0000002624478616.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=59152DC3E2E271E1A43063CA75D893F9F7F2EEDA398CE201287B38C5AE10470B)

* 方法二：点击工具栏**File > Sync and Refresh Project** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/HiXUemH7T3OCxOz1v_usuQ/zh-cn_image_0000002654797973.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF855A6E4B3D495989873F1C5A0B06A2BA368454A79B5FB248E4CFD00FBACB7)
* 方法三：如果方法一和方法二无法解决问题，可以手动删除工程目录下的 .hvigor目录，然后重启并执行 Sync。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/N2OubVfnQC20wvEwLGxRMg/zh-cn_image_0000002624638522.png?HW-CC-KV=V1&HW-CC-Date=20261204T072906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C7E110F51F4740D6BC8FB96E82688BF24EB0D37C690FCC9F18B6301916E2E48)

