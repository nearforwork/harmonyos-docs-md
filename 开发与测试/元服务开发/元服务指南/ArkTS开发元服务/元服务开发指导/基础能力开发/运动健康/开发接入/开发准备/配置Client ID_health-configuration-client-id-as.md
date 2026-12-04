# 配置Client ID

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/101653523124949886)平台，进入"开发者管理 > ID、证书和Profile > APP ID > 项目管理"，获取客户端ID中的"Client ID"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/21NqDsJuSH6zTCybry5Dzg/zh-cn_image_0000002825418345.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB84B5232E25B593ECDA8C9A2398FD8E88A35905D4EB2DF5E7B3D7108D26759)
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

