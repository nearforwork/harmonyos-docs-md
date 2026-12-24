# 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/oWEJpS9XTR6qNJh9pQMslg/zh-cn_image_0000002840745563.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A6CD28F682FCBD18EBDD5C791FAD3927308C2BAFDDBCEAD0B5257892C048E79)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xpgPJ6MzQVKGnHoy9YufLQ/zh-cn_image_0000002840625575.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=292215240C34982A6A4D30F7AE9985E0E1864D24C8BDFB4A37BC57315E76D40D)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/1UvIuPvjRVmeEleyC2lHnQ/zh-cn_image_0000002812585718.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BE7FC572DA7441622B70F275654136036171A45E835653714E01B784C37D4E3)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/5fnEw1_uR5C-PXqdPXfizQ/zh-cn_image_0000002812745722.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083049Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E654ED973D7F2AFEE0C5349537119A577449501D68458DDB773EF0256B53EC2)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。

