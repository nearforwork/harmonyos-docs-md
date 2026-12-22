# 文档生成

DevEco Studio支持通过Generate ArkTSDoc功能，将代码文件中变量、方法、接口、类等需要对外暴露的信息快速生成相应的参考文档。

从DevEco Studio 6.1.0 Beta1版本开始，ArkTSDoc功能支持多模块导出，以及导出时支持设置不需要被导出的目录。
> 说明
>
> * 当前支持对工程或目录下.ets/.ts/.js/.md格式文件生成ArkTSDoc文档。
> * 文件中export的变量、方法、接口、类等将生成相应的ArkTSDoc文档，未export的对象不支持生成。
> * 若选择对工程/目录整体导出ArkTSDoc文档，生成后的ArkTSDoc文档目录和原目录结构一致。

## 生成步骤

1. 在菜单栏选择**Tools >** **Generate ArkTSDoc...**进入ArkTSDoc生成界面。
2. 设置生成ArkTSDoc的范围，可选择整个工程、单个模块或多个模块，某个目录或单个文件进行导出。

   点击**Modules**后的下拉箭头，会弹出所有模块，可以选择单个或多个模块作为导出范围。当模块数量较多时，可以使用检索功能，快速定位模块。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/LIt3OfvmQRKvS8R3Q4WC9A/zh-cn_image_0000002838591925.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1DBC13433698C691C175277A982FCF0119150FEC3B69E0C870769CF32DB5E76)

3. 在导出时，可以在**Command line arguments**设置无需被导出的目录，使用"-e"子命令进行指定，多个目录使用英文";"分隔，使用"./"开头路径代表项目根路径。

   从DevEco Studio 6.1.0 Release版本开始，**Command line arguments**填写时支持Ant风格的路径匹配模式。在Ant风格中，使用'?'匹配单字符、'*'匹配单层目录/文件、'**'匹配任意层目录等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/qsOcMS0cT0asa9mPfdN9DA/zh-cn_image_0000002810432012.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5EDB19F241EC677F80847718316FEECC3B4C42EF432D9E77770F2D66687ECDD)

4. 在**Output directory** 中输入导出ArkTSDoc的存储路径后，点击**Generate**。
5. 若勾选**Open generated documentation in browser**选项，在生成ArkTSDoc后，将自动打开相应页面查看生成的文档。配置完毕后点击Generate，开始扫描并生成ArkTSDoc文档。

   生成的ArkTSDoc左侧文档目录和原工程目录结构一致，右侧可点击跳转到当前文件包含的某个变量、方法、接口或类的文档位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/le8zoVWLTz6LFalsVD7KNQ/zh-cn_image_0000002838591923.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=962ADC118AFF418D30C47B1A0176601BB88F4D48E4FDEBCB6859AD2A46AB9B6C "单击放大")

   若没有勾选**Open generated documentation in browser**选项，在生成ArkTSDoc后，DevEco Studio右下角弹出对应提示框，可以点击Go to Folder跳转到生成的ArkTSDoc文件夹，用浏览器打开文件夹中index.html文件即可查看ArkTSDoc文档。

## 生成效果示例

**注释格式要求：** 当前仅支持"/** */"文档注释格式；支持param等[标准标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arktsdocs-standard-label)和myTag等自定义标签生成相应文档。

```screen
/**
 * Prints "log" logs.
 *
 * @param { string } message - Text to print.
 * @myTag
 * @since 11
 */
```

**代码示例：**

```screen
/**
 * Defines the demo class
 *
 * @since 11
 */
export class Demo {
    /**
     * Prints "log" logs.
     *
     * @param { string } message - Text to print.
     * @myTag
     * @since 11
     */
    static log(message: string): void {
        
    }
}
```

**ArkTSDoc文档生成结果：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/vakXx9HyRr2jgoOlze22YA/zh-cn_image_0000002810432010.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5D5D1B04011C1D492FF2857556493E6ECFC777E8734B603661B8F0C5E66341C "单击放大")

