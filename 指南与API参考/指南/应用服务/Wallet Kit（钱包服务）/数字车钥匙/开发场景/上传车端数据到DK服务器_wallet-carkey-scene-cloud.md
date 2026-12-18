# 上传车端数据到DK服务器

车端可通过钱包提供的通道上传自定义数据，用于获取DK服务器存储的钥匙状态、权限信息等云端数据，钱包作为中间桥梁透传交互数据，提供完整的业务闭环渠道。

## 交互流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/WgdPr_R8QmiHVtnqSbAtjg/zh-cn_image_0000002810525200.png?HW-CC-KV=V1&HW-CC-Date=20261217T121135Z&HW-CC-Expire=31536000000&HW-CC-Sign=9231A92C3125D8A1DA22D6D00238A6AADF4CCD5CE3E9F44D4D2CC9F96DAFA9D8)

## 典型场景

当车辆的车钥匙**首次** 开通且完成认证之后，车端需要上传数据给DK服务器，DK服务器处理之后返回结果给车端。可参考[上传车端数据到DK服务器](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-carkey#上传车端数据到dk服务器)进行适配。

