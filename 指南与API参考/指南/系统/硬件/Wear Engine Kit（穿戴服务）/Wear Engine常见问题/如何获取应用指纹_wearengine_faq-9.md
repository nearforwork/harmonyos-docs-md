# 如何获取应用指纹

## iOS手机侧应用

iOS手机侧应用没有指纹信息，需填写非空字符串作为指纹信息，更多请参考[手机侧应用发送点对点消息](https://developer.huawei.com/consumer/cn/doc/connectivity-Guides/phone-send-message-ios-0000001875158886#section795719274334)。

## Android手机侧应用

Android手机侧应用开发时，应用指纹信息是SHA256指纹，操作如下。

1. 生成签名证书，具体请参考[配置签名证书](https://developer.huawei.com/consumer/cn/doc/connectivity-Guides/addingappid-packagename-0000001050818013#section1041814153312)。

2. 使用JDK携带的Keytool工具导出签名证书中的SHA256信息。

   **Windows系统**

   a. 打开cmd命令行工具，执行cd命令进入keytool.exe所在的目录。

   b. 执行keytool -list -v -keystore <keystore-file>命令，其中<keystore-file>为应用签名证书的完整路径。

   示例：

   ```cmd
   cd C:\Program Files\Java\jdk\bin
   keytool -list -v -keystore C:\TestApp.jks
   ```

   **macOS系统**

   打开Terminal终端，执行命令keytool -list -v -keystore <keystore-file>，其中<keystore-file>为应用签名证书的完整路径，按提示进行操作。

   示例：

   ```cmd
   keytool -list -v -keystore /Users/admin/Downloads/Demo.jks
   ```

3. 获取SHA256指纹，下图为Windows示例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/VHPKTt8ST3uiDkFZqBi2gg/zh-cn_image_0000002840625375.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7B82046AE752F302BA8E5FBB05B86202F0D081A34622BDF4AF8B37E390E5662)

## HarmonyOS 5.0之前版本手机侧应用

HarmonyOS 5.0之前（如HarmonyOS 2.x/3.x/4.x）版本的手机侧应用开发时，应用指纹信息是SHA256指纹。具体请参考[Android手机侧应用](#android手机侧应用)。

## HarmonyOS 5.0及之后版本设备的应用

* Phone/Tablet/Wearable设备的应用，应用指纹信息是AppGallery Connect平台提供的APP ID值。

  登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)平台，在"开发与服务"中选择目标应用，获取"项目设置 > 常规 > 应用"的APP ID。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/YhybnnExTam1d0zXLEe_Lw/zh-cn_image_0000002812585518.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD440D6DB0C54E26511C5299451D73C1A93737BB1CD3441089D496E1C7005DF4)
* Lite Wearable设备的应用，应用指纹信息是应用包名_base64Encode(公钥)，操作如下。

  1. 用文本格式打开[数字证书.cer文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)，将最后BEGIN CERTIFICATE、END CERTIFICATE以及中间信息复制到新的文本，创建一个新的.cer文件。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/6H68OxLfRBWkAxBBSBLuSw/zh-cn_image_0000002812745522.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=F60FBC3C5403F7049632DACD4A7F5603AD2FA95199419B4B6AC9950B3F2513AB)
  2. 获取公钥信息pubKey。

     **Windows系统** ：打开新的cer文件，点击"详细信息"，点击"公钥"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/xgqNU0QZQJuz0fNKvrPjTw/zh-cn_image_0000002840745365.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=E303F445C4607DB6E5BEAC040BECAAB69E766CB546C0C23E659C909D6A4C048F)

     **MacOS系统**：执行openssl x509 -in test.cer -text -noout命令，其中test.cer替换为新cer文件的名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/CDn01KMLRc67L2jnelXd_Q/zh-cn_image_0000002840625377.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCBA6580881CC0E6B5E7FF744013281F0E0B11B331E1A51CCEA806F158FBA825)
  3. 将pubKey进行base64Encode编码。

     删除前一步获取的证书公钥信息中空格/冒号，删除后如04d929a057d784d95dcf7a15dcdea9d88aeb0a7b86fdafdf5b83bc5435917f2a3dcaa6f97b355462bc5301e00c4ed8aa4165e2111ec77f4b03abca02b06a212b，然后进行base64编码，结果为BNkXKaBX14TZXc96FdzeqdiK6wp7hv2v31uDvFQ1kX8qPcqm+Xs1VGK8UwHgDE7YqkFl4hEex39LA6vKArBqISs=。开发者可以通过第三方网站（如[tomeko.net](https://www.tomeko.net/online_tools/hex_to_base64.php?lang=en)）进行转码。
  4. 指纹信息为应用包名_base64Encode(pubKey)，例如：com.huawei.wearengine_BC5Z9/29Yn93xSa9XkQ2HN5GikugmXjor9se0VwnOENK9t4uFK4VlRpOHv4B3lphjIa7P6Sh61CFRsT0MZNhuV8=。

