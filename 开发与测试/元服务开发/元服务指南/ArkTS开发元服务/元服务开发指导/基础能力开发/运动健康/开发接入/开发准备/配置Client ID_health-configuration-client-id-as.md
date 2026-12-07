# 配置Client ID

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入"开发者管理 > ID、证书和Profile > APP ID > 项目管理"，获取客户端ID中的"Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/5mCDWOEyTAq4VvEcYwgaeg/zh-cn_image_0000002829710277.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=88AEDD80C432264E1D3979153A66F8720EFC4BF64E5CA12B7EF0773DCDE4B78B)
2. 在工程中entry模块的module.json5文件中，新增metadata，配置name为client_id，value为上一步获取的Client ID的值，如下所示：

   ```json
   "module": {
     "name": "xxxx",
     "type": "entry",
     "description": "xxxx",
     "mainElement": "xxxx",
     "deviceTypes": [],
     "pages": "xxxx",
     "abilities": [],
     "metadata": [
       {
         "name": "client_id",
         "value": "xxxxxx"
       }
     ]
   }
   ```

