# @typescript-eslint/no-require-imports

禁止使用"require()"语法导入依赖。

## 规则配置

```json
// code-linter.json5
{
  "rules": {
    "@typescript-eslint/no-require-imports": "error"
  }
}
```

## 选项

该规则无需配置额外选项。

## 正例

```ts
// lib1 lib2 lib3为ArkTS文件
import * as lib1 from './lib1';
import { lib2 } from './lib2';
import * as lib3 from './lib3';
```

## 反例

```ts
// lib3为ArkTS文件
import lib3 = require('./lib3');
```

## 规则集

```screen
plugin:@typescript-eslint/all
```

Code Linter代码检查规则的配置指导请参考[Code Linter代码检查](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-linter)。

