# 套接字绑定与端口占用常见问题

**Q：通过Socket连接向IP地址为192.168.1.1的路由器发送数据，应如何绑定IP地址？**

**A：**建议绑定本地回环地址127.0.0.1或者0.0.0.0。

**Q：TCPSocketServer的listen方法在端口被占用时为何不报错？**

**A：** listen方法内部完成bind、listen、accept操作，当指定端口已被占用时，bind失败后系统会随机分配可用端口号，因此listen不会直接报错。若需在监听前判断端口是否被占用，可调用[connection.getSystemNetPortStates](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-net-connection#connectiongetsystemnetportstates24)接口获取系统当前监听的所有TCP、UDP端口信息，按端口号过滤判断。

