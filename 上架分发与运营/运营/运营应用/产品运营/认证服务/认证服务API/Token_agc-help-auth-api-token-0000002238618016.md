# Token

网关的Access Token结果信息。

## Parameters

|Name|Type|Description|
|:----------|:-----|:---------------------|
|expiration|number|获取当前Token的有效期。|
|tokenString|string|获取当前网关Access Token的信息。|

**Sample Code**

```typescript
let token = await auth.getToken(false, Region.CN);
let tokenString = token.tokenString;
let expiration = token.expiration;
```

