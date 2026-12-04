# C/C++项目三方so库未打包入HAP问题排查

**Q：C/C++项目依赖三方so时，在打包生成HAP后，发现三方so未打包到HAP中，如何解决？**

**A**：当前DevEco Studio对C/C++项目中第三方so文件的寻址方式存在限制。如果第三方so文件未打包到HAP中，请尝试修改so文件的引入方式。

1. 定义一个别名，例如jsbind_shared_lib_tracing，代表将要引入的三方so。
2. 使用SHARED IMPORT将三方so动态引入。
3. 使用IMPORTED_LOCATION定义引入的so文件位置。
4. 将定义的三方so声明给目标。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/JoHf8ndbQTGlnHJzJmrYiA/zh-cn_image_0000002794546783.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC44B553B0A9CDAE343857ECEB8AE0EBF993C12B6343DBF301FAD498D84ADA1 "点击放大")

5. 再次打包生成HAP，确认三方so已打包到HAP中。

