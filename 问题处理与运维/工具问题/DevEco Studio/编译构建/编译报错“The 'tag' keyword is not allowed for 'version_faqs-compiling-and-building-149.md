# 编译报错"The 'tag' keyword is not allowed for 'version' at 'xxx/oh-package.json5'"

**错误描述**

oh-package.json5文件中的version字段不能包含tag标签。

**可能原因**

使用parameterFile参数化配置版本号时，oh-package.json5文件中的version字段不能包含tag标签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/NhWineJXRqeQct7bOBR50g/zh-cn_image_0000002654797991.png?HW-CC-KV=V1&HW-CC-Date=20261211T092744Z&HW-CC-Expire=31536000000&HW-CC-Sign=010576736B4A955802B777F2526794B46307BE617C8C35F4C66EA42DB329A65D)

**解决措施**

当oh-package.json5文件中的version字段引用parameterFile时，开发者不应使用tag标签。

