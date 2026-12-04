# @security/no-unsafe-mac

该规则禁止在MAC消息认证算法中使用不安全的哈希算法，例如SHA1。

## 规则配置

```json
// code-linter.json5
{
  "rules": {
    "@security/no-unsafe-mac": "warn"
  }
}
```

## 选项

该规则无需配置额外选项。

## 正例

```ts
import cryptoFramework from '@ohos.security.cryptoFramework';
cryptoFramework.createMac('SHA256');

import { CryptoJS } from '@ohos/crypto-js';
CryptoJS.HmacSHA256('Message').toString();
```

## 反例

```ts
import cryptoFramework from '@ohos.security.cryptoFramework';
cryptoFramework.createMac('SHA1');

import { CryptoJS } from '@ohos/crypto-js';
CryptoJS.HmacSHA1('Message').toString();
```

## 规则集

```screen
plugin:@security/recommended
plugin:@security/all
```

Code Linter代码检查规则的配置指导请参考[Code Linter代码检查](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-code-linter)。

