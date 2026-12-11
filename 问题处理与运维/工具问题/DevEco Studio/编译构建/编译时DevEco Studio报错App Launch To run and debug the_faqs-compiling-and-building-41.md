# 编译时DevEco Studio报错App Launch: To run and debug the Harmony device, configure the HarmonyOS runtime

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/dIKuH-4iSpqWEHX0_XW0Ow/zh-cn_image_0000002624478510.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=866B748CE3C6A5C20847B4A19A289653B9D5CB6703237BE809B16246A4ECC167)

**解决措施**

修改build-profile.json5文件，登录个人华为账号，然后重新签名。

1. 将根目录下的build-profile.json5文件里的 "runtimeOS": "OpenHarmony" 改成 "runtimeOS": "HarmonyOS"；
2. 点击 File > Project Structure > Signing Configs 进行签名配置；
3. 勾选"Support HarmonyOS（支持HarmonyOS）"和"Automatically generate signature（自动签名）"；
4. 点击"Sign In"按钮；
5. 登录华为账号，按提示在弹出的登录页面输入手机号并使用验证码登录。

