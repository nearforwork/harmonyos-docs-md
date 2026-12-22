# 用户管理

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/Phj8kXJhSnCWMRohGzRdjg/zh-cn_image_0000002810589912.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BE17724E37CAC4104E3D0B053271152BC8D66BB71B777DEB094EE80E30B7D94 "单击放大")

1. 点击"新增"按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/zM6PAnuLTqOsSSA9CCkcOQ/zh-cn_image_0000002838589819.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=015EA6DF61ADD781FAEECD6E631A057F1E4E3422195EAA2A019A6C7125C6E967 "单击放大")

2. ohpm-repo从6.0.1版本开始，新增"编辑用户信息"按钮。 点击"编辑用户信息"按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/B3OhRFtcSA2iODJ6vtHKVA/zh-cn_image_0000002838709835.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=D84EB7B62928960E2CAB4FEBAE429C3513CF5AB3443341A760812AB7650C0495 "单击放大")

3. 点击"编辑类型"按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/o8o9_DJDQdmdZ3QS83AeaQ/zh-cn_image_0000002838589813.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B910EC399F0C949AF2694CC69E553266F66AC2CD5B9C79B487F8C0EA75C7362 "单击放大")

4. 点击"重置密码"按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定** 按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/MpzQINM_T7mQYJTTXP06jg/zh-cn_image_0000002810589900.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=622E2DF5579E63BB5FFE44F37E6429430B48AA7613D07C28939FD165168F4886 "单击放大")

5. 点击"删除"按钮，弹出删除提示，如果确定删除，需要点击按钮"是"，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/mBUDjgAXRjCorO3KUIjnvA/zh-cn_image_0000002838709829.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=F02107F5E11EB0349AD9B25C9CDCF7CFB82B8EBC88B4590815B42A0E52667A96 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/9ttdeve2SK69YOHssNbvHA/zh-cn_image_0000002810429922.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DADB34D105C8FFBD119381E1890AF0F3A0554E741EAFE251832F586787E8B6E "单击放大")

6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/UY_Rn673Q9KpWDilqzg_9Q/zh-cn_image_0000002810429916.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=799000B03B05C2F9DCEF28E8BAA7CA3B8A9794C9FA680225C5EB8E6DDD83BEA0 "单击放大")

