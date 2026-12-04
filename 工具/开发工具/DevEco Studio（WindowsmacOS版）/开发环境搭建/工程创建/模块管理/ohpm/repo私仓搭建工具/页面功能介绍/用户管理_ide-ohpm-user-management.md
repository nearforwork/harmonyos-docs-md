# 用户管理

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/aGHej-ztR-WvCM-q8eZEcw/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=40270FD1B1C36F21BFBDE8A413B36CA88E1BA508F40D7C34AA398DE71393908A "点击放大")

1. 点击"新增"按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/b8bpIK88Sq2FAxcJdluk5Q/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A511DE82AC8EFE328FF0450F94E4DA5A8576DF767C478D15DA678FC9DDC0E10 "点击放大")

2. ohpm-repo从6.0.1版本开始，新增"编辑用户信息"按钮。 点击"编辑用户信息"按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/65kA9at4T-G8UfvLrX5J2A/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=36AE93804098D2448218C64696B4D27B07806703638AC8E4C7000B86639A7B1B "点击放大")

3. 点击"编辑类型"按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/eS2YKLUiQXuS8WoS3GSVSA/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D6BFC2B7E29AD0506FBF2D6E504D33CA93AC86768DD61A21E724E396480BCE8 "点击放大")

4. 点击"重置密码"按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定** 按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Gybh9yEbTX-895P7THkTRQ/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=32DFA47FAB34EDB7B3C406D9592096385F77318435A0A5A081B85F7E6FDD611B "点击放大")

5. 点击"删除"按钮，弹出删除提示，如果确定删除，需要点击按钮"是"，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/29tqXl6aT0WFHpIYx06cMg/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2A022CAC37CFED8E08AAC984BFD251DA7E9CCFDC0062F8607914844E03607CB "点击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/RpBigjllQQme-x6ryro_wg/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=115115FCA123DF49F4568115832C945C2DE542441CC73C32C981490056FD601D "点击放大")

6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/3_Bh-uvHSA-5_t7S2mg7wg/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA21B8A98DA8910A6FB1CE0C043001EF1C91ED636B6B4DD70B8933D2CF5617BD "点击放大")

