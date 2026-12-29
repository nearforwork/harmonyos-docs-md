# 用户管理

用户管理页面可以新增用户、编辑用户信息、修改用户类型、重置用户密码，删除用户和搜索用户，页面效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/u2hd0XIkT_-IdB774aW0rw/zh-cn_image_0000002793023460.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D9A68F53987DE7529EEE479748F12DD8BA0C9F8A7D05B59F09500734CA65EFD "单击放大")

1. 点击"新增"按钮，弹出新增用户面板，输入用户名（必填）、密码（必填）、邮箱（可选）和手机号（可选），新增用户首次登录将强制重置密码。填完用户信息后点击新增即可添加一个新用户，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/QyENkf3WSOabTHaKAlC4mg/zh-cn_image_0000002793023464.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F85CC2458368EFD6811A93D88FD4E312115E7868886F120FC9CED16265DAFAB2 "单击放大")

2. ohpm-repo从6.0.1版本开始，新增"编辑用户信息"按钮。 点击"编辑用户信息"按钮，再点击邮箱或手机号后的勾选框后，即可编辑用户的邮箱或手机号。点击确认修改用户信息，将出现密码输入框，由于管理员修改其他用户的信息是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/3mfndhKWSB6LIHZmwdii9A/zh-cn_image_0000002792863474.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=40271BE12333E39E94ADE1ADBB31BE5298EEA35866978E7CAB05B67DF96E1FFA "单击放大")

3. 点击"编辑类型"按钮，弹出编辑用户类型面板，在此面板中可以修改用户类型成管理员或用户。点击确认修改用户类型，将出现密码输入框，由于管理员修改其他用户的类型是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/Xbz91USsTYqR1YYlsZk8cw/zh-cn_image_0000002793023468.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=F05105222FAAF47F6B6A5614075D4E23BD75789D6FA570B22BB599A04F5BE79D "单击放大")

4. 点击"重置密码"按钮，弹出重置用户密码面板，在此面板中可以通过点击生成新密码为用户生成随机新密码，并可通过点击复制图标将新密码复制进剪贴板（只有点击**确定** 按钮才会重置密码）。点击确认重置密码，将出现密码输入框，由于管理员对其他用户重置密码是敏感操作，故需要输入当前操作账户的密码进行再次验证，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/XTb3dBpjTV-3Nm7LCHUb4g/zh-cn_image_0000002821823393.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BCDB2F50A6B313AD80711E12F246AC7AB7B45ED1DA7F15938F103D64D10AB6E "单击放大")

5. 点击"删除"按钮，弹出删除提示，如果确定删除，需要点击按钮"是"，将出现密码输入框。由于管理员删除用户属于敏感操作，需要输入当前操作账户的密码进行再次验证，页面效果如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/czkNuQ4gRXGKExUC7NBkyQ/zh-cn_image_0000002792863510.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7114EE1F3D1C9505CF96DC28FEA2FAFC0D38E878B3673A75279F0636815F300 "单击放大")

   当被删除的用户是某个三方包的唯一所有者时，禁止被删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/_NGEiLnVTGmrX5iMm6nUkQ/zh-cn_image_0000002792863480.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AD65BDF3E7D498FB7EC312611B9E182820FD3200A124E3EACC21AA75F1B14C4 "单击放大")

6. 点击搜索框，支持指定用户类型（系统管理员/普通用户）和用户名模糊搜索，搜索页面效果如下图所示（以指定用户类型为系统管理员，用户名为admin为例）： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/_5Rk410ERuOUts_J8kt36A/zh-cn_image_0000002821823401.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C744E1B962E519C40C77CDDE54A797B3E4756DAFE8BA849536B71100F713B24 "单击放大")

