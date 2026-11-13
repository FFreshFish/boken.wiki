# boken 文档

[boken](https://github.com/FFreshFish/boken) 由 FFreshFish 独立维护，基于 [akiasprin/brocade](https://github.com/akiasprin/brocade) 的代码和文档继续开发。系统通过 Console 保存网络模型、编译节点配置，再由 Agent 在机器上持续应用期望状态。

本 Wiki 根据仓库现有文档重新整理；功能细节、配置和升级步骤以对应分支中的源码文档为准。当前代码中的 crate、二进制、命令和服务仍使用 `brocade` 名称。

## 从这里开始

- [构建与安装](https://github.com/FFreshFish/boken/wiki/Build-and-install)：选择分支、准备工具和构建源码。
- [Sub-Store 同步](https://github.com/FFreshFish/boken/wiki/Sub-Store-sync)：订阅连接器的配置、同步流程和运行条件。
- [问题反馈](https://github.com/FFreshFish/boken/issues) 与 [代码审查](https://github.com/FFreshFish/boken/pulls)。

## 分支与功能

`main` 保存基础代码；Sub-Store 自动同步位于 [`feature/substore-sync`](https://github.com/FFreshFish/boken/tree/feature/substore-sync)，尚未合入 `main`。试用该功能时应明确选择功能分支构建，不能假定默认分支或上游发行包已包含它。

## 源码文档索引

- [项目概览](https://github.com/FFreshFish/boken/blob/main/README.md)
- [从源码构建](https://github.com/FFreshFish/boken/blob/main/docs/build.md)
- [安装与升级](https://github.com/FFreshFish/boken/blob/main/docs/install.md)
- [手动部署](https://github.com/FFreshFish/boken/blob/main/docs/manual-deployment.md)
- [模型、修订与发布](https://github.com/FFreshFish/boken/blob/main/docs/concepts.md)
- [用户、访问与订阅](https://github.com/FFreshFish/boken/blob/main/docs/users.md)
- [Sub-Store 功能分支文档](https://github.com/FFreshFish/boken/blob/feature/substore-sync/docs/users.md#sub-store-后端同步)

## 来源与许可证

保留原项目及贡献者的归属记录。项目自有代码遵循 [Apache License 2.0](https://github.com/FFreshFish/boken/blob/main/LICENSE)；内置 Xray fork 遵循 [MPL-2.0](https://github.com/FFreshFish/boken/blob/main/components/xray-core/LICENSE)，其来源与基线见 [BROCADE_UPSTREAM.toml](https://github.com/FFreshFish/boken/blob/main/components/xray-core/BROCADE_UPSTREAM.toml)。其他第三方组件保留各自许可证。
