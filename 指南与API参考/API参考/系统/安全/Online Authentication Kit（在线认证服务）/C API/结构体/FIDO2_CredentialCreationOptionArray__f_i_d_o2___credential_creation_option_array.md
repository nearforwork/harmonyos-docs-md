# FIDO2_CredentialCreationOptionArray

> phone 6.0.0(20)+ | 2in1 6.0.0(20)+ | tablet 6.0.0(20)+

## 概述

> phone | 2in1 | tablet

PublicKey凭证参数列表。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2（通行密钥服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/passkey)

**所在头文件：** [fido2_api.h](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/onlineauthentication_capi_header_fido2)

## 汇总

> phone | 2in1 | tablet

### 成员变量

> phone | 2in1 | tablet

|名称|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------|
|uint32_t [pubKeyCredParamNum](#pubkeycredparamnum)|PubKeyCredParam参数数目。|
|[FIDO2_PublicKeyCredentialParameters](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_parameters) * [pubKeyCredParams](#pubkeycredparams)|PublicKey凭证参数列表。|

## 结构体成员变量说明

> phone | 2in1 | tablet

### pubKeyCredParamNum

> phone 6.0.0(20)+ | 2in1 6.0.0(20)+ | tablet 6.0.0(20)+

```cpp
uint32_t FIDO2_CredentialCreationOptionArray::pubKeyCredParamNum
```

**描述**

PubKeyCredParam参数数目。

### pubKeyCredParams

> phone 6.0.0(20)+ | 2in1 6.0.0(20)+ | tablet 6.0.0(20)+

```cpp
FIDO2_PublicKeyCredentialParameters* FIDO2_CredentialCreationOptionArray::pubKeyCredParams
```

**描述**

PublicKey凭证参数列表。

