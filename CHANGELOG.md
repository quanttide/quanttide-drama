# CHANGELOG

所有显著变更都将记录在此文件中。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)。

---

- 注册 `docs/essay`（quanttide-essay-of-drama-production）：影视制作札记，迁入《先预演后渲染》两段式视频工作流提案（自创意工作渠道）
- 注册 `apps/qtcloud-drama`（qtcloud-drama）：影视制作工作台（量潮影视云），首个 alpha 方向定为前期制作单
- 注册 `data/library`（quanttide-library-of-drama-production）：影视制作图书馆，首个条目秘塔「全民开机」调研（qtcloud-drama studio 主要参考）
- 注册 `data/profile`（quanttide-profile-of-drama-production）：影视制作档案仓，迁入职场言情两章制作档案（剧本、分镜、概念图、镜头）
- 注册 `assets/founder`（quanttide-drama-of-founder）：创始人短剧作品仓骨架
- 中文命名改「影视制作」（原「戏剧制作」是舞台联想，与 AI 短剧/中长剧定位不符）；英文 drama-production 与仓名不变

- `apps/qtcloud-drama` 的 provider 改回 Go：接口与桶布局不变，studio 不改；测试改 `go test`
- 挂载 `apps/qtdrama` → qtdrama（量潮影视业务入口，参考 qtgame；作品与教学资源上架）

## [Unreleased]
- 卸载 `apps/qtdrama` 子模块（仓库移交 quanttide-archive 归档；`drama.quanttide.com` 下线，域名/DNS/OSS 桶已删除）
- 注册 `data/context`（quanttide-context-of-drama-production）：影视制作记忆仓骨架；仓名由 quanttide-context-of-drama 更正
- 注册 `docs/tutorial`（quanttide-tutorial-of-drama-production）：影视制作教程，首个条目 indicator/retention.md（留存率三层：点赞衰减、完播率、跳转率）

- 修订概述定位：戏剧制作＝AI 短剧（含中长剧）剧本、生成、成片、上架与复盘的全过程管理，替换原「剧本、排演、演出与复盘」的舞台口径
- 初始化：量潮戏剧制作 领域第二大脑骨架（README、AGENTS、CHANGELOG、LICENSE）
