# Code Linter代码检查

Code Linter针对ArkTS/TS代码进行最佳实践、编程规范方面的检查。开发者可根据扫描结果中告警提示手动修复代码缺陷，或者执行一键式自动修复，在代码开发阶段，确保代码质量。

## 配置代码检查规则

在工程根目录下创建code-linter.json5配置文件，可对于代码检查的范围及对应生效的检查规则进行配置。

其中files和ignore配置项共同确定了代码检查范围，ruleSet和rules配置项共同确定了生效的规则范围。具体配置项功能如下：

**files**：配置待检查的文件名单，如未指定目录，将检查当前被选中的文件或文件夹中所有的.ets文件，例如：["**/*.ets"]。

**ignore**：配置无需检查的文件目录，其指定的目录或文件需使用相对路径格式，相对于code-linter.json5所在工程根目录，例如：build/**/*。

**ruleSet** ：配置检查使用的规则集，规则集支持一次导入多条规则。目前仅支持all和recommended两种规则集，规则详情请参见[Code Linter代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-codelinter-rule)。目前支持的规则集包括：

* 通用规则@typescript-eslint
* 安全规则@security
* 性能规则@performance
* 预览规则@previewer
* 一次开发多端部署规则@cross-device-app-dev
* ArkTS代码风格规则@hw-stylistic 说明
  > * 以上规则集均分为all和recommended两种规则集。all规则集是规则全集，包含所有规则；recommended规则集是推荐使用的规则集合。all规则集包含recommended规则集。
  > * 不在工程根目录新建code-linter.json5文件的情况下，Code Linter默认会检查@performance/recommended和@typescript-eslint/recommended规则集包含的规则。

**rules**：可以基于ruleSet配置的规则集，新增额外规则项，或修改ruleSet中规则默认配置，例如：将规则集中某条规则告警级别由warn改为error。

**overrides**：针对工程根目录下部分特定目录或文件，可配置定制化检查的规则。

```screen
{
  "files":   //用于表示配置适用的文件范围的 glob 模式数组。在没有指定的情况下，应用默认配置
  [
    "**/*.ets",   //字符串类型
    "**/*.js",
    "**/*.ts"
  ],
  "ignore":  //一个表示配置对象不应适用的文件的 glob 模式数组。如果没有指定，配置对象将适用于所有由 files 匹配的文件
  [
    "build/**/*",    //字符串类型
    "node_modules/**/*"
  ],
  "ruleSet":       //设置检查待应用的规则集, 当前仅支持DevEco Studio内置规则集all、recommended
  [
    "plugin:@typescript-eslint/recommended"    //快捷批量引入的规则集, 枚举类型：plugin:@typescript-eslint/all, plugin:@typescript-eslint/recommended
  ],
  "rules":         //可以对ruleSet配置的规则集中特定的某些规则进行修改、去使能, 或者新增规则集以外的规则；ruleSet和rules共同确定了代码检查所应用的规则
  {
    "@typescript-eslint/no-explicit-any":  // ruleId后面跟数组时, 第一个元素为告警级别, 后面的对象元素为规则特定开关配置
    [
      "error",              //告警级别: 枚举类型, 支持配置为error, warn, off
      {
        "ignoreRestArgs": true   //规则特定的开关配置, 为可选项, 不同规则其下层的配置项不同
      }
    ],
    "@typescript-eslint/explicit-function-return-type": 2,   // ruleId后面跟单独一个数字时, 表示仅设置告警级别, 枚举值为: 2(error), 1(warn), 0(off)
    "@typescript-eslint/no-unsafe-return": "warn"            // ruleId后面跟单独一个字符串时, 表示仅设置告警级别, 枚举值为: error, warn, off
  },
  "overrides":      //针对特定的目录或文件采用定制化的规则配置
  [
    {
      "files":   //指定需要定制化配置规则的文件或目录
      [
        "entry/**/*.ts"   //字符串类型
      ],
      "excluded":
      [
        "entry/**/*.test.js" //指定需要排除的目录或文件, 被排除的目录或文件不会被检查; 字符串类型
      ],
      "rules":   //支持对overrides外公共配置的规则进行修改、去使能, 或者新增公共配置以外的规则; 该配置将覆盖公共配置
      {
        "@typescript-eslint/explicit-function-return-type":  // ruleId: 枚举类型
        [
          "warn",     //告警级别: 枚举类型, 支持配置为error, warn, off; 覆盖公共配置, explicit-function-return-type告警级别为warn
          {
             allowExpressions: true    //规则特定的开关配置, 为可选项, 不同规则其下层的配置项不同
          }
        ],
        "@typescript-eslint/no-unsafe-return": "off"   // 覆盖公共配置, 不检查no-unsafe-return规则
      }
    }
  ]
}
```

## 进行代码检查

在已打开的代码编辑器窗口单击右键选择**代码静态检查** ，或在工程管理窗口中鼠标选中单个或多个工程文件/目录，右键选择**代码静态检查** **> 全量检查** 执行代码全量检查。如只需对Git工程中增量文件（包含新增/修改/重命名）进行检查，右键选择**代码静态检查** **>** **增量检查**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Ky0eOU4-TxergDQd_boqXA/zh-cn_image_0000002810167002.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=87349C6222496CB4A69A090CC54C880D642A66342698496795C02D1710315478 "单击放大")
> 说明
>
> * 若未配置代码检查规则文件，直接执行代码静态检查，将按照默认的编程规范规则对.ets文件进行检查。
> * 代码静态检查不对如下文件及目录进行检查：
>   * src/ohosTest文件夹
>   * /src/test文件夹
>   * node_modules文件夹
>   * oh_modules文件夹
>   * build文件夹
>   * hvigorfile.ts文件
>   * BuildProfile.ets文件

## 查看/处理代码检查结果

**查看检查结果：**

扫描完成后，在底部工具面板查看检查结果，具体包括：

* 单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/5j-AHb9aRqqwMgE9aezhwg/zh-cn_image_0000002810326988.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9F928334763B9F25C808303D3B9455E7CA6F070166619A4BF89B08BD2056250 "单击放大")图标，查看可修复的代码；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/kjvclghwRtGyq1oB2ZcH4Q/zh-cn_image_0000002838366921.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=658A74B87F54DA2827FFB273938076EF32F24BA5AC3E9A1F2916418EC50EAF13 "单击放大")图标，可以一键式批量修复，并刷新检查结果；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/D7HyO6BpRz2QFc7Bz_ubKA/zh-cn_image_0000002810167000.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2ECB0D6487C50F60692780F64B54FE66ACBBB0EFF43AA2E7633354A1C243159 "单击放大")图标，可以重新进行检查；点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Pisa2ivDRDGEdQLMjsEG5A/zh-cn_image_0000002838366917.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=95032B5677A7B003B49125B37EECA6ED614C6E94B1E386964F76F573108CD833 "单击放大")图标，可以收起或者展开检查结果。
* 点击不同告警等级，可分别查看对应告警级别的信息，其中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/KlGT2RGrSBupO0I9yimv-A/zh-cn_image_0000002810326984.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=98A1E1A496AFFDFE094FE4BC1880335BF07101CB01DF9B79E7852292992B36C9 "单击放大")表示错误、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Smw01ROqRgyZNHjYjPrY3g/zh-cn_image_0000002838446931.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33E73A8F1280F3281E2ABA94AEAC990A062F5EF6F3261071A30DC9CCDD8A1CF "单击放大")表示警告、![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/J9To19r9QJ6gwZRZ-D52GA/zh-cn_image_0000002810166998.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B793D90EBB06DC5F83A70D801373A464C057FD2F1E69CBBCCF874CBC2D3CEAAD "单击放大")表示建议。
* 点击**按场景筛选**下拉菜单，可以筛选不同规则的检查结果。
* 选中某条告警结果，可以在右侧**缺陷详情**查看告警对应的规则详细说明，其中包含正向和反向示例，并根据其中的建议修改代码。
* 双击某条告警结果，可以跳转到对应代码缺陷位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/i8X21dQITSaBXGgu6Y87Qw/zh-cn_image_0000002810326990.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=699240326BD31DA1313165C59863869D25367CC2FE25BC84F1237D4E7D0446DB "单击放大")

**屏蔽告警信息：**

* 在某些特殊场景下，若扫描结果中出现误报，鼠标悬浮在该条告警结果后点击右侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/mxGo1NUER4Kfb1JNAKcGtA/zh-cn_image_0000002838446933.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=99017FB66A225D89ACFCCE19C8446117D3DAAD6DABF4754EA8735D3AF8F2EFF1 "单击放大")图标，可以忽略对告警所在行的code linter检查；或勾选多条待屏蔽的告警，点击工具面板![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/450_ES_fTnSKOgDBq2BjeA/zh-cn_image_0000002838366919.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=960ED63A983E86A14A4765CB37087019F8EF46EE0C77EC690000D039AFDC0D7D "单击放大")图标批量执行。
* 在文件顶部添加注释/* eslint-disable */可以屏蔽整个文件执行code linter检查，在eslint-disable 后加入一个或多个以逗号分隔的规则Id，可以屏蔽具体检查规则。
* 在需要忽略检查的代码块前后分别添加/* eslint-disable */和/* eslint-enable */添加注释信息，再执行Code Linter，将不再显示该代码块扫描结果；在待屏蔽的代码行前一行添加/* eslint-disable-next-line */，也可屏蔽对该代码行的codelinter检查。

**导出检查结果：** 点击工具面板![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/_s0EGEfiQEmdpI3UdzgcYQ/zh-cn_image_0000002838446929.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=EADB4E2F78EE4B259324B2F30AF5382066D741381DE8EB0480B0E2C3FEA73345 "单击放大")图标，即可导出检查结果到csv文件，包含告警所在行，告警明细，告警级别等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/8RVpB2O5QVOBBQctzHnSTw/zh-cn_image_0000002810326986.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C18668BE5FFA897C57AD96B2ED8E8F45134F49A74DDCA2B32C129AA4E496EEF "单击放大")

