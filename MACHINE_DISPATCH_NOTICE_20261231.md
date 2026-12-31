# 机器上传调度正式通知

生成时间：2026-12-31T05:44:32.690609+00:00
读取入口：`qianyi/MACHINE_DISPATCH_NOTICE_20261231.md`

这是当前所有上传机器的统一执行口径。各机器开始工作前必须先读取本文件、`ACCOUNT_REPO_MATRIX_20261231.md`、`UPLOAD_SHARD_ALLOCATION_20261231.md` 和 `GLOBAL_UPLOAD_STATUS_20261231.md`。

## 机器认领

| 机器 | 项目 | 账号/仓库 | 写入前缀 | 状态要求 |
|---|---|---|---|---|
| machine1 | FMO | `xinshixiaojie/FMO` | `FMO_20261231/02_processed/machine1/` | 已认领，主包和 FMO-core 已上传 |
| machine2 | RNA/circRNA/PsiBind/IDR | `wuwangwansui/rna2`, `circlrna2`, `psibi`, `idr2` | `project/20261231/machine2/` | 只写自己认领的前缀 |
| machine3 | RNA/PsiBind | `wuwangwansui/rna3`, `psib2` | `project/20261231/machine3/` | 只写自己认领的前缀 |
| machine4/补缺 | RNA/circRNA/PsiBind | `weierlitesaigao/rrna`, `circlernaa`, `psibindd` | `project/20261231/machine4/` | 优先补空仓和缺口 |
| IDR补缺 | IDR | `wuwangwansui/idr2` | `IDR/20261231/machine<n>/` | 不写账号一主仓同一路径 |

## 必须上传的内容

- 处理后的特征、图、标签、索引和分片。
- 训练/验证划分、配置、环境锁定和处理脚本。
- checkpoint、权重、离线包及 SHA-256。
- 指标、图表、审计、失败记录、恢复脚本和论文材料。
- 原始坐标不重复上传，但必须保留来源 manifest、下载版本和处理链。

## 上传规则

1. 先读取远端树并按 SHA-256 去重，已有对象只登记 `remote_reused`。
2. 每台机器只写自己的仓库和前缀，禁止删除远端文件，禁止 `sync_remote_repo=True`。
3. 小文件先打包成大归档，附 `MANIFEST.json`、`SHA256SUMS` 和恢复脚本。
4. 单仓库最多 4 个 worker，账号调度上限 400 commits/hour。
5. 遇到 429 立即停止该账号提交，等待 Retry-After，不要循环重试。
6. 每台机器必须写 `MACHINE<n>_STATUS.json`、`SOURCE_INVENTORY.jsonl`、`UPLOAD_RECEIPTS.jsonl`、`REMOTE_VERIFICATION.json`。
7. 跨账号镜像必须额外写 `MIRROR_OF.json`，记录源仓库、源路径和 SHA。

## 当前缺口

- `wuwangwansui/rna2` 仍需补传。
- `weierlitesaigao/rrna` 仍需补传。
- FMO 的 server/experiment 精选归档在账号一限额窗口恢复后提交。

完成后将状态文件写回本目录，不要只在聊天中报告。
