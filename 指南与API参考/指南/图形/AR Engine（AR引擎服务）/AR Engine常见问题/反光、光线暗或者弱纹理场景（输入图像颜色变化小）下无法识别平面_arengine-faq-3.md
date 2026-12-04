# 反光、光线暗或者弱纹理场景（输入图像颜色变化小）下无法识别平面

## 现象描述

使用环境跟踪能力时，如果输入图像中有反光、光线暗、有弱纹理（输入图像颜色变化小），识别到的点云数量会变少甚至没有，出平面时间也会变长或无法生成平面。

1. 反光：镜面，光滑的大理石地板等

   **图1** 镜面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/3D3LgcBLTPWn9Fo-5ve_xg/zh-cn_image_0000002797992414.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=655B1C4107B675C789F27718FDAF0B7177A5E4228C9BCE2CAB5FECE70F0C5C41)
2. 光线暗：夜晚的路面或摄像头遮挡等。

   **图2** 夜晚的路面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/7eSkXjt4S66dqU29KKY-VQ/zh-cn_image_0000002826632281.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD491637DCF93F0E21717D85D8E46CE2CB169E19B30B2DF818A7B8518FD9F4B)
3. 弱纹理：如单色柜子、单色桌面和墙面等。

   **图3** 墙面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Yx8y8HLNQSG9p0Dsx61BXA/zh-cn_image_0000002826512341.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=96431959E52A859F47BB1F078D9B883B214B2365159A0A3B34E70875638B88D3)

   **图4** 纯色的桌面

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/w2kMGsd5Rhyxs7F75zj5JQ/zh-cn_image_0000002798152344.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072726Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF07476EA5B0D86DCC38C0B08076698107AA546B8FBE695B5AD3F810BE54A2A)

## 可能原因

AR Engine通过输入的图像数据进行平面上特征点的计算，如果输入图像数据中存在反光、光线暗和弱纹理，AR Engine计算后只能得到很少的点，而平面根据识别到的点云生成，因此会导致平面出现缓慢或无法出现的现象。

## 处理步骤

建议应用在持续无法获取点云或平面数据时，提示用户移动相机，避免画面中持续出现反光、光线暗或弱纹理。

