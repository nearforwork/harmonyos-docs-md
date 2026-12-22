# ArkTS/TS代码检查工具（codelinter）

codelinter同时支持使用命令行执行代码检查与修复，可将codelinter工具集成到门禁或持续集成环境中。

codelinter命令行格式为：

```bash
codelinter [options] [dir] 
```

options：可选配置，请参考[表1](#table25697717185)。

dir：待检查的工程根目录；为可选参数，如不指定，默认为当前上下文目录。

|指令|说明|
|:---------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|--config/-c *<filepath>*|指定执行codelinter检查的规则配置文件，*<filepath>*指定执行检查的规则配置文件位置。|
|--fix|设置codelinter检查同时执行QuickFix。|
|--format/-f|设置检查结果的输出格式。目前支持default/json/xml/html四种格式；不指定时，默认是default格式（文本格式）。|
|--output/-o *<filepath>*|指定检查结果保存位置，且命令行窗口不展示检查结果。*<filepath>*指定存放代码检查结果的文件路径，支持使用相对/绝对路径。不使用--output指令时，检查结果默认会显示在命令行窗口中。|
|--version/-v|查看codelinter版本。|
|--product/-p *<productName>*|指定当前生效的product。 <productName> 为生效的product名称。|
|--incremental/-i|对Git工程中的增量文件（包含新增/修改/重命名的文件）执行codelinter检查。|
|--language/-l <language>|设置codelinter语言为cn或en。默认为en。|
|--help/-h|查询codelinter命令行帮助。|
|--exit-on/-e <levels>|指定哪些告警级别需要返回非零退出码，告警级别包括：error、warn和suggestion。若需要指定多个告警级别，级别间需要用英文逗号分开。 退出码的计算方式为：用一个3位的二进制数从高到低分别表示error、warn、suggestion告警级别。若在命令行中配置告警级别，并且代码检查结果中也包含该告警级别，则该二进制值为1，否则均为0。将二进制数转换为十进制数，则是退出码。 例如： * 命令配置为--exit-on error，代码检查结果包括error、warn、suggestion三类告警，则退出码的二进制数为100，十进制数为4。 * 命令配置为--exit-on error，代码检查结果包括warn、suggestion两类告警，则退出码的二进制数为000，十进制数为0。|
[**表1**codelinter命令行配置]

1. 进行codelinter代码检查与修复。若您的工程存在多个product，请使用--product/-p指令，指定生效的product和执行检查的工程根目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/vm47fZGxRSitd1tDnZr6XQ/zh-cn_image_0000002810592054.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=66B3B498FE5295CD1759744877B75314E94E2F21F868D8B68987C7BE5FF0DAD5)
   * 在工程根目录下使用命令行工具：
     1. 直接执行**codelinter** 指令。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```bash
        codelinter // 进行codelinter检查
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/oVeKFXHmSFyTxJZISCgWGQ/zh-cn_image_0000002838711979.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=C99022D7DBB54987E0DCB404DFC7C3A5AD139C1D9DF9A83BD11EE6A2657A2873 "单击放大")
     2. 执行如下命令，指定codelinter检查所使用的code-linter.json5规则配置文件，并进行代码检查。

        ```bash
        codelinter -c filepath // 指定执行检查的规则配置文件位置
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/ZqZYY5B1RhG_NZAp_EyBgg/zh-cn_image_0000002838711983.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=26D7CF949BA91CB4EE64416C9EDDA88F9B43E9646708FFFDB73820E1E13CE560 "单击放大")
     3. 执行如下命令，对指定工程将根据指定的规则配置文件执行codelinter检查，并对部分支持修复的告警信息进行自动修复。

        ```bash
        codelinter -c filepath --fix // 对工程中的告警进行修复
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/P_kDamS8Ts2jysaypxLkwA/zh-cn_image_0000002810592050.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF6C8AB578FDA7BDCFC1DA572611132F1C5858F8078CDA9553CE45F0E9F886E)
   * 在非工程根目录下使用命令行工具：
     1. 执行如下命令，指定需要进行检查的工程目录或文件路径。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```bash
        codelinter dir [filepath] [dir1] // 指定执行检查的工程目录或文件路径。支持同时配置多个文件/文件夹路径。 filepath为待检查的文件所在位置，dir、dir1指定待检查的工程目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/xV40RmjASqGPYOUXsngf1g/zh-cn_image_0000002838711981.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=581F3E522F27672585C03BB67D29F27CE61F5453C5D85F3F041168EF9446F4B4 "单击放大")
     2. 在指定的工程目录下，根据指定的codelinter规则配置文件进行代码检查。

        ```bash
        codelinter -c filepath dir // filepath为指定的规则配置文件所在位置，dir指定执行检查的工程根目录
        ```

     3. 执行如下命令，对指定工程重新执行codelinter检查，并对部分支持修复的告警进行自动修复。

        ```bash
        codelinter -c filepath dir --fix // 对指定工程中的告警进行修复。支持配置同时多个工程路径
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/0RK-mT2vRiCmaQbP6ud0uA/zh-cn_image_0000002810592052.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E9F848AFAAB99E58BFA2E1A62E62F548740422C7052DD179C45EE3E4731A61E "单击放大")

2. 如需指定检查结果输出格式（以json格式为例），执行如下指令。检查结果将在命令行窗口展示。

   ```bash
   codelinter [dir] -f json  //[dir]为待检查的工程根目录             
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/T2dHbCT-QXeKXSCh3F0KQg/zh-cn_image_0000002810592048.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B6E23203760A9F5BA3B3FA8357C52C3A034B592677CD0D1B1790C43C1912B23)

3. 执行如下指令，指定代码检查输出格式及结果保存位置。此时将不在命令行窗口中打印检查结果，可在指定的文件存放路径下查看。

   ```bash
   codelinter [dir] -f json -o filepath2     // [dir]为待检查的工程根目录，filepath2为指定存放代码检查结果的文件路径           
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zXyGWOAyTfuxnDrYgORiwA/zh-cn_image_0000002838711985.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1F4924E778CBA47B31F476EBCC5A3C54DFCD497E4C8115AB3C365FBE85F4E08)

