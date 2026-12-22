# ArkTs中如何使用切面编程

**Q：如何在rcp.createSession方法执行前，执行相关逻辑？**

A：处理方式如下：

1. 创建一个proxy.ts作为rcp的封装代理函数。

   ```ts
   export function createSessionProxy(config: rcp.SessionConfiguration): rcp.Session {
     return rcp.createSession(config);
   }
   ```

2. 在业务需要采用拦截器的模块调用该方法。

   ```ts
   export function injectRcpAspect(): void {
     util.Aspect.addBefore(
       createSessionProxy,
       'createSession',
       false,
     // 下面函数是在createSession方法前执行。
       (target: object, config: rcp.SessionConfiguration) => {
         console.info(`[切面] 创建 Session，目标为：${target}，配置为:${config}`);
       }
     );
   }
   ```

   [util.Aspect.addBefore()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-util#addbefore11)只能对ArkTS的类或对象方法做切面，不能作用于native层或系统模块。而rcp其大多方法是native实现，所以不能直接做切面，推荐使用封装代理函数然后插桩做切面。

