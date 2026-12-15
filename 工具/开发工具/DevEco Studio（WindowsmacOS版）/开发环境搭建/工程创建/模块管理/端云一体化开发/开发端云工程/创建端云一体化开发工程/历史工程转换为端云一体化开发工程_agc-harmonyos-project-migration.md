# 历史工程转换为端云一体化开发工程

如您此前已经创建了非端云一体化开发工程，希望直接转换为端云一体化开发工程，可执行如下操作：

1. [创建一个端云一体化开发工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-devproject)，其中工程的类型（HarmonyOS应用或元服务）必须与您历史工程类型一致，同时Bundle name必须指定为您历史工程的Bundle name。在创建端云一体化开发工程过程中，该Bundle name会关联到HarmonyOS 开发者中心应用、项目等云端资源。
2. 打开创建的端云一体化开发工程，右击端开发工程"Application"，选择"Open In > Explorer"，打开工程文件所在的目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/RPoyTc1yS0-orWMzrcIvpA/zh-cn_image_0000002214858725.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAD39E9B40E08292D03CB6218B5CF9391B608C507A7BE803250DF02035D9F4ED)

3. 删除端云一体化开发工程的端侧工程目录"Application"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sGKPECqTRxWZcJQB7wYuxg/zh-cn_image_0000002277950390.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=947AD2122251696B7402BBE6A3E76368B962A386BF4AABC1DFD6CB5E601E0866)
4. 将历史工程目录（如"MyApplication30"）拷贝至[步骤3](#li104559101267)的端云一体化开发工程目录下，并改名为"Application"。
5. 重新打开端云一体化开发工程，可发现历史工程的端侧代码已迁移至端云一体化开发工程。

