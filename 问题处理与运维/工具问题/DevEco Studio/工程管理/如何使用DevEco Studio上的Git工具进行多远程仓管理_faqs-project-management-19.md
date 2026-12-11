# 如何使用DevEco Studio上的Git工具进行多远程仓管理

添加新的远程仓库：

1. 右击Remote以调出菜单。
2. 点击Manage Remotes，打开Git Remotes窗口。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/jnc7k9L_TrmGVuMm88Qh2A/zh-cn_image_0000002624478434.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9D8905EEFA17A47094F800033CB102D2BD8CF32DB622E45755249A3911B6292)

3. 点击添加按钮。
4. 输入远程仓名称和URL，远程仓名称可自由命名。
5. 点击Define Remote窗口的OK按钮，在新弹出的窗口中输入域账号和密码。
6. 点击Git Remotes窗口的确定按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/3sbkwSE4SMOLxZnUFdmFbA/zh-cn_image_0000002654797801.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=70DFF1BCB975C3FEFDE149F7CC27583F3E7332B2F9EF77DC93E31E696BDB370C "点击放大")

7. 点击拉取远程记录，新添加的远程仓库将在Remote子菜单中显示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/bnUZGL9BTI-D4o5KGUNVGA/zh-cn_image_0000002624638342.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=359334AF2FDB3157DE96326FF4B058F250FF323328CB2DB39A26F3079F80F630)

Push提交：

Push提交和Push提交到远程仓库的过程相似。如需切换远程仓库，可单击下图中标记1的分支名；标记3表示以PR方式提交。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/cnfgdRicRAOTNk_T8pqRIQ/zh-cn_image_0000002654837747.png?HW-CC-KV=V1&HW-CC-Date=20261211T092742Z&HW-CC-Expire=31536000000&HW-CC-Sign=F501871551D775E312FA4A8EC7951FC58D9EC735FEB96A366C661BF4F2DCF26E "点击放大")

切换默认关联的远程仓库：

可以使用以下命令进行切换。

```screen
git branch hmos_dev_20230907 --set-upstream-to=codehub_origin/hmos_dev_20230907
```

