# 发布应用

HarmonyOS通过数字证书（.cer文件）和Profile文件（.p7b文件）等签名信息来保证应用/元服务的完整性，应用/元服务上架到AppGallery Connect（AGC）必须通过签名校验。因此，您需要使用发布证书和Profile文件对应用/元服务进行签名后才能发布。

26.0.0以下的版本，开发者需要准备签名所需的密钥、证书请求文件、发布证书、Profile文件等，对应用进行手动签名和编译构建后，将软件包上传到AGC。

从26.0.0版本开始，开发者只需将应用进行编译构建后上传到AGC。在上传的过程中，无论应用之前是否已签名，DevEco Studio都会对应用重新进行签名，支持使用AGC自动生成的[云管理证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cloud-cert-0000002572233173)，也支持使用开发者创建的证书。

## 约束与限制

使用Beta版本的DevEco Studio开发的应用无法上架应用市场，仅可用于本地开发调测。如有应用上架的诉求，请使用Release版本进行开发。

## 26.0.0及以上版本

### 编译构建.app文件

> 注意
>
> 应用上架时，要求应用包类型为Release类型。

1. 单击**Build > Build Hap(s)/APP(s) > Build APP(s)**，等待编译构建生成应用包。

   > 说明
   >
   > 构建模式是<Default>时，构建APP包，默认Release模式；构建HAP/HSP/HAR包，默认Debug模式。更多说明请参考[构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-compilation-options-customizing-guide#section192461528194916)。

2. 编译构建完成后，可以在工程目录**build > outputs > {product}**下，获取应用包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/itIXLjYwTbyWGETKcM5Hsw/zh-cn_image_0000002792863962.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0250EFC08A0B2638A9CC6AA37C2727B56F9498F42E8CD8C20ED018BD70ECB922)

### 上传软件包

**约束与限制**

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 该功能将会把您的应用包传至AppGallery Connect用于测试或上架。为了您的信息安全，请勿上传带有个人敏感信息的数据（如密码、源代码、私钥、调试安装包、业务日志等信息）。
* 仅支持上传工程build/outputs目录下的软件包，上传前请确保工程已构建App包。

**操作步骤**

1. 在DevEco Studio菜单栏，点击**Build > Upload Product。** 若未登录，请点击**Sign in**登录华为开发者账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/aZw52aFlTS6k9PG35Kz9eA/zh-cn_image_0000002792863954.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=30A731BCDFC49D46635296A705A9C9F2AE877B52F693D9B49AE8A74BDB20E948)

2. 登录成功后，返回DevEco Studio进入软件包上传界面，确认用户名称和团队信息，在当前工程已构建的App包列表中选择需要上传的软件包，点击**Distribute App**开始上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/-iVJV_ivSpO72qecA3gICg/zh-cn_image_0000002793023922.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=879586E8567A4BCD6B242CB31043F4A82881F90A503F0925174FFD8FBBDEB224)

3. 选择所需的上传类型，上传类型包含AppGallery Connect、Testing Only、Custom三种，然后点击**Next**。

   * **AppGallery Connect**：使用云管理证书和Profile，对应用重新签名；将软件包上传到AGC用于测试和发布，同时上传符号表信息。
   * **Testing Only**：使用云管理证书和Profile，对应用重新签名；将软件包上传到AGC用于测试，同时上传符号表信息。
   * **Custom**：自定义上传配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/ULxNq7HHQOiy40ZIJI72Jg/zh-cn_image_0000002821743851.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA79054CD9CC3471C2AE3C6E027035C41A71DA0CE0D58DB01AB553857B7717BD)

4. 检查应用是否已在AGC注册或关联待发布的应用，未注册或未关联待发布的应用可在DevEco Studio中创建或关联。

   * 应用未在AGC注册，在窗口中配置应用名称、应用包名等信息，创建应用和发布应用，点击**Next** 。
     * **Project**：项目名称，可创建新项目或选择团队已有项目。
     * **App type**：应用类型，从软件包中获取。
     * **App name**：应用名称。
     * **App package name**：应用包名，从软件包中获取。
     * **App category**：应用分类。
     * **Device Type**：设备类型。
     * **Language**：默认语言。

     各选项更多说明请参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/agc-help-create-app-0000002247955506)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/arjVK96zTaixB88Gee949g/zh-cn_image_0000002821823855.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=67A319BEA7747936F213165B56552EBDE99577C5C8F8764CF583534C7F0CDAE8)
   * 应用在AGC已注册但未关联创建待发布的应用，在窗口中配置**App name** （应用名称）、**App package name** （应用包名）、**Device Type** （设备类型）、**Language** （默认语言），点击**Next** ，会同步在AGC上关联创建待发布的应用。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/pixTU5XgS3qrx9vcxIylng/zh-cn_image_0000002792863952.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6190D3B3BAC454F5BA2C4F329D15E09C54D6C6F09237B08045627BB4C865F98E)
   * 应用已在AGC注册并且已关联创建待发布的应用，选择**AppGallery Connect** 或**Testing Only** 的上传类型，会跳转至[步骤8](#li1944219257111)查看软件包上传结果；选择**Custom**上传类型，进入下一步配置软件包的使用场景。

5. 选择Custom上传类型，点击**Next**，进入签名配置界面。使用场景如下：

   * **Upload to AppGallery Connect for test and publish**：上传的软件包用于测试和发布。
   * **Upload to AppGallery Connect for test**：上传的软件包用于测试。
   * **Upload Symbol table**：上传符号表。
   * **Manage Build Version**：自动管理构建版本，Build Version值由AGC计算后更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/fVblvl1-QbuG1m_h7aoIjA/zh-cn_image_0000002821743859.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C56CE85ACC687380EDF79B90B2AB04A13D57673257891733C1233C45D3233A9)

6. 选择签名管理方式。

   * **Automatically manage signing**：自动管理签名，使用云管理证书和Profile，对应用重新签名。
   * **Manually manage signing**：手动管理签名，开发者自行配置签名信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/4Z_xHjfHQ3WophDqccZ4kg/zh-cn_image_0000002821743855.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E3841570D7DAE3C6BD0E9841ACDC63FC0CBBEF84BD6960672A2AA062DDECB4E)

   手动管理签名时，在Distribution Certificate选择**Create Certificate** （创建证书）或**Import Certificate** （导入证书），在Distribution Profile选择**Import Profile** （导入Profile）和**Download Profile** （下载Profile）。
   * **创建或导入证书**

     创建证书，操作界面如下，各选项含义和填写要求请参考[生成密钥和证书请求文件](#section1079214271414)。创建完成后，在AGC申请[发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)。

     导入证书，则需要导入本地已有的密钥库文件（.p12的密钥库文件）和证书（.cer文件）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/Ndap7AltS7qx_GiKwupfUQ/zh-cn_image_0000002821823873.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=300037206061B4E6B1EAE7362D85527A3D0396D0FF87EB67365809EE981F7039)
   * **导入或下载Profile**

     导入Profile，在本地选择与证书匹配的.p7b文件，或在AGC下载Profile后导入。

     下载Profile，开发者可以选择.p7b文件，选择后会从AGC下载到本地。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/-mvq6lUMTvqEvske-3KRwA/zh-cn_image_0000002821823871.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1886E20E5099DE306112475352FD2E22CC1A8410D771EC17393654DE80D9C96)

7. 签名成功后，在选择的软件包路径下会生成"re-signed.app"为后缀的软件包，检查软件包信息，点击**Upload**上传软件包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/3scNXYyvRtWVLdwgM_kn4g/zh-cn_image_0000002792863960.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6757361A3C91DA7B28E7D6363E28A5CE83B9AE4E5FA540A97E3EC50ABE1440E)

8. 上传软件包成功后，点击**AppGallery Connect** 可进入AGC查看软件包上传记录和检测结果，具体请参考[上传软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-upload-pkg-0000002277983368)。点击**OK**，关闭上传页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/_DVWCLi1SfydVureJpq-Eg/zh-cn_image_0000002821743853.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E08E5D38FEEE962AAF922EEDFDA3CE15585CA1ABB2D040AD5CC6803C5D6DA22)

### 发布.app文件到应用市场

将HarmonyOS应用/元服务打包成.app文件后上架到应用市场，发布详细操作指导请参考[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)或[发布元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-atomic-0000002327731065)。

## 26.0.0以下版本

### 发布流程

开发者完成HarmonyOS应用/元服务开发后，需要将应用/元服务打包成App Pack（.app文件），用于上架到AppGallery Connect。发布应用/元服务的流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/NOvzgn9qSIWakJVfHx5DGw/zh-cn_image_0000002793023920.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7915B7386EE6C45092CB293577526C841701C3BF653CAB7ED664CF3CC67BFC0D)

### 生成密钥和证书请求文件

HarmonyOS应用/元服务通过数字证书（.cer文件）和Profile文件（.p7b文件）来保证应用/元服务的完整性。在申请数字证书和Profile文件前，需要提前生成密钥（存储在格式为.p12的密钥库文件中）和证书请求文件（.csr文件）。

**基本概念**

* **密钥**：包含非对称加密中使用的公钥和私钥，存储在密钥库文件中，格式为.p12，公钥和私钥对用于数字签名和验证。
* **证书请求文件**：格式为.csr，全称为Certificate Signing Request，包含密钥对中的公钥和公共名称、组织名称、组织单位等信息，用于向AppGallery Connect申请数字证书。
* **数字证书**：格式为.cer，由AppGallery Connect颁发。
* **Profile文件**：格式为.p7b，包含HarmonyOS应用/元服务的包名、数字证书信息、描述应用/元服务允许申请的证书权限列表，以及允许应用/元服务调试的设备列表（如果应用/元服务类型为Release类型，则设备列表为空）等内容，每个应用/元服务包中均必须包含一个Profile文件。

当前支持通过DevEco Studio和[CertificateTool](#section72897415171)两种方式生成密钥和证书请求文件。
> 说明
>
> CertificateTool生成密钥和证书请求文件的操作界面与DevEco Studio 6.1.0 Beta2及以上版本一致，文档以DevEco Studio进行说明。
>
> 使用CertificateTool生成时，操作界面中各选项的含义和填写要求请参考DevEco Studio 6.1.0 Beta2及以上版本。

**DevEco Studio 6.1.0 Beta2及以上版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。

   > 说明
   >
   > 如果本地已有对应的密钥，无需新生成密钥，可以在**Generate Key**界面中单击下方的Skip跳过密钥生成过程，直接使用已有密钥生成证书请求文件。

2. 填写密钥库文件，若已有的密钥库文件（存储有密钥的.p12文件），单击**Select an existing key**进行选择。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/etq2TsSgQReQD-AARSMjAA/zh-cn_image_0000002793023924.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=40918DFE4235288E922FA2DAC2AC9F12EA9A29BD4F35DAF9446BEE966AC02582)

3. 在**Generate Key** 窗口，填写密钥库信息后，点击**Next**。

   * **Keystore Name**：填写p12文件名称，仅允许包含字母、数字、下划线（_）、中划线（-）、句点（．）。
   * **Select file save path**：设置密钥库文件存储路径。
   * **Key store Password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
   * **Confirm password**：再次输入密钥库密码。
   * **Alias**：密钥别名。请记住该别名，后续签名配置需要使用。
   * **Advance Setting** ：密钥库文件的高级设置，选填。
     * **Validity(years)：**选填，证书有效期，建议设置为25年及以上，覆盖应用/元服务的完整生命周期。
     * **First and last name：**选填，通用名称，可填写应用名称或开发者姓名等。
     * **Organizational unit**：选填，组织单位，可填写部门名称或个人开发等。
     * **Organization：**选填，组织名称，可填写公司全称或开发者姓名等。
     * **City or locality：**选填，城市或地区。
     * **State or province：**选填，州或省。
     * **Country code(XX)：** 选填，[国家码](https://developer.huawei.com/consumer/cn/doc/app/agc-help-connect-api-appendix-countrycode-0000002236201362)。

     > 说明
     >
     > First and last name、Organizational unit、Organization、City or locality、State or province填写要求小于64个字符，不可使用双引号（"）、单引号（`）、斜杠（\）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/evJzYDpdQ_uRprBTNaHCBQ/zh-cn_image_0000002792863968.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC613D673AB15F9FE56450E7EFC73689C17F6350CC0B086C6B96E528969CCA60)

4. 在**Generate** **Certificate Request File (CSR)** 窗口，设置CSR文件名和CSR文件存储路径后，点击**Finish**。

   * **CSR File Name**：填写CSR文件名称，仅允许包含字母、数字、下划线（_）、中划线（-）、句点（．）。
   * **Select file save path**：设置CSR文件存储路径。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/Qw6QBzMHRzSVeHFBNXsWIw/zh-cn_image_0000002792863950.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=44703543A482812BEA0148CE148FAF939716F173A8E7FB554DBC7B1AD0403D7E)

5. 创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）、证书请求文件（.csr）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/2alEoV-TQbyEWWte1sAMGw/zh-cn_image_0000002792863956.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BE1E31F4C451F97F68ABD58A38735A4226783F20352138B0AC10A984E1EED7B)

**DevEco Studio 6.1.0 Beta2以下版本**

1. 在主菜单栏单击**Build > Generate Key** **and CSR**。

   > 说明
   >
   > 如果本地已有对应的密钥，无需新生成密钥，可以在**Generate Key**界面中单击下方的Skip跳过密钥生成过程，直接使用已有密钥生成证书请求文件。

2. 在**Key Store File** 中，可以单击**Choose Existing** 选择已有的密钥库文件（存储有密钥的.p12文件）；如果没有密钥库文件，单击**New**进行创建。下面以新创建密钥库文件为例进行说明。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/RFaJD6M6Re-oxIufEj8Kgw/zh-cn_image_0000002821743867.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=442F1359E2558EB696592306C539E28D5852598E6FB583A652B42BF0F61C588F "单击放大")

3. 在**Create Key Store** 窗口中，填写密钥库信息后，单击**OK**。

   * **Key Store File**：设置密钥库文件存储路径，并填写p12文件名。
   * **Password**：设置密钥库密码，必须由大写字母、小写字母、数字和特殊符号中的两种以上字符的组合，长度至少为8位。请记住该密码，后续签名配置需要使用。
   * **Confirm Password**：再次输入密钥库密码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/JIibSYL-QrujJTFLC5dg0A/zh-cn_image_0000002821743849.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0834913139D976D2B94246CFCD3544C867A0F3C83D025EB2E72CBE064BA852D9 "单击放大")

4. 在**Generate Key** **and CSR** 界面中，继续填写密钥信息后，单击**Next**。

   * **Alias**：必填，别名，用于标识密钥名称。请记住该别名，后续签名配置需要使用。
   * **Password**：必填，密码，与密钥库密码保持一致，无需手动输入。


   * **Validity(years)：**选填，证书有效期，建议设置为25年及以上，覆盖应用/元服务的完整生命周期。
   * **First and last name：**选填，通用名称，可填写应用名称或开发者姓名等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Organizational unit**：选填，组织单位，可填写部门名称或个人开发等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Organization：**选填，组织名称，可填写公司全称或开发者姓名等。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **City or locality：**选填，城市或地区。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **State or province：**选填，州或省。字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。
   * **Country code(XX)：** 选填，[国家码](https://developer.huawei.com/consumer/cn/doc/app/agc-help-connect-api-appendix-countrycode-0000002236201362)。

   > 说明
   >
   > First and last name、Organizational unit、Organization、City or locality、State or province要求：字符长度为（0，64），且不可使用（双引号）"、（斜杠）\、（反引号）`。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/yCcVZbKGTrWs-dl9X-QVJQ/zh-cn_image_0000002792863964.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F296044833B721BA899FA56B3F7FD8CE4AE1E6FB9A611820D17AB0850FFD3DD)

5. 在**Generate Key** **and CSR**界面，设置CSR文件存储路径和CSR文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/g90Eu6ptRMGH6LzC3chkIA/zh-cn_image_0000002792863966.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=15C5AC77CE5DE490AF5B706C7126F496BF3F2052B2008B4DC75AAE848DE6D915 "单击放大")

6. 单击**OK**按钮，创建CSR文件成功，可以在存储路径下获取生成的密钥库文件（.p12）和证书请求文件（.csr）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/cx1jGoZyRbuo4-d-jvU5pg/zh-cn_image_0000002821823865.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0131BBFF28235A1FFA2BDA61DFCABC3DFF5167DA6C328EF9CC2314F0139CCC43)

### 申请发布证书和发布Profile文件

1. 创建HarmonyOS应用/元服务。在AGC中创建一个HarmonyOS应用/元服务，用于申请发布证书和Profile文件，具体请参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)和[创建元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-atomic-service-0000002247795706)。
2. 申请发布证书和发布Profile文件。在AGC中申请、下载发布证书和Profile文件，具体请参考[申请发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-cert-0000002283336729)和[申请发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)。
3. 申请完发布证书和发布Profile文件后，请在DevEco Studio中进行签名。 说明
   > * 如果申请元服务的签名证书，在"创建应用"操作时，"是否元服务"选项请选择"**是**"。
   > * 使用发布证书和发布Profile文件进行手动签名，只能用来打包应用上架，不能用来运行调试工程。

### 配置签名信息

使用制作的私钥（.p12）文件、在AppGallery Connect中申请的证书（.cer）文件和Profile（.p7b）文件，在DevEco Studio配置工程的签名信息，构建携带发布签名信息的APP。

在**File >** **Project Structure >** **Project > Signing Configs** **> default** 界面中，取消勾选"Automatically generate signature"和"Associate with registered application"，分别配置密钥(.p12文件)、Profile(.p7b文件)和数字证书(.cer文件)的路径等信息。

* **Store File**：选择密钥库文件，文件后缀为.p12。
* **Store Password**：输入密钥库密码。
* **Key Alias**：输入密钥的别名信息。
* **Key Password**：输入密钥的密码。
* **Sign Alg**：签名算法，固定为SHA256withECDSA。
* **Profile File**：选择申请的发布Profile文件，文件后缀为.p7b。
* **Certpath File**：选择申请的发布数字证书文件，文件后缀为.cer。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/RJhgR4CZSVSW1I_UTaw6lw/zh-cn_image_0000002792863958.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4AC6365FBCED156FC1D8FC3AB67E87246FA3901818442080B73F1EBEE2EE01D "单击放大")

设置完签名信息后，单击**OK** 进行保存，然后使用DevEco Studio生成APP，请参考[编译构建.app文件](#section212415961214)。

### 编译构建.app文件

> 注意
>
> 应用上架时，要求应用包类型为Release类型。

1. 单击**Build > Build Hap(s)/APP(s) > Build APP(s)**，等待编译构建完成已签名的应用包。

   > 说明
   >
   > 当未指定[构建模式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-compilation-options-customizing-guide#section192461528194916)时，构建APP包，默认Release模式；构建HAP/HSP/HAR包，默认Debug模式。
   >
   > 即**Build APP(s)**时，默认构建的APP包为Release类型，符合上架要求，开发者无需进行另外设置。

2. 编译构建完成后，可以在工程目录**build > outputs > default**下，获取带签名的应用包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/qH_2QLR2TAyd6w6_fINdzw/zh-cn_image_0000002821823869.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D04E014A3A30BB1CBF7B64DC42B606C68F91D2108D73E1FF816C0728FA9C3F3E)

### 上传软件包

DevEco Studio 5.0.5.200版本开始，支持在DevEco Studio内上传应用软件包。上传软件包前，请先[创建应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。

**约束与限制**

* 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。
* 该功能将会把您的应用包传至AppGallery Connect用于测试或上架。为了您的信息安全，请勿上传带有个人敏感信息的数据（如密码、源代码、私钥、调试安装包、业务日志等信息）。
* 仅Build Mode为Release的应用支持上传软件包，且确保软件包已配置Release签名。
* 同时支持通过[AppGallery Connect上传软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-upload-pkg-0000002277983368)。

**操作步骤**

1. 在DevEco Studio菜单栏，点击**Build > Upload Product。** 若未登录，请点击**Sign in**登录华为开发者账号。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/ACz1q8pGSfuQQ0KXF3dYIw/zh-cn_image_0000002793023906.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=02B77DA52BD66F9F9F595B7FA6C0226199517B3C4BC601D33AFF4B7347D427F3 "单击放大")

2. 登录成功后，返回DevEco Studio进入软件包上传界面。确认当前工程的product信息，选择需要上传的软件包类型，点击**OK**开始上传。

   * 若当前上传的软件包仅做测试发布，请选择**Generate app package and upload it to AppGallery Connect for test**。
   * 若软件包需要在全网正式发布，请选择**Generate app package and upload it to AppGallery Connect for test and publish**。

   > 说明
   > * 如需上传符号表信息，请勾选**Upload your app's symbols**选项。
   > * 上传的product可以通过点击DevEco Studio编辑区域右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/PgwjwJFJTbGsNrUNv3begQ/zh-cn_image_0000002821743863.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C4C05FDE35B509C2F78391AB79BE3DB6E6A064FE749DA845D1CD6D815FC740)图标进行查看及切换。
   > * 可通过app.json5中bundleName/versionName字段修改当前product对应的包名/版本号信息。必须使用当前开发者账号下已在AppGallery注册且真实存在的包名。
   > * Build Version值由AGC计算后回传填入。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/qoEANy25Sm2VlXIUe2W1UA/zh-cn_image_0000002821743857.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E9B79843614FE7B695EE213C6918F89A2DAB7118AD5ADFEBF4288B3822D142)

3. 上传完成后，出现云测试的结果，点击**View Full result in AppGallery Connect** 可进入AGC查看软件包上传记录和检测结果，具体请参考[上传软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-upload-pkg-0000002277983368)。点击**Close**关闭上传页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/ifGng1UVQRGIfPfXbcqC_g/zh-cn_image_0000002821743861.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=595AAEF36ED79D34C60987F413A3BAAF72FFE7EF2635D78798204B160CC18B7C)

### 发布.app文件到应用市场

将HarmonyOS应用/元服务打包成.app文件后上架到应用市场，发布详细操作指导请参考[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)或[发布元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-atomic-0000002327731065)。

## 附录

### CertificateTool下载

|平台|包名|版本号|SHA256校验码|更新时间|
|:--------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------|:---------------------------------------------------------------|:---------|
|Windows(64-bit)|[certificate-tool-windows-x64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/92/v3/aqVWHUspRTO9BJKZ-5NULQ/certificate-tool-windows-x64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021601Z&HW-CC-Expire=315360000&HW-CC-Sign=71B0174C33B7E64463BA3D3E0530998CF4FDEB56D80C6F177BAED3E8E7488750)|1.0.0.1|dee6c2ae3b300fd7450bbeb2aadd96f1099ee5235ae627afcfad9b3ed3ded7da|2026/04/20|
|Mac(64-bit)|[certificate-tool-mac-x64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/bc/v3/l9egptIHRIyxS4tM_SPzuQ/certificate-tool-mac-x64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021701Z&HW-CC-Expire=315360000&HW-CC-Sign=A3B7F4BA42F7790DDA25A916B3EEFDDA52C905DCCE85D362AF4A576F152FFC67)|1.0.0.1|8afc53e6714cb7e8840114065012b5f706c265c056491c240e5433be311bf084|2026/04/20|
|Mac(ARM64)|[certificate-tool-mac-arm64-1.0.0.1.zip](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_package_901_9/90/v3/TeaUV0NbSvSx15zqhZRY0Q/certificate-tool-mac-arm64-1.0.0.1.zip?HW-CC-KV=V1&HW-CC-Date=20260420T021801Z&HW-CC-Expire=315360000&HW-CC-Sign=604E5AA8AFCCE2FF2127308E0F94B0830DB8E52C24DFF0AA5E0118E55EAAA878)|1.0.0.1|07283684624b11c2db0c2ce2654729b5114b3085df68736a43967eda247a7b4e|2026/04/20|

