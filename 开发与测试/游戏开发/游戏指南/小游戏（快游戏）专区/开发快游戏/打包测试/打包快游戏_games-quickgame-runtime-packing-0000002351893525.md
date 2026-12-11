# 打包快游戏

## Cocos Creator

菜单选择"项目 > 构建发布"，在"构建发布"窗口填写发布信息后点击"构建"即可在快游戏项目的\build\huawei\dist路径下生成RPK文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/Bv_lHpGHS3Wbe-L4N0qyVA/zh-cn_image_0000002399804005.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F452F1C3784DB29EEF2ABE35AEDCD783A57373BEA95388DF421099D68EB51C7)

## 低版本LayaAir

> 说明
>
> 若LayaAir引擎在**2.8.0及以上版本** ，请参考[华为快游戏接入与发布调试指南](https://ldc2.layabox.com/doc/?language=zh&nav=zh-ts-5-9-1)打包快游戏。

若LayaAir引擎**低于2.8.0版本** ，打包快游戏步骤如下：

1. 下载[laya_project_demo.zip](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20261029101812.94888304803662786460934959657912:50001231000000:2800:BFC76E24FB7CAE0C83650F53EA9DD678B2962478CB26ECDB01B2719D250722EF.zip?needInitFileName=true)，提供如下两种打包成RPK文件的方式： 注意
   >
   > 若未安装node.js，或node.js的安装版本小于6，请前往[NodeJS官网](https://nodejs.org/en/)下载安装。
   * **方法一：node 命令方式** 。在命令行窗口输入如下命令：

     ```screen
     // node {签名工具路径} {签名目录} {目标目录} {包名} {私钥} {证书}
     node .\signtool\package\index.js .\web .\dist com.demo .\release\private.pem .\release\certificate.pem
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/xzByfd5CSwOcRUlhrUcQEg/zh-cn_image_0000002399684101.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D1AB1609716B1CC1DBF0EBCD1436FBD575BE5BE0A99B0FBB5FAB7A2DFB332B5)
   * **方法二：buildrpk.bat脚本** ：
     1. 将生成的签名文件复制到laya发布后的**release**目录下。
     2. 将laya_project_demo中的**buildrpk.bat** 脚本和**signtool** 文件夹复制到laya发布后的**release**目录下。
     3. 双击运行**buildrpk.bat** ，将在dist目录下生成RPK包。

## 低版本Egret

> 说明
>
> 若EgretLauncher版本大于等于1.2.1且引擎版本大于等于5.3.9 ，打包快游戏请参考打包指南。

1. 下载[egret_project_demo.zip](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20261029101812.85538549917926660385319581352656:50001231000000:2800:D993DA1AE6A292E20B228F6804B6DCCEC96327E8D42EC4C761110E6A7898FBCB.zip?needInitFileName=true)，提供如下两种打包成RPK文件的方式： 注意
   >
   > 若未安装node.js，或node.js的安装版本小于6，请前往[NodeJS官网](https://nodejs.org/en/)下载安装。
   * **方式一：node命令方式** 。在命令行窗口输入如下命令，其中signtool目录的内容可以从 egret_project_demo 中获取。

     ```screen
     // node {签名工具路径} {签名目录} {目标目录} {包名} {私钥} {证书}
     node .\signtool\package\index.js .\build .\dist com.demo .\release\private.pem .\release\certificate.pem
     ```

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/_gM-2QdZTyeVqsr0memygw/zh-cn_image_0000002399804013.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=899C5BA14C621349B05608F91204A5487B6F3CB3483E34CF7675FAAC01EE3271)
   * **方式二：buildrpk.bat脚本：**
     1. 将本地egret_project_demo中bin-release\web路径下的**release文件夹** 、**signtool文件夹** 、**buildrpk.bat** **脚本** 复制到Egret当前项目的bin-release\web路径下，与build目录同级别。 说明
        >
        > 复制到当前项目中的release文件夹、signtool文件夹、buildrpk.bat脚本需与在egret_project_demo中的存储路径保持一致。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/x66MwfyHQxqAAI12LqIUmQ/zh-cn_image_0000002366004304.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9CC9D1A07B758CCE153D93D877AC86D30A3FE9E39C5735AA2117975563C865C)
     2. 双击运行**buildrpk.bat** ，将在**dist**目录下生成RPK文件。

## 相关链接

### FAQ

[快游戏加载资源场景，运行时卡屏报错](https://developer.huawei.com/consumer/cn/doc/games-guides/games-quickgame-faq-others-0000002425293774#section397430191311)

