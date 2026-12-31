# 开封旅行指南 · 托管决策

基线为 [部署就绪清单 77c84c5f](https://github.com/cottioverlook/kaifeng-travel-guide/blob/77c84c5f4fc8b061dac0ca432610c988a86a1219/docs/deploy-readiness.md)。只提供选型依据。未注册、绑卡、开通或部署。具体价格、地区、税费与优惠均未核实。

现有版本需要 Next.js 服务进程、持久 SQLite、可写上传目录，以及可在构建阶段读取的已初始化内容库。纯静态托管无法独立承载完整功能。

| 方案 | 与现有代码的适配性 | 预算项目及取舍 |
|---|---|---|
| 单台 Linux VPS，例如 DigitalOcean Droplet | 优先考虑。单实例运行 Next，构建读取隔离副本，运行使用持久绝对路径。数据库放在公开目录外，上传目录挂载到版本目录之外。可自行配置反向代理和 HTTPS。 | 实例计算与系统盘、可选附加盘、备份、超额流量、域名。自行承担系统更新、监控和恢复演练。关注构建时峰值内存。 |
| Render 付费 Web Service 加持久磁盘 | 适合希望减少主机维护的场景。持久盘仅运行时可见，构建及预部署阶段不能读取挂载盘。需另备脱敏且内容一致的构建库，运行时再检查正式库；将上传目录映射到同一持久卷，先验证重启后文件可读。 | 服务实例、持久磁盘、超额流量、独立备份和域名。挂盘限制为单实例，重新发布有短暂停机，需接受维护窗口。 |

两者都要单独估算短信、地图和 AI 的可选调用费用。不能把磁盘快照当成数据库与上传目录一致的备份。上线前按原清单演练恢复。

**Silva 需决定** 是否确实需要公开运行、面向哪个区域、月预算上限、是否愿意自行维护主机、可接受的停机及数据恢复窗口。若只做作品展示，可先保留现有代码与文档，不产生新的托管费用。

官方资料（2026-12-31 复核）：[Droplet 计费](https://docs.digitalocean.com/products/droplets/details/pricing/) · [备份计费](https://docs.digitalocean.com/products/backups/details/pricing/) · [Render 持久盘限制](https://render.com/docs/disks)
