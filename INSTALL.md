# 量化与交易研究插件安装

适配 DSH Web 0.2.2-rc.5。插件在侧栏提供回测报告与因子目录的入口和本机连接检查。

下载附件或通过下面的命令安装。启用后，在侧栏打开「量化与交易研究」。

```sh
dsh plugin --profile web add https://github.com/leecyno1/newma-vibe-trading-dsh/releases/download/v0.1.0-rc.1/newma-trading-dsh-0.1.0-rc.1.tgz
```

业务页面由另行提供的 Newma 量化与交易研究服务运行。使用这些页面需要你已有业务服务的访问权，并按其安装说明在本机启动服务。仅安装这个公开附件可以打开 DSH 面板并检查连接，无法取得私有业务服务或数据。现有服务的构建和启动方法见随包 README.md。

安装包 SHA-256 为 `aba618803e28a50a7350fe19cbd6dd22a33163a395b430ba6e44cc49f2850765`。
