# Machine 1 · FMO 上传计划

1. `FMO/`：源码、架构文档、审计、处理清单、结果和测试，远端 `FMO_20261231/02_processed/FMO/`。
2. `FMO-core/`：核心源码和发布文档，远端 `FMO_20261231/02_processed/FMO-core/`。
3. `FMO_server/`：报告、运行脚本、环境清单、恢复元数据和 checkpoint。排除可再生环境包、scratch 和下载缓存。
4. `FMO_experiments/`：处理后的图/特征/指标/报告以及生成脚本。原始 PDB/SDF 等由 manifest 指向，不重复上传。
5. `QFAN-v10/v11/v12`：离线包、模型权重、锁文件、报告和 SHA。已有远端相同 SHA 通过缓存复用。

上传完成后必须写入 `MACHINE1_UPLOAD_RECEIPTS.jsonl` 和 `REMOTE_VERIFICATION.json`，并把最终状态更新为 `complete` 或明确列出失败对象。
