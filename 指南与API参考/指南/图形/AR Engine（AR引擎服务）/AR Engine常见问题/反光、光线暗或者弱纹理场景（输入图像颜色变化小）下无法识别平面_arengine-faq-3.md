# 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/ys-OLL42TwaPF0QIimc5KA/zh-cn_image_0000002838484501.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCDACE5E477BC04F41867226FCA3FDD70638B84027BCD732D855ADA55ABEE682)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/fHktlrHrSFuC_2wYcvKuKA/zh-cn_image_0000002810364574.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=660562B4CF13BF4767B86497DD112DC7072904A6D2E51246690DC73ECFFDBDC6)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/E5_ijgncScmsSkuIuF-BmA/zh-cn_image_0000002838524471.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=16C0BAF353D6C39C18E89E092522152B5A24B5E6F8A5E3A1C538A0DA1E8AE9E8)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/4DroMP1qRMGkQLsq1-xlbA/zh-cn_image_0000002810524570.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121126Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F17F8D85C4DF4E9A31796AE01EAE2A515DDDA91E805F4AB4B031DC65516DF3E)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。

