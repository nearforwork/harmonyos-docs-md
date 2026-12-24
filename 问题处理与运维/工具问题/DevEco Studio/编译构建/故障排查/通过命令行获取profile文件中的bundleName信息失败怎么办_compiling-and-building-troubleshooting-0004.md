# 通过命令行获取profile文件中的bundleName信息失败怎么办

## 问题现象

搭建流水线时通过cat命令行查看获取profile文件中的信息为乱码，没办法校验bundleName（包名）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/CR8HdEe9Qn6B2uU99zukXA/zh-cn_image_0000002829616553.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=855EA059866AC4E7FAC32EB3C56346A8F7CDC9E5300798A8C81E80CE08D5BBA0 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/dPs61aUgSOe1sH3AaM_0uQ/zh-cn_image_0000002829616555.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D51152AC1C528E18B5D84DA681EE2CB1C7FFED70F638AA9CEF33739D94CAC63 "单击放大")

## 定位过程

cat命令为Linux查看文件内容的命令，但profile文件不是纯文本信息，使用cat查看会出现乱码。

## 分析结论

无法直接通过查看profile文件获取bundleName。

## 修改建议

通过命令行工具提供的hap-sign-tool.jar 获取profile中的信息保存至变量或者文件中。

签名能够确保文件在传输和安装过程中没有被篡改，在搭建流水线时，可以通过官网提供的命令行工具中的签名工具hap-sign-tool.jar校验包名和工程项目中的包名是否一致，提前发现问题。通过该方法，还可以获得type、developer-id、validity，开发者也可使用同样方法，对这些字段进行校验。

```json
json=$(java -jar hap-sign-tool.jar verify-profile -inFile testDebug.p7b)
key='bundle-name'
value=$(echo $json | awk -v k="$key" 'BEGIN{RS=","; FS=":"} $1 ~ "\""k"\""{gsub(/[{}"]/,"",$2); print $2}')
echo $value
```

然后再通过cat或者awk解析出profile中的bundle-name的值，再与项目文件app.json中的bundleName比较即可。

