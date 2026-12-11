# 云调试应用安装失败常见问题排查与解决方案

## 问题现象

* **问题一：**

  开发者在使用云调试安装APP失败，报"BusinessError 17700101: Bundle manager service is excepted."，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/zRuTU4wdQXu30cFMG_PGtQ/zh-cn_image_0000002670605047.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB7A9290C2702EF9293A148E3A21F450F82A59EA9940564491E66063D1DE2E7B "点击放大")
* **问题二：**

  应用安装报"应用不匹配当前系统版本，请选择其他系统版本设备"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/D6iadG7rRoa4PATXH_Oq0g/zh-cn_image_0000002640605162.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=294857E29777F6127DA21BFE2798AB7833A9C1BBA317733DEF98687197168F56)
* **问题三：**

  应用包上传报"请您上传hap/app格式的文件！"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/cYKq3PKOQludVjSQ-iWuUg/zh-cn_image_0000002670445173.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEA41B40863B0F9797EFB30F428457B28802739FDA8EF19E30B8883C3D4F8CB7)
* **问题四：**

  云调试安装release包提示安装失败，报"error: failed to install bundle. code:9568297 error: install failed due to older sdk version in the device"。
* **问题五：**

  云调试上传软件包耗时过长，浪费免费体验时长。
* **问题六：**

  云调试安装应用提示：该应用类型不适用于所选设备。应用是2in1，选择的调试真机为matebook pro，但还是报应用类型错误。
* **问题七：**

  云调试时提示安装失败。app包中包含多个product的hap包（分别用于手机、平板、电脑、电视和手表等不同设备形态），符合设计规范，但不能在云调试直接安装。

## 解决方案

* **问题一解决方案：**

  可以从以下方面进行排查：
  1. 检查文件完整性，如果是在线文件请确认是否下载完成。
  2. 检查文件名是否带有特殊符号（如"~"等字符）导致解压失败，需修改相关文件名。如果以上方法还不能解决您的问题，可以继续参考官网[17700101 包管理服务异常](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-bundle#section17700101-包管理服务异常)排查解决。
* **问题二解决方案：**

  此类问题是因为机型的系统和应用不兼容，以该问题为例：
  1. 查看工程目录build-profile.json5文件的compatibleSdkVersion字段，标识应用/元服务运行所需兼容的最低SDK版本为4.0.0（10）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/uSSHl0lnRK-HHihCDojAhw/zh-cn_image_0000002640605232.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E8B758030AFFB3D71236E21062C4D894371707C82865A84E616905B64E11DC "点击放大")

  2. 开发者在云调试选择的机型API为9，因此该机型的系统和应用不兼容。选择API为10或者10以上的机型即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/3pPf96PFSMaHHcnnw68cxw/zh-cn_image_0000002640605234.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A3E133340A6C93DB1976A44FE1994FA3DE04F023A4E05873A5E9505FE6C01EF)

* **问题三解决方案：**

  HarmonyOS NEXT的设备只能上传HAP和APP包。
  1. 如果要上传apk，机型选择页面，筛选条件-系统版本选择以下三个类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Kp9QbjsDRl2Yg1SAwboh8A/zh-cn_image_0000002640445282.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F4CCBF7C326D2302B656B99FB4E977CD9E4D66DB37207AD915B7AEFE032F3F "点击放大")

  2. 选择设备进入，应用上传入口显示支持apk。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/5TVYdvJGT_GcwAMjXUxFzA/zh-cn_image_0000002640445286.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=493705915CFDFAC8839047D3F5E94E52249AFE4E68709EBE0A20CA1237966B96 "点击放大")

* **问题四解决方案：**
  1. 该问题原因是云调试设备SDK版本较低，可以通过筛选云调试设备的系统版本来获取相匹配的设备。在云调试平台选择筛选条件，选择与安装包匹配的设备调试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/aQYsqVXAR_2d3OxDJAiOjw/zh-cn_image_0000002670445259.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=E89C1597074D4855471CBAFFB7E464EC27359D2D7265E782A44105E827908AEB "点击放大")

* **问题五解决方案：**
  1. 在云调试-我的信息-应用中，提前上传需要调试的应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/5d6kyU2WQlCiAedxIiv24A/zh-cn_image_0000002640605244.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F824E26CE48EB6E2FAF6C822FE0BBCE4BC36B26853192D42CF1D1E1C424FB65 "点击放大")

  2. 选择调试设备，应用中显示已上传的应用，点击安装即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/7V7la4SoQd-yEtdF-zsuYQ/zh-cn_image_0000002670445263.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=E337B4DB2883673B281E8282FC78BD71C1238794131D23A7FB1207ABCDF41506 "点击放大")

* **问题六解决方案：**
  1. "该应用类型不适用于所选设备"这个报错除了是应用类型错误，也可能是因为应用的版本过高，导致云调试的真机设备不能安装。查看工程目录build-profile.json5文件的compatibleSdkVersion字段，修改该字段版本让其小于或等于云调试真机版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/PjYkInB5RTCoCETO7rAlYA/zh-cn_image_0000002670445265.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=35662150FB493012857BBBB9210923EF0F8848D17F66036CA827779C37A814C8)

* **问题七解决方案：**

  云调试已支持多hap包安装，可在云调试服务页面进行验证。

