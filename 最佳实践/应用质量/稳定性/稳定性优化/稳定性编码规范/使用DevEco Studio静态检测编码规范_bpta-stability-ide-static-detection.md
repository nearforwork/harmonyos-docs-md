# 使用DevEco Studio静态检测编码规范

## 使用Clang-Tidy检测

**自定义配置**

DevEco Studio集成了开源的Clang-Tidy。

1. 开发者可以在Setting -> Editor -> Inspections页面，选择CPP -> clang-tidy的配置页进行Clang-Tidy checks配置，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/E838XIjWT1WY95ux-Hy5Sw/zh-cn_image_0000002810552634.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=022DF21C0017F40B4EDC95343025D3F9B116C765B347C31F4AFCA6D3FEAD20FA)

1. 开发者可以在Setting -> Languages & Frameworks -> C/C++中进行Clang-Tidy Checks配置，勾选"Use clang-tidy via clangd to enable the following checks"，然后配置规则，如下图所示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/GADMvE_eTnW14KitKHAq_w/zh-cn_image_0000002810392610.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD6CF0A3F6FAA9816F603136E8737351595C0BA0974C9EE4C0C97D2AA6032083)

配置参考文档：

[Using Clang-Tidy](https://clang.llvm.org/extra/clang-tidy/#using-clang-tidy)

**DevEco Studio默认检查规则**

1. 需触发按钮Code -> Inspect Code -> Analyze

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/YWGai6rjSumUJQW3nFQkTg/zh-cn_image_0000002838552535.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FB032C48EB9DC4633F75FEB632E02FEBF5E41518BE008B970260F3635B7085C)

默认检查规则如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/cHDEe9NYSO-Ssp5ZzDk8ZA/zh-cn_image_0000002838552541.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=55F95C2EA3BE36DD7229C2ADD20CCD2EB24E7B0A44475F9248BB2804CEAE71FB)

1. 实时触发的规则如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/qPRSXVcBSyqnJGYqOmD-VA/zh-cn_image_0000002810552630.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56D7A940DB6FB1F8A1FA57C4D0BBEA0A3B8C2F483EC4722C2A7C61B584DBAA3)

**DevEco Studio默认检查规则检查示例**

1. 手动检查代码，示例中不符合检查规则"clang-analyzer-huawei-InfiniteLoopChecker"

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/eB9gTWFNS9izSdxbmEBDzA/zh-cn_image_0000002810552616.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0811E57650451C960827FAAF8A5BF19B1F81165B72809C9A3710586AEF0E2E7)

1. 实时检查，示例中不符合检查规则"misc-unused-local-variable"

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/SCfWPCYDSLmbS8Q0IJH8yg/zh-cn_image_0000002810552622.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E61180ACF8C42587138EC1A99275DF4A581044E94F644F42AFAD56F4254C004)

**默认配置检查内容**

|**默认配置类型**|**检测问题**|
|:---------------------------------------------|:----------------------------------------------------------------|
|clang-analyzer-unix.MismatchedDeallocator|用于检测不匹配的内存释放问题。例如，如果使用malloc分配了内存，却错误地使用了delete或free来释放。|
|clang-analyzer-huawei.InfiniteRecursiveChecker|用于检测可能导致无限递归的问题。无限递归可能会导致栈溢出等问题。|
|clang-analyzer-huawei.InfiniteGotoChecker|用于检测可能导致无限循环的goto语句。无限循环可能会导致程序卡死或资源耗尽。|
|clang-analyzer-huawei.InfiniteLoopChecker|用于检测可能导致无限循环的循环结构。无限循环可能会导致程序卡死或资源耗尽。|
|clang-analyzer-core.StackAddressEscape|用于检测栈内存地址逃逸的问题。栈内存地址逃逸可能会导致安全问题，例如缓冲区溢出攻击。|
|clang-analyzer-core.ArrayBoundV2|用于检测数组越界的问题。数组越界可能会导致未定义行为，包括程序崩溃或数据损坏。|
|misc-missing-switch-cases|确保switch语句覆盖所有枚举值，并且包含default分支。|
|misc-napi-module-name|用于检查Node.js N-API模块的命名是否符合规范。|
|misc-replace-if-else-with-ternary-operator|用于建议将简单的if-else语句替换为三元运算符（ternary operator），以提高代码的简洁性。|
|misc-unused-local-variable|用于检测并报告代码中未使用的局部变量。未使用的局部变量会导致代码冗余并降低可读性。|
|misc-unused-parameters|用于检测并报告函数中未使用的参数。未使用的参数会导致代码冗余并降低可读性。|
|modernize-use-auto|用于建议在适当的情况下使用auto关键字来简化代码。使用auto可以减少重复的类型声明，使代码更加简洁和易读。|
|readability-system-capabilities|用于检测代码中对系统功能或库的使用是否符合最佳实践。这个规则通常会检查代码是否正确使用了系统提供的功能，以及是否有更好的替代方案。|

## 使用CodeLinter检测

**Code Linter代码检查**

DevEco Studio集成了Code Linter，用于针对ArkTS/TS代码进行最佳实践/编程规范方面的检查。检查规则支持配置，配置方式请参考[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

根据扫描结果中的告警提示，开发者可以手工修复代码缺陷，也可以执行一键式自动修复。这有助于在代码开发阶段确保代码质量。

检查方法：

在已打开的代码编辑器窗口中，单击右键选择Code Linter，或在工程管理窗口中选中单个或多个文件/目录，右键选择Code Linter > Full Linter执行全量代码检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Ula5zlm8Ru6D37r_1gDFAw/zh-cn_image_0000002810392602.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=77F665341C1D7CD546D55373950AE6098DD27E7FBA36361D4C077273A860A347)

如需对Git工程中的增量文件（新增、修改、重命名）进行检查，可在commit界面右下角点击齿轮图标，选择Code Linter - Incremental Check执行增量检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/76hAQwTFQtuZBotZTGgkFA/zh-cn_image_0000002838672547.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FAC680610CCF2F4C6107AD0169B626EC01C565DCFCA2AC5922BCFADE87C585C)
> 说明
>
> * 若未配置代码检查规则文件，直接执行Code Linter，将按照默认的编程规范规则对.ets文件进行检查。
>
> * Code Linter不对如下文件及目录进行检查：
>
>   * src/ohosTest文件夹
>   * src/test文件夹
>   * node_modules文件夹
>   * oh_modules文件夹
>   * build文件夹
>   * .preview文件夹
>   * hvigorfile.ts文件
>   * hvigorfile.js文件

**配置代码检查规则**

在工程根目录下创建code-linter.json5配置文件，可以配置代码检查的范围及生效的检查规则。其中，files和ignore配置项共同确定代码检查范围，ruleSet和rules配置项共同确定生效的规则范围。具体配置项功能如下：

files：配置待检查的文件名单，如未指定目录，将检查当前选中的所有.ets文件。

ignore：配置无需检查的文件目录，指定的目录或文件需使用相对于code-linter.json5所在工程根目录的相对路径，例如：build/**/*。

ruleSet：配置检查使用的规则集，规则集支持一次导入多条规则。规则详情请参见[Code Linter代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-codelinter-rule)。目前支持的规则集包括：

* 通用规则@typescript-eslint

* 一次开发多端部署规则@cross-device-app-dev

* ArkTS代码风格规则@hw-stylistic

* 安全规则@security

* 性能规则@performance

* 预览规则@previewer

> 说明
>
> * 以上规则集均分为all和recommended两种规则集。all规则集是规则全集，包含所有规则；recommended规则集是推荐使用的规则集合。recommended规则集是all规则集的子集。
>
> * 不在工程根目录新建code-linter.json5文件的情况下，Code Linter默认会检查@performance/recommended和@typescript-eslint/recommended规则集包含的规则。

rules：可以基于ruleSet配置的规则集，新增额外规则项，或修改ruleSet中规则默认配置，例如：将规则集中某条规则告警级别由warn改为error。

overrides：针对工程根目录下的部分特定目录或文件，可以配置定制化的检查规则。

```screen
{
  "files":   // A glob pattern array used to represent the file range applicable to the configuration. Apply default configuration without specification
  [
    "**/*.js", // String type
    "**/*.ts"
  ],
  "ignore":  // A glob pattern array representing files that the configuration object should not be applicable to. If not specified, the configuration object will apply to all files matched by files
  [
    "build/**/*",    // String type
    "node_modules/**/*"
  ],
  "ruleSet":       // Set the rule set for checking to be applied
  [
    "plugin:@typescript-eslint/recommended"    // Quick batch import rule set, enumeration type: plugin:@typescript-eslint/all, plugin:@typescript-eslint/recommended, plugin:@cross-device-app-dev/all, plugin:@cross-device-app-dev/recommended etc.
  ],
  "rules":         // Specific rules in the rule set configured by ruleSet can be modified, disabled, or added outside of the rule set; RuleSet and rules jointly determine the rules applied for code checking
  {
    "@typescript-eslint/no-explicit-any":  // When ruleId is followed by an array, the first element is the alarm level, and the following object elements are rule specific switch configurations
    [
      "error",              // Alarm level: enumeration type, supports configuration as suggestion, error, warn, off
      {
        "ignoreRestArgs": true   // Specific switch configurations for rules are optional, and different rules have different configuration items at the lower level
      }
    ],
    "@typescript-eslint/explicit-function-return-type": 2,   // When ruleId is followed by a single number, it indicates that only the alarm level is set, and the enumeration value are: 3(suggestion), 2(error), 1(warn), 0(off)
    "@typescript-eslint/no-unsafe-return": "warn"            // When ruleId is followed by a separate string, it indicates that only the alarm level is set, and the enumeration value are: suggestion, error, warn, off
  },
  "overrides":      // Customize rule configuration for specific directories or files
  [
    {
      "files":   // Specify the files or directories that require customized configuration rules
      [
        "entry/**/*.ts"   // String type
      ],
      "excluded":
      [
       "entry/**/*.test.js" // Specify the directories or files that need to be excluded, and the excluded directories or files will not be checked according to customized rule configurations; String type
      ],
      "rules":   // Support modifying, disabling, or adding rules for public configurations outside of overlaps; This configuration will override the public configuration
      {
        "@typescript-eslint/explicit-function-return-type":  // ruleId: enumeration type
        [
          "warn",     // Alarm level: enumeration type, supports configuration as error, warn, off; Covering public configuration, explicit function return type alarm level is warn
          {
             allowExpressions: true    // Specific switch configurations for rules are optional, and different rules have different configuration items at the lower level
          }
        ],
        "@typescript-eslint/no-unsafe-return": "off"   // Covering public configurations without checking the no unsafe return rule
      }
    }
  ]
}
```

**查看/处理代码检查结果**

扫描完成后，在底部工具面板查看检查结果。勾选Defects中的告警等级，查看对应告警信息。双击告警结果，跳转到代码缺陷位置。选中告警结果时，右侧Defect Description窗口显示规则详细说明。搜索规则时，可设定全词匹配和大小写敏感。

单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/r1vAHaaqQ3-FA9Jd6oOfMw/zh-cn_image_0000002838552533.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7991DE59F1D5D05BFFF42760E70A0E9CC909637E0E2A0F0C5B0BBE1DF26C689)图标，查看可修复的代码规则，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/rXu8mafdRlWafJTA28kNpQ/zh-cn_image_0000002838552549.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA8E29E981FF2E6AF52052010F20297C078EA8786CEA145CBE3F8B2C8680911E)代码修复图标，可以一键式批量修复告警，并刷新检查结果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/ya_SR7PnTYCxoh2CUne-mA/zh-cn_image_0000002838672543.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF5437BAB39F49B752D3E3A0213CD267EB7324F1111F734F0990153BED0122EE)屏蔽告警信息：

* 在某些特殊场景下，若扫描结果中出现误报，点击单条告警结果后的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/YKt6bXpIQOmLms8h9iJkBw/zh-cn_image_0000002838672561.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4555E22502576B978451462F992877333A82C8AE1A98E7A0AA0469F77CAB2755)Ignore图标，可以忽略对告警所在行的code linter检查；或勾选文件名称或多条待屏蔽的告警，点击左侧工具面板Ignore图标批量执行操作；

* 在文件顶部添加注释/* eslint-disable */可以屏蔽整个文件执行code linter检查，在eslint-disable后加入一个或多个以逗号分隔的规则Id，可以屏蔽具体检查规则；

* 在需要忽略检查的代码块前后分别添加/* eslint-disable */和/* eslint-enable */添加注释信息，再执行Code Linter，将不再显示该代码块扫描结果；在待屏蔽的代码行前一行添加/* eslint-disable-next-line */，也可屏蔽对该代码行的codelinter检查。

如需恢复忽略的报错信息，删除该行上方的注释，然后重新执行Code Linter检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/tfr0GUUyTUSqpW14SdMVlQ/zh-cn_image_0000002838672567.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E3826F74D1C879679DE156B3E90B4077BAB22D0D049E536744C04784934CF67)

导出检查结果：点击工具面板左侧![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/2Gkn2n2kQuaN8HbLg8HhuA/zh-cn_image_0000002810392612.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D624DDC904C3D3AD6E3E7AC28B269079E72FA56B14D1E582E7238971969F281E)导出按钮，即可导出检查结果到excel文件，包含告警所在行，告警明细，告警级别等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/th_iBMH_TomjT6m3ehBCAA/zh-cn_image_0000002810552638.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF703FB2517F7E82F64A7CE0ADC3FC20DF4D2CFA78982B0971E8F808D616D08)

**实践说明**

以@typescript-eslint/no-restricted-syntax（使用某类语法时，codelinter告警）、@typescript-eslint/naming-convention（命名风格校验）和@hw-stylistic/file-naming-convention（检查代码文件的命名风格）三个规则为例，介绍codelinter配置文件的使用方法。

**示例1：调用类Foo下bar方法时，Code Linter告警**

**在配置文件中定义规则**

在ArkTS工程的pages/Index.ets文件中增加以下用例：

```typescript
class Foo {
  static bar() {}
}

Foo.bar();
```

在工程根目录下新建code-linter.json5文件，新增以下配置：

```screen
{
  "rules": {
    "@typescript-eslint/no-restricted-syntax": [
      // Alarm level: enumeration type, supports configuration as error, warn, off
      "error",
      {
        // The selector attribute is required, configure the syntax to be disabled
        // Specific DSL can be used to filter statements to be restricted. CallExpression represents the method call expression, and the filtering criteria are in parentheses (determined by the syntax tree Node node)
        // Among them, callee.object.name filters the objects (class, namespace, or module) that call the method based on the specified name, which is "Foo" in the above example
        // callee.property.name filters the called methods based on the specified name, which is "bar" in the above example
        "selector": "CallExpression[callee.object.name='Foo'][callee.property.name='bar']",
        // The message attribute is optional, configure the error message to be displayed
        "message": "Foo.bar() is not allowed"
      }
    ]
  },
}
```

> 说明
>
> 如需在code-linter.json5文件中配置其他字段，请参见[配置代码检查规则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-code-linter#section19310459444)。

执行代码检查

对pages/Index.ets文件进行代码检查，结果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/MYKsjpF4RIaGuZd8DIfk9Q/zh-cn_image_0000002838552543.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=91316C89F6B0E9B34E82052193475BE51D4C04645B8A2B26F1EF91F9CF93EB87)

**示例2：对类名Foo的命名风格校验**

在配置文件中定义规则

在ArkTS工程中，pages/Index.ets文件下增加以下用例：

```typescript
class foo {    //Here is an example of a naming style error, where foo is the incorrect class name used, and the correct class name should be Foo
  bar() {}
}
```

在工程根目录下创建code-linter.json5文件，并添加以下配置：

```screen
{
  "rules": {
    "@typescript-eslint/naming-convention": [
      "error",
      {
        // The selector attribute is required, configure the syntax to be checked, and the class configured here represents checking custom component names
        "selector": "class",
        // The format attribute is required, configure the expected naming style, support enumeration values, and the PascalCase configured here represents the camel hump style
        "format": ["PascalCase"],
        // Optional custom attribute, configure user-defined naming style
        "custom": {
          // Regux attribute is required, configure specific regularization
          "regex": "^[a-zA-Z]+$",
          // The match attribute is mandatory, configured as true to indicate an error when a regular miss occurs; Set to false to indicate a regular hit report error
          "match": true
        }
      }
    ]
  },
}
```

**表1** 字段说明

|字段名称|参数说明|是否必选|类型|支持配置的参数|
|:-----------------------------------|:---------------------------|:---|:--------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|selector|配置要检查的语法|是|字符串、字符串数组|- variable：变量 - function：函数 - parameter：参数 - parameterProperty：参数属性 - accessor：get/set方法 - enumMember：枚举成员 - classMethod：类方法 - structMethod：自定义组件中的方法 - objectLiteralMethod：对象方法 - typeMethod：接口方法 - classProperty：类属性 - structProperty：自定义组件中的属性 - objectLiteralProperty：对象属性 - typeProperty：接口属性 - class：类 - struct：自定义组件 - interface：接口 - typeAlias：类型别名 - enum：枚举 - typeParameter：泛型参数 - default：包含以上所有的类型 - variableLike：包含variable，function，parameter - memberLike：包含classProperty，structProperty，objectLiteralProperty，typeProperty，parameterProperty ，enumMember，classMethod，objectLiteralMethod，typeMethod，accessor - typeLike：包含class，struct，interface，typeAlias，enum，typeParameter - method：包含classMethod，structMethod，objectLiteralMethod，typeMethod - property：包含classProperty，objectLiteralProperty，typeProperty|
|format|配置期望的命名风格|是|字符串数组|- camelCase：小驼峰命名风格，比如getName，getID（支持连续大写字母），不支持下划线 - strictCamelCase：严格小驼峰命名风格，除了不支持连续大写字母（getID），其他的和camelCase相同 - PascalCase：大驼峰命名风格，比如Foo，CC，除了要求第一个字母大写，其他的和camelCase相同 - StrictPascalCase：大驼峰命名风格，除了不支持连续大写字母（CC），其他的和PascalCase相同 - snake_case：小写字母+下划线+小写字母的命名风格，比如a_a，不支持_a，a_a_ - UPPER_CASE：大写字母+下划线+大写字母的命名风格，比如A_A，不支持_A，A_A_|
|custom|配置用户自定义的命名风格|否|对象|- regex：属性必选，配置具体的正则 - match：属性必选，配置为true表示正则未命中时报错，配置为false表示正则命中时报错|
|leadingUnderscore/trailingUnderscore|配置是否允许以下划线开头/以下划线结尾的命名风格|否|字符串|- allow：允许以一个下划线开头/结尾的命名风格，比如_name - allowDouble：允许以两个下划线开头/结尾的命名风格，比如__name - allowSingleOrDouble：允许以一个或者两个下划线开头/结尾的命名风格（allow+allowDouble） - forbid：禁止以下划线开头/结尾的命名风格，比如_name，__name - require：必须是以下划线开头/结尾的命名风格，比如_name，__name - requireDouble：必须是以两个下划线开头/结尾的命名风格，比如__name|
|prefix/suffix|配置固定前缀/后缀的命名风格。如果前缀/后缀未匹配则报错|否|字符串数组|用户自定义前缀/后缀|
|filter|过滤特定的命名风格，检查或者不检查正则命中的命名|否|对象|配置格式与custom相似 match：设置为true表示只检查正则命中的名字，设置为false表示不检查正则命中的名字 regex：设置过滤的正则 说明 支持直接配置一个字符串，这个字符串配置的是regex，此时match相当于配置的是true。|
|modifiers|匹配修饰符，只有包含特定修饰符的命名才会检查|否|字符串数组|- abstract：匹配abstract关键字 - override：匹配override关键字 - private：匹配private关键字 - protected：匹配protected关键字 - static：匹配static关键字 - async：匹配async关键字 - const：匹配const关键字 - destructured：匹配解构语法 - exported：匹配export关键字 - global：匹配全局声明 - #private：匹配私有符号# - public：匹配public级别的访问修饰符 - requiresQuotes：匹配字符串类型的命名，并且 字符串中包含特殊字符 - unused：匹配未使用的声明|
|types|匹配类型，只有特定类型的名字才会检查|否|字符串数组|- array：数组类型 - boolean：布尔类型 - function：函数类型 - number：数字类型 - string：字符串类型|

> 说明
>
> 以上配置的参数校验优先级为：filter > types > modifiers > validate leading underscore > validate trailing underscore > validate prefix > validate suffix > validate custom > validate format。

**执行代码检查**

对pages/Index.ets文件执行代码检查，显示检查结果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/VBXrFmAuQaymRZ9u9nEpdw/zh-cn_image_0000002838672563.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA6A5AAE553F4A890B67ED91A28177E7F35E8E7DA212EE467F84E35668F1C565)

**示例3：检查代码文件的命名风格**

**在配置文件中定义规则**

在ArkTS工程中，pages目录下新建test.ets文件；

在工程根目录下新建code-linter.json5文件，并新增以下配置：

```screen
{
  "rules": {
    "@hw-stylistic/file-naming-convention": [
      // Alarm level: enumeration type, supports configuration as error, warn, off
      "error",
      {
        // The selector property is optional and can be configured as code or resources
        // Code represents checking the naming style of code files
        // Resources represents checking the naming style of resource files
        "selector": "code"
      }
    ]
  },
}
```

> 说明
>
> 如果未配置selector属性，默认检查代码文件和资源文件的命名风格。

**执行代码检查**

对pages/test.ets文件执行代码检查，显示检查结果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/GkKLZhdfQDSpVAXiSPUNsQ/zh-cn_image_0000002810552628.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA006A5479610E80653573627CBE3083DC26C60F1971A7540396A90C555ECD5F)

