# 编译初始化报错"resource busy or locked, open 'xxx\outputs\build-logs\build.log'"

**问题现象**

在升级DevEco Studio至5.0.3.403版本后，打开旧工程时，可能会遇到以下错误：resource busy or locked, open 'xxx\outputs\build-logs\build.log'。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/7LwtDM5XQ6Sb1iMFw1cOfA/zh-cn_image_0000002654837925.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=98E5D5B486788CF7A69A727DC06F00ADBA45D1B307C2C7540DC35D17B121A06A)

**问题原因**

初始化时，日志写入存在冲突，.hvigor目录中的build-log文件被占用，导致报错。

**解决方案**

* 方法一：点击编辑器窗口上方的Sync Now。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/kZusECeFQQqIuYGEO7PoRw/zh-cn_image_0000002624478616.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=B592CCA4DF79AE86B361275C7B58FDB0E7E3C5B85D4E41D1CDE37B0C613ACEE0)

* 方法二：点击工具栏**File > Sync and Refresh Project** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/HiXUemH7T3OCxOz1v_usuQ/zh-cn_image_0000002654797973.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=407FCC26E34A2D2AD0E777053F3F01858197C007EF60169913E171BDD2749471)
* 方法三：如果方法一和方法二无法解决问题，可以手动删除工程目录下的 .hvigor目录，然后重启并执行 Sync。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/N2OubVfnQC20wvEwLGxRMg/zh-cn_image_0000002624638522.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=69A8A2CE6C7D151D9FDF2E395EBDB7AF6DF05FAF302074A9C90D939B235E1ECE)

