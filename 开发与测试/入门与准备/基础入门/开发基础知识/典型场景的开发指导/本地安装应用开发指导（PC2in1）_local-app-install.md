# 本地安装应用开发指导（PC/2in1）

本地安装指应用不通过应用市场上架分发，而是由开发者或分发方在本地直接提供APP安装包，通过本地安装方式将应用安装到设备上。

从API版本26.0.1开始，系统支持用户在本地安装应用，本文将说明如何开发与使用支持本地安装的应用。

## 开发本地安装应用

### 创建APP

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择"开发者管理"。

2.在左侧导航栏选择"ID、证书和Profile > APPID"，进入"APPID"页面，点击"创建"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/DIl7TJpsThG9k9xeah_c_g/zh-cn_image_0000002840743935.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4A50E088056718F486E8CBA6801473567394663513DF08AC94D2BC8F074DB8A)

### 申请Developer ID证书和Profile

本地安装应用的签名配置，需申请Developer ID证书和Profile，详细流程可参考[申请证书和Profile文件](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-hmos-publish-app#section178461193713)。

**申请证书：**

1.参照[生成密钥和证书请求文件](https://developer.huawei.com/consumer/cn/doc/doccenter-atomic-service/configuring-signature#生成密钥和证书请求文件)准备好证书请求文件。

2.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择"开发者管理"。

3.在左侧导航栏选择"ID、证书和Profile > 证书"，进入"证书"页面，点击"新增证书"，证书类型必须选择DeveloperID证书：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/DSpmJAT2RMu46_7SC5nWvQ/zh-cn_image_0000002840623941.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FBE23843CC3A4CF4E950D3A8E1C9AFA7B9E25900DE3FBE9CAB307D3AB4A401D)

证书申请成功后，"证书"页面展示证书名称等信息。点击"下载"，将生成的证书保存至本地，供后续调试签名使用。

**申请Profile：**

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择"开发者管理"。

2.在左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击"添加"，Profile类型必须选择Developer ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/WgPqXdToTmSxGuJRKww7fQ/zh-cn_image_0000002812584092.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E127C6A10EC54F329CBB4138E8E8975035276321A4E9D564A9D6E89A6AB1E63)

Profile创建成功后，"Profile"页面展示Profile名称等信息。点击"下载"，将创建的Profile保存至本地，供后续调试签名使用。

### 签名配置

本地安装应用需要配置签名后才能安装，打开应用工程的签名配置，将之前步骤中申请的和签名相关的文件在签名配置中按照下图进行配置：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/8z96waqoSDat1VYk5Wi0DQ/zh-cn_image_0000002812744094.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F96530EB5CDA7706AF9C2C8280B83196AA8F45D3F00E1C2CE272138866CE4DD)

### 工程配置

本地安装应用仅支持PC/2in1设备类型，需修改模块级module.json5，配置deviceTypes字段为"2in1"，如下图所示：

```json
"deviceTypes": [
  "2in1"
]
```

本地安装应用的配置与普通应用不同，需修改工程级build-profile.json5，配置installerMode字段为true，如下图所示：

```json
"products": [
  {
    "buildOption": {
      "packOptions": {
        "installerMode": true
      }
    }
  }
]
```

### 编译打包

1. 选择工程目录，通过DevEco Studio菜单栏的构建(Build) > 编译 Hap(s)/App(s) > 编译 APP(s)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/gax-L2lgTvCgrVb_hL73sA/zh-cn_image_0000002840743937.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB3C86288E3CB656D575C4319801F1666959241D5EA99B2A390F6AEA6EA0D2E1)
2. 编译完成后，会在工程目录中生成对应的APP安装包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/PPCgElDCSxGoNIlMq9crAQ/zh-cn_image_0000002840623943.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC5D3A0907EBAACCEC2B1E6A72B82BFB52422996FA654CBD5A878C27928AA1A)

## 分发本地安装应用

本地安装应用的签名证书由开发者持有，不依赖应用市场的上架分发体系。因此，HarmonyOS允许开发者**自行选择分发渠道**，将签名后的APP安装包通过任意途径分发给用户。

系统侧的分发约束如下：

1、**安装包必须携带有效签名证书** --- 系统在安装时会验证该软件是否来自已知的开发者且未被修改。

2、**用户需授权安装来源** --- 首次安装非应用市场来源的应用时，用户需在**设置 > 隐私和安全 > 高级** ，打开**允许来自非应用市场的应用**开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/x1k06DQ5SCuQqEAbhuGG3A/zh-cn_image_0000002812584094.png?HW-CC-KV=V1&HW-CC-Date=20261221T083048Z&HW-CC-Expire=31536000000&HW-CC-Sign=374533A3789EA56DF174C56D74D8DC08DD3B2B950BDDED29225259A3387BF474)

除上述约束外，开发者可自由决定分发方式、分发范围和目标受众。

