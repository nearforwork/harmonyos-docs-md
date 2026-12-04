# 如何解决ohpm上传har包异常，报错：The publishId is invalid!

1. 请登录ohpm-repo私仓管理页面，重新复制下最新的发布码。获取发布码操作请参考以下文档：[使用命令行工具发布](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-ohpm-repo-quickstart#section182904013257)
2. 重新执行命令"ohpm config set publish_id发布码"，执行后请检查下.ohpmrc文件中的publish_id是否同步更新。
3. 重新上传har包。

