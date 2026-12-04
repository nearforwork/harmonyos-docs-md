# 使用控制参数面板调试

当前控制参数面板支持以下操作：

* [剪贴板同步](#section478744383413)：通过剪贴板同步功能，可实现本地PC与远程真机之间的剪贴板文本数据同步，便于调试应用登录、文案类等长文本场景。
* [打开网页](#section10734145120514)：H5链接、深度链接、App Linking等长链接字符较多，在调试设备上手动输入效率较低且易出错，您可以通过打开网页功能来提升输入效率。
* [推送图片](#section33884172481)：您可以将本地图片文件上传至调试设备，以调试应用的扫码直达、图片扫描以及相册图片读取等功能。
* [Shell脚本操作](#section9863820161614)：您可以通过输入hdc shell命令对调试设备执行操作，例如返回主页等。
* [模拟定位](#section158111988619)：您可以通过输入正确的经度、纬度、海拔高度和城市信息，以模拟应用在特定位置的使用情况。

## 前提条件

进行控制参数面板内的操作前必须先[申请调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-clouddebug-applyequip-0000002254916518)。

## 剪贴板同步

调试设备申请成功后，进入调试页面，选择"控制参数"页签，点击"剪贴板同步"列表页，您可以通过以下交互操作实现本地PC与远程真机之间的剪贴板文本数据同步：

* 推送至远程真机 在应用登录、搜索、发送聊天信息或发表评论等场景中，手动在调试设备上输入效率较低。您可先在本地复制账号、搜索关键词、评论文案等信息，然后在输入框内粘贴，也可以直接在输入框中输入文本，点击"推送至远程真机"，即可将文本同步至调试设备的剪贴板。随后在调试设备的目标文本框中粘贴即可。

* 从远程真机获取 调试过程中若遇到调试设备报错，您可复制报错日志，然后点击"从远程真机获取"，可将调试设备剪贴板中的内容同步至文本框内，本地PC复制后进行问题定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/fWT7jgHuRoy_FQUqNCnsFw/zh-cn_image_0000002718929088.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4209DDF156FD2DB9DA55CD7159958D0E3084F40E876BFBEA27C16227466F852 "点击放大")

## 打开网页

H5链接、深度链接、App Linking等长链接字符较多，在调试设备上手动输入效率较低且易出错，您可以通过"打开网页"功能来提升输入效率。

调试设备申请成功后，进入调试页面，选择"控制参数"页签，点击"打开网页"列表页，本地复制URL后，在网址输入框内粘贴，然后点击"打开网页"，系统将使用调试设备的默认浏览器打开该网址。

**系统不会校验网址合法性，请确保输入正确的网址。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/ZOHilXDWTT-QAsUwEBtb1Q/zh-cn_image_0000002719089004.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=46EC5E0B6B2E92852AAC72D4CFACF6AF54DB325120D8C89AF675E01CD80A916F "点击放大")

## 推送图片

1. 调试设备申请成功后，进入调试页面，选择"控制参数"页签。
2. 点击"推送图片"列表页，在图框内任意位置点击，选择本地图片（支持png、jpg和jpeg格式，单个图片大小不可超过2MB），系统将自动上传。 每次只能上传一张图片，每个账号每日最多可上传100张图片。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/pXgRjxlqT0a15629ztF6zw/zh-cn_image_0000002718929090.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CC02A3802C374A4676848222931CE226C6A6B47CECA65164051C2BF1E194BE "点击放大")
3. 点击已上传图片右上角的叉号，可以继续上传其他图片。上传成功的图片将暂存于调试设备的"图库"中，您可以在图库中查看并管理已上传的所有图片。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/RW-RFB4_TqC76QOPFVqerg/zh-cn_image_0000002718929086.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD67CEA2AA67B9BD736097E5EE7EF5F31D04DB1F3D45E80E0ECE9C1500B69E2C "点击放大")

## Shell脚本操作

调试设备申请成功后，进入调试页面，选择"控制参数"页签，点击"Shell脚本"列表页，在输入框内输入hdc shell命令，点击"执行"即可发送命令。
> 说明
>
> * 由于安全限制，当前hdc调试不支持reboot、reboot recovery等命令。
> * 输入命令时，可不携带"hdc shell"前缀，当携带前缀时，系统会自动过滤前缀后再执行命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/-HS1n0D9Q72rxFslCicMsQ/zh-cn_image_0000002719089010.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA757AC3CC0832E2F5FF6D44B168E653DF77BA1F8D92C81B54EF7F80643B4199 "点击放大")

此外，云调试已支持识别持续打印输出的shell命令（如hilog），并新增了停止操作。当系统识别出您输入的为持续打印日志的hdc shell命令时，命令执行一段时间后，"执行"按钮将自动变更为"停止"。如下图所示，您可根据需要随时点击"停止"以暂停命令执行。点击"停止"后，按钮将恢复为"执行"，您可以继续执行当前命令，或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/2KAdPQ3CSPufsR51mkaldg/zh-cn_image_0000002748608989.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB6CC77BF0CFE4F67589F90EF1412907EB8672DED0FBA4B10F706572AFE27488)清除按钮后执行其他hdc shell命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/yPh3ehdKRiKWGeEmTNvAsA/zh-cn_image_0000002723041258.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FC4A3D31BC8EDF62DAF7EBFC164DE122971EF96146967204E867C13EB6CD9EC)

## 模拟定位

您可以通过设置调试设备的地理位置信息，模拟应用在特定位置的使用情况。

调试设备申请成功后，进入调试页面，选择"控制参数"页签，点击"模拟定位"列表页，填写目标位置的城市、经度、纬度和海拔高度信息。填写完成后，点击"确定"，当页面提示设置成功时，即表示地理位置设置完成。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/-pqf-mDmSiW2YO11iJyk1A/zh-cn_image_0000002748528915.png?HW-CC-KV=V1&HW-CC-Date=20261201T083430Z&HW-CC-Expire=31536000000&HW-CC-Sign=31D0B42B3B6E7CE291189DE559F6A74DD659E687E5E82C051487352E4E0787AA "点击放大")

