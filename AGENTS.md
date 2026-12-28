# Snap.Hutao.Extended.Static 发布约定

通用的任务分派、文件写入边界、接口联动和交接要求见[工程手册](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Docs/blob/main/docs/zh/development/engineering/index.md)及[开发与 Agent 协作规范](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Docs/blob/main/docs/zh/development/engineering/collaboration.md)。在多仓工作区可直接读取同级 Docs 仓库中的 `docs/zh/development/engineering/`。本仓库工作见[分发与发布维护](https://github.com/SnapHutaoExtended/Snap.Hutao.Extended.Docs/blob/main/docs/zh/development/engineering/delivery.md)。

- 本仓库维护正式二进制发布入口及 SHA-256。操作 Release 前确认发版权限、目标提交、签名包、Windows Sandbox 结果及更新说明。
- 验证 GitHub 与 R2 文件内容一致。发布后以匿名方式校验下载、续传和完整哈希，再切换使用该文件的版本清单。
- README 与对应 Release 使用相同版本和散列。保留可正常使用的历史版本及更正记录。
