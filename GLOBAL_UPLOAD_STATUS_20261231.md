# 全局上传调度快照

时间：2026-12-31 05:42 UTC

## 规模

当前三账号已登记 19 个数据集仓库条目，其中 15 个已有非零远端对象，已知远端占用合计约 1.261 TB。目标项目族为 RNA、circRNA、PsiBind、FMO、变构、IDR。

## 机器与仓库分配

- 机器 1：FMO 唯一主仓 `xinshixiaojie/FMO`。主包 5,557 文件和 FMO-core 110 文件已提交，FMO 远端当前约 2.04 GB。剩余 server/experiment 精选归档待限额窗口后批量提交。
- 机器 2：账号二 `rna2`、`circlrna2`、`psibi`、`idr2` 对应分片。
- 机器 3：账号二 `rna3`、`psib2` 对应分片。
- 机器 4/补缺：账号三 `rrna`、`circlernaa`、`psibindd` 对应补缺分片。
- 账号一 `rna`、`cirRNA`、`psib`、`idr` 保留主版本和长期归档。

## 当前空仓与风险

- `wuwangwansui/rna2` 目前远端大小为 0。
- `weierlitesaigao/rrna` 目前远端大小为 0。
- 空仓不是完成标志，必须由对应机器写入清单、处理数据、checkpoint 和回执后再标记 complete。
- 账号一曾触发 500 commit/hour，已改用大批次和归档策略。账号二、三也统一使用 400 commit/hour 调度上限。

## 加速结论

账号之间并行，仓库内部低并发，文件先归档再上传。远端 SHA 复用优先。FMO 不跨项目迁移到 RNA/PsiBind/IDR 仓库。
