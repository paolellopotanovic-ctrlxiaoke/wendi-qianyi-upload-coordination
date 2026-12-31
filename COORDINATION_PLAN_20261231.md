# WendyProject 多机器备份协同分工（qianyi）

更新时间：2026-12-31 UTC  
根目录：`/inspire/ssd/project/sais-lifescience/public/zqlin/wendiproject/`

## 目标与原则

- 处理数据、代码、配置、评测结果、审计、图表和 checkpoint 必须保留。
- 原始数据库与可重新下载的原始坐标不重复上传，使用 manifest、来源版本、处理脚本和 SHA-256 复现链替代。
- 每个项目按独立 ModelScope 仓库分片，机器之间不得写同一仓库同一路径。
- 上传前读取远端文件清单。远端同 SHA 对象直接记为 `remote_reused`，不重复传输。
- 每台机器在自己的项目目录写 `MACHINE<n>_STATUS.json`、`MACHINE<n>_UPLOAD_RECEIPTS.jsonl`、`MACHINE<n>_SOURCE_INVENTORY.jsonl`。

## 仓库与机器分工

| 项目 | ModelScope 仓库分片 | 机器 1（本机） | 机器 2 | 机器 3 | 备注 |
|---|---|---|---|---|---|
| RNA | `RNA1`, `RNA2`, `RNA3`（以账号实际仓库名为准） | 认领待分配 | 待认领 | 待认领 | 处理数据、训练配置、checkpoint 分片上传 |
| circRNA | `circRNA`, `circRNA2`, `circRNA3` | 待认领 | 待认领 | 待认领 | 已有协同记录可参考 `_publication_backup_coordination_20261231/circRNA/` |
| PsiBind | `psib` 及账号下的结合类分片（如 `结合1/结合2/结合3`） | 待认领 | 待认领 | 待认领 | 以 ModelScope 实际仓库 ID 为准，不新建同名重复仓库 |
| **FMO** | **`xinshixiaojie/FMO`** | **已认领** | 不并写本仓库 | 不并写本仓库 | 代码、处理清单、审计结果、报告、可恢复 checkpoint |
| 变构 | 账号下唯一变构仓库 | 待认领 | 待认领 | 待认领 | 记录实际仓库 ID 后再上传 |
| IDR | `xinshixiaojie/idr` | 待认领 | 待认领 | 待认领 | 继续复用现有 IDR 上传回执和远端 SHA |

> 仓库名不确定时，先用 ModelScope `list_repos(owner='xinshixiaojie', repo_type='dataset')` 读取实际 ID，再把结果写入 `REPO_REGISTRY.json`。不要凭空创建第二份仓库。

## 机器 1 当前认领：FMO

- 本地源：`/inspire/ssd/project/sais-lifescience/public/zqlin/wendiproject/FMO`
- 相关历史与服务器归档：`FMO-core/`, `FMO_server/`, `FMO_experiments/`, `QFAN-v10/`, `QFAN-v11/`, `QFAN-v12/`
- ModelScope：<https://www.modelscope.cn/datasets/xinshixiaojie/FMO>
- 远端前缀：`FMO_20261231/`
- 本机写入前缀：`FMO_20261231/02_processed/`
- 已知远端复用对象：`FMO_20261231/01_checkpoints/v16/qfan16-training-{30,60,standard}.zip`
- 已提交：FMO 主包 5,557 个处理文件、约 522.7 MB，以及 FMO-core 110 个文件。上传缓存位于本机 `/tmp/fmo_FMO_upload_cache.json` 和 `/tmp/fmo_FMO-core_upload_cache.json`。
- FMO_server 只上传源码、报告、审计和可恢复数据，排除 `scratch/`, `envs/`, `conda_pkgs/`, `downloads/`, `__pycache__/` 等可再生成缓存。
- FMO_experiments 只上传处理输出、指标、脚本和 manifest，排除原始坐标输入与失败缓存。

## 统一交接字段

每个机器至少提交以下文件到自己的项目目录：

1. `MACHINE<n>_STATUS.json`：开始/结束时间、仓库、远端前缀、文件数、字节数、已复用数、失败数。
2. `MACHINE<n>_UPLOAD_RECEIPTS.jsonl`：每个对象的本地路径、远端路径、大小、SHA-256、状态（`uploaded` 或 `remote_reused`）。
3. `MACHINE<n>_SOURCE_INVENTORY.jsonl`：原始来源、处理脚本、处理后文件、版本和排除理由。
4. `REMOTE_VERIFICATION.json`：上传后重新读取远端树并核对 SHA/大小。

## 不得遗漏的内容

- 当前可直接训练的特征、图、标签、分片和索引。
- 训练/验证划分、随机种子、超参数、loss、推理配置和环境锁定文件。
- 所有已发布与候选 checkpoint，包含 `.pt`, `.ckpt`, `.npz`, `.safetensors`, `.zip` 及其 SHA 文件。
- 论文表格、图、统计检验、审计账本、失败记录和恢复脚本。
- 对原始数据不上传的项目，必须上传来源 manifest、处理代码、下载版本和 SHA-256。

## 冲突处理

若发现同一远端路径由其他机器占用，停止写入该路径，将本机对象改到 `machine1/` 子目录并在状态文件中记录冲突。禁止删除远端文件，禁止 `sync_remote_repo=True`。
