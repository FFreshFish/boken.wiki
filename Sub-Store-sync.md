# Sub-Store 自动同步

此功能位于 [`feature/substore-sync`](https://github.com/FFreshFish/boken/tree/feature/substore-sync)，尚未合入 `main`。需要先选择该分支[构建并安装](https://github.com/FFreshFish/boken/wiki/Build-and-install)；本 Wiki 的建立不代表功能已部署或完整集成测试已经通过。

连接器针对 Sub-Store 后端。Console 主动为每位用户创建或更新 Sub-Store 中的订阅来源，来源内容是该用户的订阅 URL；随后由 Sub-Store 拉取并转换节点。它不提供任意订阅转换面板通用的节点正文推送接口。

## 配置前提

- Console 已配置现有的 `BROCADE_SECRET_KEY`，用于密封保存连接目标和认证信息。
- Sub-Store 主机能够访问 Console 的公开订阅入口。
- 准备 Sub-Store 页面中 `api=` 后的完整后端地址。原生后端通过私有路径访问；反向代理需要认证时可配置 Basic Auth。
- Basic Auth 必须通过 HTTPS 使用。连接器验证 HTTPS 证书，且不跟随重定向。

默认仅允许解析到公网地址的目标。同机或私网部署需要管理员在 Console 的 `BROCADE_SUBSTORE_ALLOWED_ORIGINS` 中加入目标的精确 origin，即 scheme、主机和端口，不含路径；多个 origin 用逗号分隔。链路本地、保留、多播及未指定地址仍会被拒绝。示例配置见[功能分支环境变量清单](https://github.com/FFreshFish/boken/blob/feature/substore-sync/console.env.example)。

## 在面板中连接

1. 打开「用户 → 订阅」，点击 Sub-Store 票据卡头并进入「设置」。
2. 填写完整后端地址，根据反向代理要求选择认证方式，保存并检测连接。
3. 发起同步，确认「登记、拉取、转换」三个阶段的结果。
4. 需要持续同步时开启「自动维护」。

每位用户对应独立来源，沿用该用户当前生效的 UUID、全部订阅协议及双栈授权。后续同步更新来源地址与显示名，保留 Sub-Store 中的处理规则和组合订阅；归属校验失败时不覆盖远端来源。

订阅地址包含节点访问凭据，只应交给可信的 Sub-Store 后端；不要将完整地址、认证信息或节点内容贴到公开 Issue。

## 同步状态和记录

只有确认当前用户生效内容已被拉取，且转换返回有效节点列表，三个阶段才全部成功。节点数量是处理后的输出数量，可以为零；结果不代表客户端已经刷新订阅。

开启自动维护后，生效订阅或公开入口变化会触发重新核验，平时每 5 分钟核验一次。停用或到期用户暂停新同步，恢复后重新核验。后台任务不依赖页面持续打开；每条任务最多执行三次，网络失败采用有限退避重试。

点击同步圆环可查看记录、阶段和尝试详情，进行手动重试或停止后续步骤。历史保留 30 天，每位用户最多 1,000 条。日志不保存完整后端地址、UUID、节点正文或认证信息。

「清理远端来源」仅删除已确认归属的来源，并关闭自动维护。「移除连接」删除本地连接秘密并停止维护，保留历史与远端来源。更换目标前如需清理旧目标，应先执行清理。

## API 与升级

接口入口为 `/users/{tenant}/{user}/subscription-connectors/sub-store`，提供配置读取与保存、连接检测、同步、核验、清理以及任务记录操作。普通用户仅能操作本人，管理员受租户作用域约束；只读角色、发布角色和访客不能执行连接器写入操作。

此分支新增迁移 `0006_user_subscription_connectors.sql`，保留此前 `0001–0005` 的原始字节。迁移及 API 的完整行为见[功能分支用户文档](https://github.com/FFreshFish/boken/blob/feature/substore-sync/docs/users.md#sub-store-后端同步)。
