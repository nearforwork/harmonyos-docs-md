# 历史工程转换为端云一体化开发工程

如您此前已经创建了非端云一体化开发工程，希望直接转换为端云一体化开发工程，可执行如下操作：

1. [创建一个端云一体化开发工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-devproject)，其中工程的类型（HarmonyOS应用或元服务）必须与您历史工程类型一致，同时Bundle name必须指定为您历史工程的Bundle name。在创建端云一体化开发工程过程中，该Bundle name会关联到HarmonyOS 开发者中心应用、项目等云端资源。
2. 打开创建的端云一体化开发工程，右击端开发工程"Application"，选择"Open In > Explorer"，打开工程文件所在的目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/NkGjlGyhRqGZdn3xyi2lxQ/zh-cn_image_0000002214858725.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E961D725AB3DA5F6AB3C92D8EAF76824300DDDC402FDA8D759BD47C5BB2460B)

3. 删除端云一体化开发工程的端侧工程目录"Application"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/N_di-6piSYyNHzQqLmP_ig/zh-cn_image_0000002277950390.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C925115ADB416E2AC9836727ED7C9FE58E3A9034BE7F7EB8C736D9A3AD1A835)
4. 将历史工程目录（如"MyApplication30"）拷贝至[步骤3](#li104559101267)的端云一体化开发工程目录下，并改名为"Application"。
5. 重新打开端云一体化开发工程，可发现历史工程的端侧代码已迁移至端云一体化开发工程。

