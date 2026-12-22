# 代码检查工具（codelinter）

codelinter同时支持使用命令行执行代码检查与修复，可将codelinter工具集成到门禁或持续集成环境中。

执行命令前，需要先[配置环境变量](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-commandline-get#section14891106103319)。

codelinter命令行格式为：

```screen
codelinter [options] [dir] 
```

options：可选配置，请参考[codelinter命令行配置](#table25697717185)。

dir：待检查的工程根目录；为可选参数，如不指定，默认为当前上下文目录。

|指令|说明|
|:---------------------------|:------------------------------------------------------------------------------------------------------------|
|--config/-c *<configPath>*|指定执行codelinter检查的规则配置文件，*<configPath>*指定执行检查的规则配置文件位置。|
|--fix|设置codelinter检查同时执行QuickFix。|
|--format/-f <outputFormat>|设置检查结果的输出格式。<outputFormat>：必须参数，指定输出格式，支持值：default（文本，默认）、json、xml、html。|
|--output/-o *<reportFile>*|指定检查结果保存位置，且命令行窗口不展示检查结果。*<reportFile>*指定存放代码检查结果的文件路径，支持使用相对/绝对路径。不使用--output指令时，检查结果默认会保存在命令行工具的result文件夹下。|
|--version/-v|查看codelinter版本。|
|--product/-p *<productName>*|当项目中存在多个product时，使用-p指定当前生效的product。 <productName> 为生效的product名称。|
|--help/-h|查询codelinter命令行帮助。|
[**表1**codelinter命令行配置]

1. 进行codelinter代码检查与修复。若您的工程存在多个product，请使用--product/-p指令，指定生效的product和执行检查的工程根目录。
   * 在工程根目录下使用命令行工具：
     1. 直接执行**codelinter** 指令。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```screen
        codelinter // 进行codelinter检查
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/mfE_gxldSoK3qyC38aXvJw/zh-cn_image_0000002810166990.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3FE1DE98E549342A628ED52817A1C791B85647DE962E240347B5FE300B09241 "单击放大")
     2. 执行如下命令，指定codelinter检查所使用的code-linter.json5规则配置文件，并进行代码检查。

        ```screen
        codelinter -c filepath // 指定执行检查的规则配置文件位置
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/CoDIAn9mTpO2bo5cr03_TQ/zh-cn_image_0000002810326974.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AFA7809DF229E3C51081D945D205341569113018051525C83FBD07C1001C58B "单击放大")
     3. 执行如下命令，对指定工程将根据指定的规则配置文件执行codelinter检查，并对部分支持修复的告警信息进行自动修复。

        ```screen
        codelinter -c filepath --fix // 对工程中的告警进行修复
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/hqOR2x8qSGu9On0RavjEGA/zh-cn_image_0000002838366907.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=F69A1A8110E94496B51F8094C5FC3F26DB1CF443C7375D98F062C2BF363F7E83 "单击放大")
   * 在非工程根目录下使用命令行工具：
     1. 执行如下命令，指定需要进行检查的工程目录或文件路径。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```screen
        codelinter dir [filepath] [dir1] // 指定执行检查的工程目录或文件路径。支持同时配置多个文件/文件夹路径。 filepath为待检查的文件所在位置，dir、dir1指定待检查的工程目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/yAImS1a6TGCO4l-Wd1vY7g/zh-cn_image_0000002838446917.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=79ACA4DE76F8CA12E96D1EEB16D81CE7801C92F211799FD86D144A4DD9D9800C "单击放大")
     2. 在指定的工程目录下，根据指定的codelinter规则配置文件进行代码检查。

        ```screen
        codelinter -c filepath dir // filepath为指定的规则配置文件所在位置，dir指定执行检查的工程根目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/aooBIjy2QrKDSORdqEOw4w/zh-cn_image_0000002810166988.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7FD65106BFA97199E8701E8DF490DE04280D2288B34BF67475AA91B02DC9FC "单击放大")
     3. 执行如下命令，对指定工程重新执行codelinter检查，并对部分支持修复的告警进行自动修复。

        ```screen
        codelinter -c filepath dir --fix // 对指定工程中的告警进行修复。支持配置同时多个工程路径
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/V79C74F2S0WdkG2zuqKMOA/zh-cn_image_0000002810326976.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A5EBDC90CFE1D6639F945581DD787DB2187FFA21C303FA7F4B0B4D095403778 "单击放大")
2. 如需指定检查结果输出格式（以json格式为例），执行如下指令。检查结果将在命令行窗口展示。

   ```screen
   codelinter [dir] -f json  //[dir]为待检查的工程根目录             
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/K240x-O_RjO2J33yEaeVOw/zh-cn_image_0000002810166986.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=83044F664D77A1CF79C6AAD9EB65104A8748A5C14AD48E6AE3C5FAFB954CA33E "单击放大")
3. 执行如下指令，指定代码检查输出格式及结果保存位置。检查结果不在命令行窗口打印，可在指定的文件存放路径下查看。

   ```screen
   codelinter [dir] -f json -o filepath2     // [dir]为待检查的工程根目录，filepath2为指定存放代码检查结果的文件路径           
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/KNNzbEGLTsiyCM9_r_F4rg/zh-cn_image_0000002810326972.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=073ADD821F5974C4D7C75618B011913335E4A2FF49B1A50A70BFFDC5C6423B12 "单击放大")

