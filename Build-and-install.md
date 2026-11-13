# 构建与安装

boken 沿用原工程的构建与安装结构：Console 二进制内嵌前端、双架构 Agent 和项目维护的 Xray。当前二进制及系统服务名称仍为 `brocade`。

## 选择代码分支

构建基础代码：

```sh
git clone --branch main https://github.com/FFreshFish/boken.git
cd boken
```

需要 Sub-Store 自动同步时，选择尚未合入主分支的功能代码：

```sh
git clone --branch feature/substore-sync --single-branch https://github.com/FFreshFish/boken.git
cd boken
```

开始构建前记录 `git rev-parse HEAD`，便于对应之后的测试、部署与回退。

## 构建工具

详细要求以所选分支的 [`docs/build.md`](https://github.com/FFreshFish/boken/blob/main/docs/build.md) 和 [`rust-toolchain.toml`](https://github.com/FFreshFish/boken/blob/main/rust-toolchain.toml) 为准。现有文档要求 Node.js 22、npm、固定 Rust 工具链、Xray 源码 `.go-version` 指定的精确 Go 版本，以及 Zig 0.16。运行 PostgreSQL 集成测试还需要 Docker；控制面跨平台编译可能需要额外链接器。

完整构建应在满足这些条件的构建环境中执行。不要把仅完成前端构建视为完成 Console 构建。

## 构建源码

标准发行构建入口：

```sh
cargo build --release --locked -p brocade-console -p brocade-launcher
```

主要输出为 `target/release/brocade-console` 与 `target/release/brocade-launcher`。部署 launcher 时保持二者同目录。项目还提供适用于 x86_64 Linux 构建机的双架构入口：

```sh
python3 scripts/build-release.py --flavor base
```

双架构工具、产物布局和容器扩展版说明见[源码构建文档](https://github.com/FFreshFish/boken/blob/main/docs/build.md)；构建与验证规则见[工程入口](https://github.com/FFreshFish/boken/blob/main/.agents/AGENTS.md)。

## 安装和升级

安装、数据库准备、服务管理及备份步骤见[安装与升级](https://github.com/FFreshFish/boken/blob/main/docs/install.md)和[手动部署](https://github.com/FFreshFish/boken/blob/main/docs/manual-deployment.md)。安装器依赖完整发行包中的二进制、平台标识和校验文件，不应只下载一个 `install.sh` 就执行。

本次建立独立仓库未发布新的 boken 发行包。源文档中指向 `akiasprin/brocade/releases` 的下载示例获取的是上游发行物，不包含 boken 功能分支的新增改动。需要这些改动时，应选择对应分支构建源码；未来发布的 boken 包以 [boken Releases](https://github.com/FFreshFish/boken/releases) 为准。

部署 Sub-Store 分支涉及数据库迁移。升级前备份数据库，按分支文档执行迁移；不删除迁移回执或改写已发布迁移的 checksum。完整的[功能条件与迁移说明](https://github.com/FFreshFish/boken/blob/feature/substore-sync/docs/users.md#sub-store-后端同步)应与构建版本一起阅读。
