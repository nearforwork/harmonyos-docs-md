# 元服务在HarmonyOS 4及以下设备上运行异常或功能不可用

**问题现象：**

元服务在HarmonyOS 5及以上版本设备运行正常，但在HarmonyOS 4及以下版本设备上出现以下问题之一：

* 使用camera、map、video、input、textarea等组件时渲染异常或体验不符预期。
* 文本、图片叠加在map、video、canvas、camera等原生组件之上时显示错乱（HarmonyOS 4及以下版本采用堆叠渲染）。
* 调用requestContract、showShareMenu、scanCode、request等接口时报错或行为与高版本不一致。

**解决措施：**

问题根因：HarmonyOS 5及以上版本与HarmonyOS 4及以下版本在部分组件的渲染方式、接口的支持程度上存在差异。引入ASCF Toolkit内置的hmos-ascf-adapter-hm4 skill，可自动扫描工程源码中的差异组件与接口，并按平台守卫、替代接口、cover-view兜底等方案直接完成代码适配。

1. 获取内置skill的路径

   在终端中执行下面的命令：

   ```bash
   ascf get-skill-path
   ```

2. 在AI工具中引用该skill

   将上一步获取的路径下的hmos-ascf-adapter-hm4提供给AI工具，并描述问题，例如：

   ```text
   请参考 <skill路径>/hmos-ascf-adapter-hm4，帮我适配当前元服务工程在HarmonyOS 4及以下版本的运行。
   ```

3. 检查适配结果并重新构建

   AI完成适配后，会在工程目录下生成《元服务适配提示.md》适配报告，包含修改问题点和修改结论。请先检查报告中"待人工确认"的修改项，再重新构建工程，并在HarmonyOS 4及以下版本设备上验证运行结果。

