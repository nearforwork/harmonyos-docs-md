# hilog应用日志过滤设置常见问题

**Q：hilog日志如何设置为只打印当前应用的日志？**

**A**：使用hilog命令行工具来过滤保留当前应用的日志。

```bash
hilog -T xxx 按tag过滤; 
hilog --D xxx 按domain过滤; 
hilog -e 对日志内容匹配，支持正则表达式。支持tag, domain, pid等多重过滤,组合过滤以及反向过滤;
```

