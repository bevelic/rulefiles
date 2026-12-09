# rulefiles

个人维护的代理静态资源仓库，包含 Surge 与 Mihomo 的规则集、模块、覆写、脚本与图标。

## 目录说明

- `surge/` — Surge 规则集、模块、脚本与配置模板
- `mihomo/` — Mihomo 规则集、覆写与配置模板
- `icons/` — 跨端通用策略组与地区图标
- `scripts/` — 规则转换与维护脚本

Bevelic Surge 的额外直连域名维护在 [`direct.list`](surge/rules/direct.list)。每行一个域名：`host.example.com` 只匹配这一台主机，`.example.com` 匹配根域及全部子域。提交到 `main` 后，SublinkPro 会自动校验并发布；Surge 在下次刷新远程规则时使用新版。文件公开，不要添加凭据或仅限内网使用的私有主机名。
