# 编译报错"Could not load ${file1} (imported by ${file2}): Maximum call stack size exceeded"

**问题现象**

Stage模板工程编译构建失败，提示 "ERROR: Could not load ${file1} (imported by ${file2}): Maximum call stack size exceeded"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/oThYfAIGT8mddlNkoGAFZg/zh-cn_image_0000002654797835.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=71ED77EC716F57513BFF52B3DB911DBD8CBFF81836489D6A07B31F96D597F3C1)

**解决措施**

问题源于file1位于当前工程外，步骤如下：

1. 在工程中右键选择New > Module...。
2. 选择Static Library模板。
3. 配置build-profile.json中的dependencies添加HAR引用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/JA9r9w5iQN6Rkjfjp50Qbg/zh-cn_image_0000002624638380.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C71EF93DE2D287025492EBC5DFA5CC8874C741A29622FBBEAE52CF4DEF7F474)

