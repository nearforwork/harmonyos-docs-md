# 用户管理

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/Eo2e3V3JQwqkTVLHpGP7vQ/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1EBEB1449E70ECE1EB8E47AEC1A82A7C18A1BBED8D2686C3D0096156CBA0AA1 "单击放大")

1. 点击"新增"按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/xj9vCRTqSaCNBZ-al944bg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB2C2E7BE40E94271C10DA94E543649E5585469B03AB66934069D8872BDF292A "单击放大")

2. ohpm-repo从6.0.1版本开始，新增"编辑用户信息"按钮。 点击"编辑用户信息"按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/p0hXbtiESoenlDdKB3cwBw/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9DFCEA572F88B3DB5F3CF6F183844B10D3F9B5FA8CF81223E0760CF61B630ED "单击放大")

3. 点击"编辑类型"按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/z6AcC8FtRaa88qCBa2t7Fg/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7C617D9F4BF4B2349F9299003B00665E5713B7BFD573C9583C6CF2387982C7E "单击放大")

4. 点击"重置密码"按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定** 按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/VWE3Dke6TH-Xp9jGv8h6vQ/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=6395CD679E243A12CD3CE51214F30B99BB49B39B079EF2C561C68CD8CCAD0969 "单击放大")

5. 点击"删除"按钮，弹出删除提示，如果确定删除，需要点击按钮"是"，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/u1X3qK_iTaGBQegtVQNtvQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=985689EB6A4DF39DB640B05BFFA65111320285F9A14C5F1D7B3B95A9CA80F501 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/aQ76i3XjTEqUCrx8CNLgWQ/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C98685124886509D391E39CDC641760337EC8AD6AE85F251A3BD20CB4D2DC4B3 "单击放大")

6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/QMo9ZBjaR9i84fT6kx20hQ/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=082FCFDF1D9F332384DF8F0E43731856C781789240D86907E4267D29B53048FB "单击放大")

