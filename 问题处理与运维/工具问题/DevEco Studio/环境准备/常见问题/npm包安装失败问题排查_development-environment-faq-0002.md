# npm包安装失败问题排查

**Q：执行npm install命令安装npm包时，可能会提示安装失败。**

**A**：由于未设置npm仓库地址，可执行如下命令后重新安装。

```bash
npm config set @ohos:registry=https://repo.harmonyos.com/npm/
```

