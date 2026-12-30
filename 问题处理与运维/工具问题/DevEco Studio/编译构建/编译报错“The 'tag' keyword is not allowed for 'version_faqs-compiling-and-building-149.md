# 编译报错"The 'tag' keyword is not allowed for 'version' at 'xxx/oh-package.json5'"

**错误描述**

oh-package.json5文件中的version字段不能包含tag标签。

**可能原因**

使用parameterFile参数化配置版本号时，oh-package.json5文件中的version字段不能包含tag标签。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/NhWineJXRqeQct7bOBR50g/zh-cn_image_0000002654797991.png?HW-CC-KV=V1&HW-CC-Date=20261230T011924Z&HW-CC-Expire=31536000000&HW-CC-Sign=2959C28748C10F96CE4CB0CB3436338A33C013B4EC1A01E5EA338378F8D298E0)

**解决措施**

当oh-package.json5文件中的version字段引用parameterFile时，开发者不应使用tag标签。

