# 托管代码到实时服务器

代码开发及本地调试完成后，需将代码托管到联机对战的实时服务器上。同时，在实时服务器的运行过程中，您还可以随时在HarmonyOS 开发者中心查看服务器的运行日志。

## 上传代码到实时服务器

1. 在联机对战服务页面，选择"实时服务器 > 托管实时服务器"。
2. 点击"生产环境"对应"操作"列的"上传代码"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/xnbgiNuDS22sSfoPuXvoHg/zh-cn_image_0000002542719627.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=E29CC939486817D0CE4BDD13D3E891C7CB8C2DFEE9F030F36F00BD46A0464CC1)

3. 自定义一个服务名称（长度64的字符串），选择开发语言，点击"选择文件"上传您的index.js文件（最大支持3MB）。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/B2Ayj2TCRgOaDBrr-PgiBw/zh-cn_image_0000002395350841.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D5FA3F49D7ED4393A824CD352CD380ECD543517186E52F15AA23158FE9D956A)

4. 点击"部署"，即可查看到部署结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Sjqh6upfR6q6UVlqxK313A/zh-cn_image_0000002361511036.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A0A03FDACEE8CD0F8C8CDE45030E1FD7F77EAFF78C99384573FFEFB2A349A15)

## 查看运行日志

> 说明
>
> 当前，日志功能需人工开通，可通过联系企业QQ：2851508860 / 2851508868进行申请，您需要向华为运营人员提供项目ID信息。

1. 在联机对战服务页面，选择"实时服务器 > 托管实时服务器"。
2. 点击"生产环境"对应"操作"列的"查看日志"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/UGvcJ35ZSt2sMU8xxvS7gQ/zh-cn_image_0000002542599613.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C2F218992C793984A05468180F17294706142066BD8A5EC026D954212CBCF82)

3. 跳转到相同项目下的"云监控 > 日志服务"页面，在下拉选项中选择"云函数"，即可查看日志详情。您还可以通过右上角的时间筛选，查看不同时间段的数据，具体操作请参考[日志服务](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/cloudfunction-0000001432886916)。 说明
   >
   > 实时服务器日志中的message（消息内容）格式为"productId|message"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/XXjixJ1VTIOsgqcdJtfB2w/zh-cn_image_0000002510959664.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=1266F31A87CFFA6D3713836965B94AFC7A63626AE701FF2E2936FEF29262F11A)

