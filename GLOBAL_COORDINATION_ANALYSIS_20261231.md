# 全项目 ModelScope 协调分析

更新时间：2026-12-31 06:12 UTC

## 结论

当前协调已拆成三个 ModelScope 账号、项目专属仓库和机器专属前缀。FMO 机器 1 的本地上传回执全部完成，账号二 FMO 镜像也收到全部计划批次成功回执。账号二 FMO 的仓库列表接口仍显示 `file_size=0`，这与上传 API 的成功提交回执不一致，属于远端索引传播或列表缓存问题，必须保留为待核验项，不能把它描述成最终远端 SHA 核验完成。

## 账号与仓库

### 账号一 `xinshixiaojie`

- RNA 主仓：`rna`
- circRNA 主仓：`cirRNA`、`circrna-evidence-v6`
- PsiBind 主仓：`psib`
- FMO 主仓：`FMO`
- IDR 主仓：`idr`
- 其他已存在仓库：`tixi`、`biangou`、`qingyu`、`fmo-affinity-benchmarks`

### 账号二 `wuwangwansui`

- RNA：`rna2`、`rna3`
- circRNA：`circlrna2`
- PsiBind：`psibi`、`psib2`
- IDR：`idr2`
- FMO 加速镜像：`FMO`

### 账号三 `weierlitesaigao`

- RNA：`rrna`
- circRNA：`circlernaa`
- PsiBind：`psibindd`

## 机器分工

| 机器 | 项目与仓库 | 责任 |
|---|---|---|
| machine1 | FMO 主仓和账号二 FMO 镜像 | 已完成 FMO 主包、FMO-core、reports、releases、runs、workspace、benchmark 等上传 |
| machine2 | `rna2`, `circlrna2`, `psibi`, `idr2` | 账号二分片，不能写 machine3 路径 |
| machine3 | `rna3`, `psib2` | 账号二分片 |
| machine4/补缺 | `rrna`, `circlernaa`, `psibindd` | 账号三补缺分片 |
| IDR 补缺 | `idr2` | 必须按 machine 子目录隔离 |

## FMO 已完成回执

账号二 `wuwangwansui/FMO` 的上传回执显示：

- FMO：5,520/5,520
- FMO-core：110/110
- FMO_server/reports：264/264
- FMO_server/releases：1,992/1,992
- FMO_server/runs：5,118/5,118
- workspace：39/39
- benchmark：461/461
- original_workbench：3/3
- 失败文件：0
- runs 使用 96 worker，后续 workspace/benchmark 等按 128 worker 执行

主仓 `xinshixiaojie/FMO` 当前列表大小约 2.04 GB。账号二镜像列表接口暂时为 0 字节，虽然上传 API 返回全部批次成功，因此需要后续用远端逐文件树和下载哈希完成最终核验。

## 限额和并发策略

- 每账号服务端观察到的上限是 500 commits/hour。
- 调度上限固定为 400 commits/hour，预留重试空间。
- 单仓库 worker 目标为 4，文件传输可以提高到 96 或 128，但不能把每个文件变成独立 commit。
- 小文件必须打包或使用 `upload_folder` 批次提交。
- 遇到 429 必须熔断该账号，使用 Retry-After，不得循环重试。
- 账号之间可以并行，因为限额按账号隔离。

## 数据去重和完整性

- 远端已有相同 SHA 的对象直接标记 `remote_reused`。
- 跨账号镜像使用 `MIRROR_OF` 记录主仓路径、镜像路径和用途。
- 原始 PDB/SDF/轨迹等可重新下载数据不重复上传，但处理结果、manifest、代码、配置、checkpoint、指标、审计和恢复脚本必须上传。
- 每个机器必须回写 `STATUS`、`SOURCE_INVENTORY`、`UPLOAD_RECEIPTS` 和 `REMOTE_VERIFICATION`。

## 当前阻塞与下一步

1. **账号二 FMO 远端索引核验**：等待列表刷新后，按路径和 SHA 抽样下载核验。不能仅依赖 `file_size=0` 或 commit 返回值。
2. **账号二 `rna2` 和账号三 `rrna` 仍为空仓**：对应机器应优先上传 manifest、处理数据和 checkpoint。
3. **各机器缺少统一回执时，协调状态只能标记进行中**，不能汇总为全项目完成。
4. **FMO 主仓剩余内容**：账号一限额窗口恢复后只上传精选遗漏项，避免重复主包。

统一入口：`qianyi/MACHINE_DISPATCH_NOTICE_20261231.md`。
