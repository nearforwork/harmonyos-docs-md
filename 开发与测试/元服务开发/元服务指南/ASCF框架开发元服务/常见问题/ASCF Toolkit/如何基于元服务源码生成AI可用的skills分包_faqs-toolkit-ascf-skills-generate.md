# 如何基于元服务源码生成AI可用的skills分包

**问题现象：**

需要将现有元服务工程的能力（如商品查询、下单、支付等）生成为符合has.modelContext规范的skills分包（原子接口与原子组件），供AI注册调用或派生MCP工具。手动编写mcp.json、apis/、components/等工作量大，且规范约束项多，容易出错。

**解决措施：**

引入ASCF Toolkit内置的ascf-skills-generate skill，可解析元服务工程源码，自动完成业务链路定位、网络接口与JSAPI依赖抽取、原子接口规划、代码生成与app.json接入，产出完整的skills分包。

1. 获取内置skill的路径

   在终端中执行下面的命令：

   ```bash
   ascf get-skill-path
   ```

2. 在AI工具中引用该skill

   将上一步获取的路径下的ascf-skills-generate提供给AI工具。
   > 注意
   >
   > 需显式给出元服务工程的源码目录路径
   >
   > 仅提供appid、URL或截图时skill会终止执行），例如：

   ```text
   请参考 <skill路径>/ascf-skills-generate，基于 D:\path\to\atomicservice-project 源码，生成商品查询与下单能力的skills分包。
   ```

3. 检查产出并完成校验

   AI按"解析源码、确认业务、提取接口与JSAPI、规划原子接口、编写代码、接入配置"的流程生成分包并更新app.json。生成完成后，请检查产出代码与配置，确认业务规划符合预期后，再进行静态校验与真机验证。

