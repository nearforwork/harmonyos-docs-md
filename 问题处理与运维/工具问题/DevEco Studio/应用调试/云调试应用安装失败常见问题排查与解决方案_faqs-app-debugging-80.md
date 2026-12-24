# 云调试应用安装失败常见问题排查与解决方案

## 问题现象

* **问题一：**

  开发者在使用云调试安装APP失败，报"BusinessError 17700101: Bundle manager service is excepted."，如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/zRuTU4wdQXu30cFMG_PGtQ/zh-cn_image_0000002670605047.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA214EF5FE845A0099EE4B8B56310140139B5BE161D27802399534F1009D59C9 "点击放大")
* **问题二：**

  应用安装报"应用不匹配当前系统版本，请选择其他系统版本设备"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/D6iadG7rRoa4PATXH_Oq0g/zh-cn_image_0000002640605162.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=92E267918AA314826197D29B45F37E6F3F067DFA1DB0146EEE7F214EA1EF223C)
* **问题三：**

  应用包上传报"请您上传hap/app格式的文件！"。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/cYKq3PKOQludVjSQ-iWuUg/zh-cn_image_0000002670445173.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=276D4582115BD346378F21186FD585A020DA52CBAB3DE14A693F4673A19D5C22)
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
  1. 查看工程目录build-profile.json5文件的compatibleSdkVersion字段，标识应用/元服务运行所需兼容的最低SDK版本为4.0.0（10）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/uSSHl0lnRK-HHihCDojAhw/zh-cn_image_0000002640605232.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=06A329FB8A8CCC782F0236AD8D1BC950CD4BC7E5731487C1E7883F8751E57951 "点击放大")

  2. 开发者在云调试选择的机型API为9，因此该机型的系统和应用不兼容。选择API为10或者10以上的机型即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/3pPf96PFSMaHHcnnw68cxw/zh-cn_image_0000002640605234.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C4FFB87EE97E8DD1DB0123E35D4D9160521A73DF657DF46809837C1336A4F34)

* **问题三解决方案：**

  HarmonyOS NEXT的设备只能上传HAP和APP包。
  1. 如果要上传apk，机型选择页面，筛选条件-系统版本选择以下三个类型。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Kp9QbjsDRl2Yg1SAwboh8A/zh-cn_image_0000002640445282.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=8180E1D75BA3AF0D839795BE49553328DB4D0CBEAD54C600785D2EF8E21E2F63 "点击放大")

  2. 选择设备进入，应用上传入口显示支持apk。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/5TVYdvJGT_GcwAMjXUxFzA/zh-cn_image_0000002640445286.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDA6D4795AD6241393C7FC096095E7644DBCA82C878C413F933801CE180F9345 "点击放大")

* **问题四解决方案：**
  1. 该问题原因是云调试设备SDK版本较低，可以通过筛选云调试设备的系统版本来获取相匹配的设备。在云调试平台选择筛选条件，选择与安装包匹配的设备调试： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/aQYsqVXAR_2d3OxDJAiOjw/zh-cn_image_0000002670445259.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ACC2C9EA70E96BB283AA30A0E1B81C7C84E7299B5A7F07347A0232EA1CBDF5C "点击放大")

* **问题五解决方案：**
  1. 在云调试-我的信息-应用中，提前上传需要调试的应用。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/5d6kyU2WQlCiAedxIiv24A/zh-cn_image_0000002640605244.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4D830ECA0DDCC72B43DFAFAB6EC51AF2AA10A431EE91584699C1C70EA1D3B9 "点击放大")

  2. 选择调试设备，应用中显示已上传的应用，点击安装即可。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/7V7la4SoQd-yEtdF-zsuYQ/zh-cn_image_0000002670445263.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB7400458579A3C95CB00B80C02259EF31B7776893FC15C8B4B0CD0B15D5E85C "点击放大")

* **问题六解决方案：**
  1. "该应用类型不适用于所选设备"这个报错除了是应用类型错误，也可能是因为应用的版本过高，导致云调试的真机设备不能安装。查看工程目录build-profile.json5文件的compatibleSdkVersion字段，修改该字段版本让其小于或等于云调试真机版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/PjYkInB5RTCoCETO7rAlYA/zh-cn_image_0000002670445265.png?HW-CC-KV=V1&HW-CC-Date=20261224T062306Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AB455C0F8A86D3D18759BC743658497A5E7E53D8ACF70AE1D35FD76CBED28A9)

* **问题七解决方案：**

  云调试已支持多hap包安装，可在云调试服务页面进行验证。

