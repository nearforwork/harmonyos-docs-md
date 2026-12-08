# 历史工程转换为端云一体化开发工程

如您此前已经创建了非端云一体化开发工程，希望直接转换为端云一体化开发工程，可执行如下操作：

1. [创建一个端云一体化开发工程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-devproject)，其中工程的类型（HarmonyOS应用或元服务）必须与您历史工程类型一致，同时Bundle name必须指定为您历史工程的Bundle name。在创建端云一体化开发工程过程中，该Bundle name会关联到HarmonyOS 开发者中心应用、项目等云端资源。
2. 打开创建的端云一体化开发工程，右击端开发工程"Application"，选择"Open In > Explorer"，打开工程文件所在的目录。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Vhn_VkmfRfiQ7iTou6cvaw/zh-cn_image_0000002214858725.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1AE0EF756E73D92D79595C93062B98E8EB4EED10860B99B960EB3A2A8887863)

3. 删除端云一体化开发工程的端侧工程目录"Application"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/nyRyU783T0qHPOM9qEsCIQ/zh-cn_image_0000002277950390.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB0A95DD001FD18810352A24108ADE4F798EB702D4A46A137237E27C418FF191)
4. 将历史工程目录（如"MyApplication30"）拷贝至[步骤3](#li104559101267)的端云一体化开发工程目录下，并改名为"Application"。
5. 重新打开端云一体化开发工程，可发现历史工程的端侧代码已迁移至端云一体化开发工程。

