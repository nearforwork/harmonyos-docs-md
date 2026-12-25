# 编译时class-transformer中-Type报错该如何解决

## 问题现象

在ArkTS中使用class-transformer库的@Type注解时，与ArkTS的V2版本状态管理中@Type的注解冲突，导致编译器代码检查不通过。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/jVSCWM52SVaZynSwRRQ14Q/zh-cn_image_0000002827768705.png?HW-CC-KV=V1&HW-CC-Date=20261225T062444Z&HW-CC-Expire=31536000000&HW-CC-Sign=16056F960E07742EE2CAB9C4F719C39E1C1196763071A37C131DA8B5B5AA8D1F "单击放大")

## 定位过程

从IDE的报错可以看出来，是ArkTS语言框架的注解和class-transformer的注解关键字冲突了。要解决这个问题可以考虑从关键字修改或者引用修改入手。

## 分析结论

由于语言框架提供的@Type注解开发者无法改动，只能从调用三方库的写法入手。通过在导入class-transformer的@Type注解时给其起个别名，就可以规避和V2版本状态管理中@Type注解冲突的问题。

当在代码中调用工具库遇到声明（包括变量、方法或者类等）与语言框架冲突时，可以在导入时通过给对应声明主体起别名来规避解决。

## 修改建议

在代码中导入class-transformer的@Type注解时，给其另起个别名即可解决。

**代码示例如下：**

```ets
import { plainToInstance, Type as ClzTransType } from 'class-transformer';
import { hilog } from '@kit.PerformanceAnalysisKit';
import 'reflect-metadata'; // 需要在ohpm中下载并引入该库，否则class-transformer的@Type会运行错误

class User {
  name: string = '';

  getName(): string {
    return this.name;
  }
}

class RUser {
  sex: number = 0;

  @ClzTransType(() => User)
  user?: User;
}
let json = '{"sex":0,"user":{"name":"张三"}}';
let rUser = plainToInstance(RUser, JSON.parse(json));
hilog.info(0xFF, "[class-transformer]", `name: ${rUser.user?.getName()}`); // name:张三
```

**依赖引入：**

运行示例代码前，需要执行ohpm install class-transformer和ohpm install reflect-metadata安装三方依赖包。

