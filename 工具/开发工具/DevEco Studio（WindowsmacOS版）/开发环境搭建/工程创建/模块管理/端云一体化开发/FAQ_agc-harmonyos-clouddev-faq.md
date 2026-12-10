# FAQ

## 使用DevEco Studio打开端云一体化项目文件夹，左侧的项目列表不显示云侧工程

**问题现象**

开发者使用DevEco Studio打开端云一体化项目文件夹，左侧的项目列表不显示云侧工程"CloudProgram"。

**解决措施**

端云一体化工程根目录下只允许有"Application"与"CloudProgram"文件夹，不能有其他文件。否则，DevEco Studio会把该工程当成纯端侧工程，不显示云侧工程"CloudProgram"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/JZ2_D0jxTfK8TXWUWa2g7w/zh-cn_image_0000002313987669.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E007EF5D122CB604311BCB88E4237AAF6A4A5DA9EE65BBABEA6B7862ED1F106E)

## 部署云数据库时，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."

**问题现象**

部署云数据库失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."

**解决措施**

出现此错误，表示HarmonyOS 开发者中心的存储区数量超过最大限制。

部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。

**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**

## 部署云数据库时，提示"clouddb deploy failed. Reason is existing fields cannot be modified."

**问题现象**

部署云数据库失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/klBQX3HXR_ms05Rilk-diQ/zh-cn_image_0000002179338656.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=44A14A5CDB6C9E59608CCCCFEB0AC2964595C5E7E06DA668190F1DDA63771FCC)

**解决措施**

出现此错误，可能是您在本地对象类型内做了与云端不兼容的修改。

对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。

**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

## 体验端云一体化模板APP功能时，云存储上传图片失败，Hilog中打印"on response {"version":"HTTP/1.1","statusCode":403,"reason":"Forbidden","headers":{}}"

**问题现象**

体验端云一体化模板APP功能时，云存储上传图片失败，Hilog中打印"on response {"version":"HTTP/1.1","statusCode":403,"reason":"Forbidden","headers":{}}"。

**解决措施**

出现此错误，原因是访问权限不足，可采用以下任一方法解决：

* [将云存储的安全策略配置为始终可读写](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-emptyability#li1693311281068)
* 参考[AuthProvider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon#authprovider)获取用户凭据

## 体验端云一体化模板APP功能时，云数据库界面不展示数据，Hilog中打印"schemaJson_ is empty"

**问题现象**

体验端云一体化模板APP功能时，云数据库界面不展示数据，Hilog中打印"schemaJson_ is empty"。

**解决措施**

请检查resources/rawfile目录下是否存在schema文件。schema文件是云数据库功能依赖的必要文件，部署云数据库成功时会自动产生。如schema文件不存在，请重新部署云数据库，或[从HarmonyOS 开发者中心导出](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/VT3ILI2mSoqIjw6GRvFgPg/zh-cn_image_0000002179338664.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=570C7867E89B40041371448BEBC5BC2F37203ABB17B0E2E60C27EF684076E17A)

## 云数据库无法新建数据条目，Hilog中打印"2001015:permission denied"

**问题现象**

云数据库无法新建数据条目，Hilog中打印"2001015:permission denied"。

**解决措施**

出现此错误，是因为APP操作者的角色权限不足，请检查[操作的对象类型的权限配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-objecttype#li01856582915)。

## 云函数调用失败，error message包含"404:160404:Trigger not exist"

**问题现象**

云函数调用失败，error message包含"404:160404:Trigger not exist"。

**解决措施**

出现此错误，是因为云函数未部署。error message中的404是服务端返回的HTTP状态码，表示找不到对应的函数。

## 云函数调用失败，error message包含"hmos auth app doesn't have permission"

**问题现象**

云函数调用失败，error message包含"hmos auth app doesn't have permission"。

**解决措施**

出现此错误，是因为选择的签名方式有误。推荐您使用[关联注册应用进行签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)方式，或者使用[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

## 云函数部署失败，提示"The function type cannot be changed"

**问题现象**

云函数部署失败，错误信息中提示"The function type cannot be changed"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/Dram1toHTg-HoSZqbrb7Jg/zh-cn_image_0000002214858977.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=816AEC82C14D4C1AF2947A848D656A68456BAAACA7B4CC8BE22AF9484C6CBE91)

**解决措施**

出现此错误，是因为云函数分为传统云函数类型和云对象类型。一种类型的云函数在部署到HarmonyOS 开发者中心后，不允许再变更成另一种类型。您可以前往HarmonyOS 开发者中心的云函数服务页面，手动删除之前已部署的同名云函数/云对象，然后重新在DevEco Studio执行部署操作。

## 部署云工程失败，提示"Remote host terminated the handshake"

**问题现象**

部署云工程失败，错误信息中提示"Remote host terminated the handshake"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/uBRLPdqEQHuGgp_QAs8CGQ/zh-cn_image_0000002279650126.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=91960D00C91432A046296B3FF7224410A440D1375A8B5B762404069CEA1C27CB)

**解决措施**

出现此错误，是因为网络连接SSL/TLS握手失败。建议检查[DevEco Studio Proxy代理配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section10369436568)或本地网络防火墙/安全配置。

## 在云函数中调用云函数失败，提示"mismatched authType"

**问题现象**

在云函数中调用云函数失败，错误信息中提示"mismatched authType"。

**解决措施**

出现此错误，是因为被调用的云函数的HTTP触发器的认证类型须配置为云侧网关认证，即"authType"字段须配置为"cloudgw-client"。修改被调用云函数的"function-config.json"文件中的"authType"字段值，然后重新部署被调用的云函数即可。

## 端云一体化开发工程同步失败，失败步骤为npm install failed

**问题现象**

端云一体化开发工程同步失败，失败步骤是npm install failed。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/5QKK183VRLuAtxwvXTREFw/zh-cn_image_0000002279546734.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DD1730CCA4C4BED5D8B7B2DB1B6ACBE8CE5E0A8C89936A4347FC5EAA171B510)

**解决措施**

出现此错误，是因为端云一体化开发的云侧工程是通过npm管理依赖，同步时需要通过npm去下载对应依赖。请参考[配置NPM代理](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section197296441787)检查npm代理和网络情况。

## 使用云存储上传文件失败，提示"404:Product does not exist"

**问题现象**

使用云存储上传文件失败，HiLog提示"404:Product does not exist"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/lnqOJQwSRuaq0-_o-njUFQ/zh-cn_image_0000002214704601.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEE110265EA40C67E2E87562421E486F340EDB1828CAD49A7595EF83F6BE9776)

**解决措施**

云存储服务端返回的错误，出现此错误是因为云存储服务未开通。请在顶部菜单栏选择"Tools > CloudDev"，进入CloudDev云开发管理面板，点击"Cloud Storage"服务下的"Go to console"快捷进入HarmonyOS 开发者中心服务菜单进行手动开通。

## 使用云存储上传文件失败，app日志提示""state":65"，upload进程日志提示"403 Forbidden"

**问题现象**

使用云存储上传文件失败，出现如下错误提示：

* app日志提示""state":65" ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/o9vAB9FOSh6UNwuxOIXwTA/zh-cn_image_0000002179498352.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=A581A2BEE9BEFE562085E22A980EA806DA627200A22630B5510A95F938520B27)

* upload进程的日志提示"403 Forbidden"（通过设置"No filters"模式、过滤"C01C50"关键字查找） ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/ZBTUbxHwSDOuT71xjkZK_Q/zh-cn_image_0000002214858989.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=74B8A75A3F516A311D3143195F05789E86C1FC02BAAA7BDCC925478786800863)

**解决措施**

出现此问题，可按照如下步骤排查和解决：

* 请确认应用的签名方式正确。当前支持[关联注册应用进行自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto#section6333421192714)和[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)两种方式。
* [将云存储的安全策略配置为始终可读写](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-emptyability#li1693311281068)
* 参考[AuthProvider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/cloudfoundation-cloudcommon#authprovider)获取用户凭据

