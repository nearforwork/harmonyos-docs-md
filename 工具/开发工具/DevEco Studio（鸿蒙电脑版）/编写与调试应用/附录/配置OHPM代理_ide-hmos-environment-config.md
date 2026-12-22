# 配置OHPM代理

鸿蒙电脑DevEco Studio开发环境依赖于网络环境，需要连接上网络才能确保工具的正常使用。一般来说，如果使用的是个人或家庭网络，是不需要配置代理信息的，部分企业网络受限的情况下，才需要配置代理信息。可通过如下步骤进入代理配置。

1. 进入OHPM代理设置界面。
   * 在打开了工程的情况下，单击界面右上角**设置> 扩展 > Ohpm > 优化配置**。
   * 在欢迎页单击打开一个空目录或空文件，单击界面右上角**设置> 扩展 > Ohpm > 优化配置**。
2. 配置OHPM设置。
   * **OHPM仓库** ：配置ohpm仓的地址信息。

     ```screen
     https://ohpm.openharmony.cn/ohpm/
     ```


   * **HTTP代理** ：代理服务器信息。其中，**主机名** 为代理服务器主机名或IP地址，**端口号** 为代理服务器对应的端口号。如果需要配置账号密码，请使用如下格式进行配置：

     ```screen
     http://user:password@proxy.proxyserver.com
     ```

   * **启用HTTPS代理**：同步配置HTTPS代理信息。

   填写并勾选以上信息后，点击确认。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/2WZtPhhcTCOWDVSq-39TXw/zh-cn_image_0000002838446869.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8020110AA93C7374CBD70A4945AF7715C84C5EC8BBD922A99F2F1E9E353B806B "单击放大")
3. 代理配置完成后，点击底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/21ThYdZYQdO_65IMfFA5TA/zh-cn_image_0000002810166938.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7FE9876B5A30EB7D77A0A82AC6D3A3707E80BDB8BF85F847F7A259A11BE11B)终端图标，可执行如下命令验证代理是否配置成功。执行结果如下图所示，则说明代理设置成功。

   ```screen
   ohpm info @ohos/lottie
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/RfFfKTgxQsCdNX9lwOqNFw/zh-cn_image_0000002838366859.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B4F1E68CF1E688E852ADA42D910EFD7C9A6A76578DE2777BDB33F42091A4C05 "单击放大")

> 说明
>
> ohpm默认校验registry仓库地址证书。如果环境检查中ohpm registry access出现'SELF_SIGNED_CERT_IN_CHAIN'或'UNABLE_TO_VERIFY_LEAF_SIGNATURE'等证书校验错误时，请查看[FAQ](https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/development-environment-faq-0005)解决证书校验错误问题。

在此界面配置的代理信息将写入"/storage/Users/currentUser/.ohpm"目录下的**.ohpmrc**文件。

1. 进入/storage/Users/currentUser/.ohpm，打开**.ohpmrc**文件。

   > 说明
   >
   > 在文件配置前，若此路径下无.ohpmrc文件，完成OHPM代理设置后会自动生成；若此路径下存在.ohpmrc文件，完成OHPM代理设置后会生成新.ohpmrc文件，原文件以备份形式存在。

2. 修改ohpm仓库信息，示例如下所示：

   ```screen
   registry=https://ohpm.openharmony.cn/ohpm/
   ```

3. 修改ohpm代理信息，在http_proxy和https_proxy中，将user、password、proxyserver和port按照实际代理服务器进行修改。示例如下所示：

   ```screen
   http_proxy=http://user:password@proxy.proxyserver.com:port
   https_proxy=http://user:password@proxy.proxyserver.com:port
   ```

   > 说明
   >
   > 如果password中存在特殊字符，如@、#、*等符号，可能导致配置不生效，建议将特殊字符替换为ASCII码，并在ASCII码前加百分号%。常用符号替换为ASCII码对照表如下：
   > * !：%21
   > * @：%40
   > * #：%23
   > * $：%24
   > * &：%26
   > * *：%2A

4. 将ohpm配置到环境变量中。

   * 在**此电脑 > 属性 > 高级系统设置 > 高级 > 环境变量**中，在系统或者用户的PATH变量中，添加ohpm安装位置下bin文件夹的路径。默认路径为：DevEco Studio安装目录\tools\ohpm。

5. 代理配置完成后，下载并打开[命令行工具](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-command-line-tools)，执行如下命令验证网络是否正常。

   ```screen
   ohpm info @ohos/lottie
   ```

   执行结果如下图所示，则说明代理设置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/vH0v-px5QZmgre8VuXtIFg/zh-cn_image_0000002838446871.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1971993B007FDA009330434B7DCE05B0B14E01F752A70F820BE90C2995BA5E7)

