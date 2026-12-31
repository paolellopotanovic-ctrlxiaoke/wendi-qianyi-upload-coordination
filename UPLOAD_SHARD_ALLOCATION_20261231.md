# 双账号上传分片与限额执行表

## 限额策略

- 每账号每小时最多 500 次 commit。调度上限设为 400 次/小时，预留失败重试空间。
- 每次 commit 尽量接近 256 个文件或 8 MiB 请求预算，禁止单文件逐条 commit。
- 每个仓库最多 4 个并发上传 worker，账号间可并行，单仓库不并发写同一路径。
- 每个机器先做远端 SHA 查询，再上传缺失对象。服务端返回 429 时立即停止该仓库，不重复重试轰炸。
- 任何重试等待使用服务端 `Retry-After`。当前账号一 FMO 观察到约 1,324 秒等待窗口。

## 账号一分片

- `xinshixiaojie/FMO`：机器 1，唯一 FMO 仓库。路径前缀 `FMO_20261231/02_processed/machine1/`，已存在的 `01_checkpoints` 只复用。
- `xinshixiaojie/rna`：RNA 主分片。只接收 machine1 认领的 RNA1 数据。
- `xinshixiaojie/cirRNA`：circRNA 主分片。只接收 machine1 认领的 circRNA 数据。
- `xinshixiaojie/psib`：PsiBind 主分片。只接收 machine1 认领的结合1 数据。
- `xinshixiaojie/idr`：IDR 主分片。只接收 machine1 认领的数据。

## 账号二分片

- `wuwangwansui/rna2`：RNA machine2 分片，路径 `RNA/20261231/machine2/`。
- `wuwangwansui/rna3`：RNA machine3 分片，路径 `RNA/20261231/machine3/`。
- `wuwangwansui/circlrna2`：circRNA machine2 分片，路径 `circRNA/20261231/machine2/`。
- `wuwangwansui/psibi`：PsiBind machine2 分片，路径 `PsiBind/20261231/machine2/`。
- `wuwangwansui/psib2`：PsiBind machine3 分片，路径 `PsiBind/20261231/machine3/`。
- `wuwangwansui/idr2`：IDR machine2/3 分片，必须再按 `machine2/`、`machine3/` 子目录隔离。

## 交付与去重

每个分片必须同时交付 `SOURCE_INVENTORY.jsonl`、`UPLOAD_RECEIPTS.jsonl`、`REMOTE_VERIFICATION.json` 和 `MIRROR_OF.json`。`MIRROR_OF.json` 只在跨账号镜像时出现，记录原仓库、原路径、SHA-256 和镜像原因。没有该文件的跨账号重复对象视为错误。

## 账号三 `weierlitesaigao`

- `circlernaa`：circRNA machine3/4 补缺分片，前缀 `circRNA/20261231/machine<n>/`。
- `psibindd`：PsiBind 补缺分片，前缀 `PsiBind/20261231/machine<n>/`。
- `rrna`：RNA machine4/补缺分片，前缀 `RNA/20261231/machine4/`。

账号三不得接收 FMO 或 IDR 主数据，避免项目混仓。
