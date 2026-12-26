# 如何解决证书链不完整？

如果开发者提供的证书在IAP服务内置信任库中查询不到，则该证书不被IAP信任，需要构造完整的信任链以被IAP信任。

此处以Chrome浏览器最新版本（一般是支持自动验证证书链）为工具，以华为的证书为例，手工构造完整的证书链步骤如下：
> 说明
>
> 开发者也可以选择其他证书链工具构造完整的证书链。

1. 查看服务器证书。

   访问[华为开发者网站](https://developer.huawei.com/consumer/cn/)，依次点击"查看网站信息 > 显示连接详情 > 显示证书 > 详细信息"，可查看证书状况，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/A95UqZLjSy-Nz56_8vzHcw/zh-cn_image_0000002815579052.png?HW-CC-KV=V1&HW-CC-Date=20261225T101709Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE297E157F890849E20A1CAD21C4C07ECB6FB7CF201ABF9DE336A066127094F4)
2. 导出服务器证书链至文件中。

   依次点击"服务器证书 > 导出 > Base64 编码 ASCII，证书链（*.pem;*.crt） > 保存"，如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/sg68L5ChQw2xSQ-f6-RtAA/zh-cn_image_0000002843858795.png?HW-CC-KV=V1&HW-CC-Date=20261225T101709Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C8A3E09924C4245C8DCC18E93C43F515CF7A7FD71CA58BA6C189B3CF7FB4B40)
3. 导出的证书链文件，使用文本编辑器打开.crt文件，可以看到与下图格式相似的PEM格式的证书内容，从上到下依次为"服务器证书 > 中间证书 > 根证书"，将已经拼接好的证书链返回给IAP服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/dLcZp7ZPS9KrxoumPZsXMA/zh-cn_image_0000002843778815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101709Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F53574DDCF3AECEF2A402E5A23FCF4B26F62EC269FF82839D3EE4EBBF72961C)

