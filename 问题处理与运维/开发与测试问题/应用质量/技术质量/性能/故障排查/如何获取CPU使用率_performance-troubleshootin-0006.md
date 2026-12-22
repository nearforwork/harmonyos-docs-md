# 如何获取CPU使用率

**Q：如何分别获取系统、进程、线程的CPU使用率？**

**A：**获取CPU使用率分为系统的CPU使用率、进程的CPU使用率和线程的CPU使用率三种情况。

* 获取[系统的CPU](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-hidebug#hidebuggetsystemcpuusage12)资源占用情况。如当系统资源CPU占用为50%时，将返回0.5。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let systemCpuUsage = hidebug.getSystemCpuUsage(); // 获取系统的CPU资源占用情况
  ```

* 获取[进程的CPU](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-hidebug#hidebuggetcpuusage9)使用率，如占用率为50%，则返回0.5。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let cpuUsage: number = hidebug.getCpuUsage(); // 获取进程的CPU使用率
  ```

  在7.0 Beta1及之前版本中，应用冷启动几次后getCpuUsage可能偶现返回0。该问题已在7.0 Beta2版本修复，hidebug已集成独立的CPU使用率采集功能，不再依赖hiview采集。
* 获取应用[线程的CPU](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-hidebug#hidebuggetappthreadcpuusage12)使用情况。返回当前应用进程下所有ThreadCpuUsage数组，数组中每个ThreadCpuUsage对象包含线程号和线程CPU使用率。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let appThreadCpuUsage: hidebug.ThreadCpuUsage[] = hidebug.getAppThreadCpuUsage(); // 获取应用线程CPU使用情况
  let threadCpuUsage = '';
  for (let i = 0; i < appThreadCpuUsage.length; i++) {
    threadCpuUsage =
      threadCpuUsage + `threadId=${appThreadCpuUsage[i].threadId}, cpuUsage=${appThreadCpuUsage[i].cpuUsage}` +
        '\n';
  }
  ```

