# ModelScope 双账号仓库矩阵与去重规则

更新时间：2026-12-31 UTC

## 账号一：`xinshixiaojie`

| 项目 | 主仓库 | 机器写入策略 |
|---|---|---|
| RNA | `xinshixiaojie/rna` | 保留已有对象，后续只补缺口 |
| circRNA | `xinshixiaojie/cirRNA`、`circrna-evidence-v6` | 结果与证据按既有前缀分开 |
| PsiBind | `xinshixiaojie/psib` | 训练视图、标签和审计按现有目录 |
| FMO | `xinshixiaojie/FMO` | 机器 1 专责，当前上传前缀 `FMO_20261231/` |
| IDR | `xinshixiaojie/idr` | 复用既有 IDR 远端清单 |
| 其他 | `tixi`, `biangou`, `qingyu`, `fmo-affinity-benchmarks`, `mutiIDR` | 只由对应项目机器负责 |

## 账号二：`wuwangwansui`

| 项目 | 仓库 | 当前用途 |
|---|---|---|
| RNA | `wuwangwansui/rna2`, `wuwangwansui/rna3` | RNA 分片 2、3，禁止写入账号一 `rna` 的同一路径 |
| circRNA | `wuwangwansui/circlrna2` | circRNA 分片 2，按机器认领目录上传 |
| PsiBind | `wuwangwansui/psibi`, `wuwangwansui/psib2` | PsiBind 分片，分别使用 `machine1/`、`machine2/` 或明确任务前缀 |
| IDR | `wuwangwansui/idr2` | IDR 分片 2，保留来源清单和 SHA |

## 严格去重与路由

1. 先读取两个账号的远端树和 SHA-256，再决定上传。远端同 SHA 只写 `remote_reused`，不重复传输。
2. 一个本地源文件只允许有一个“主归档位置”。跨账号镜像必须在 `MIRROR_OF.json` 中写明源仓库、源路径、SHA 和镜像原因。
3. 账号一负责主版本和长期归档。账号二负责并行分片和限流分流，不把账号二当成同一项目的第二份独立数据集。
4. 每个仓库使用固定前缀 `project/version/machine<n>/`，禁止多个机器写同一路径。
5. 不上传可重建的原始坐标和环境缓存。必须上传处理数据、checkpoint、代码、配置、审计、结果、图表、来源 manifest 和处理脚本。
6. 上传完成后各机器提交 `SOURCE_INVENTORY.jsonl`、`UPLOAD_RECEIPTS.jsonl`、`REMOTE_VERIFICATION.json`。总协调只合并清单，不复制大文件。

## 本机（机器 1）当前职责

- FMO 只写 `xinshixiaojie/FMO`，不写账号二仓库。
- 账号二的 RNA/circRNA/PsiBind/IDR 由对应机器按上表负责，本机只在协调目录登记状态。
- 新令牌仅用于账号二授权，不写入任何文件、日志或提交记录。

## 账号三：`weierlitesaigao`

| 项目 | 仓库 | 当前用途 |
|---|---|---|
| circRNA | `weierlitesaigao/circlernaa` | circRNA 分片 3，固定 `circRNA/20261231/machine3/` |
| PsiBind | `weierlitesaigao/psibindd` | PsiBind 分片 4 或补缺片，必须写清 `MIRROR_OF` |
| RNA | `weierlitesaigao/rrna` | RNA 分片 4 或补缺片，固定 `RNA/20261231/machine4/` |

第三账号与前两账号同样执行远端 SHA 去重和每小时 500 commit 上限。令牌只放在进程内存中，不写入协同文件。
