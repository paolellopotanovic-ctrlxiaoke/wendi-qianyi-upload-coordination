# 机器心跳、进度和交接指导文件

## 必填身份

machine_name、operator、account、claimed_repositories、claimed_prefixes、claimed_tasks。

## 每 5 分钟心跳字段

```json
{
  "utc": null,
  "machine_name": null,
  "operator": null,
  "account": null,
  "repositories": [],
  "prefixes": [],
  "claimed_tasks": [],
  "planned_files": 0,
  "completed_files": 0,
  "planned_bytes": 0,
  "uploaded_bytes": 0,
  "reused_bytes": 0,
  "instant_speed_MBps": 0.0,
  "mean_speed_MBps": 0.0,
  "workers": 128,
  "last_commit": null,
  "rate_limit_state": "clear",
  "http_429_count": 0,
  "errors": [],
  "eta_minutes": null,
  "status": "queued"
}
```

## 每 30 分钟完整报告

必须说明认领任务、每个仓库的计划/完成文件和字节、已上传/复用/待上传/失败对象、近 5 分钟和全程速度、限流次数、Retry-After、预计完成时间、缺口和是否达到 60 MB/s。

## 接管规则

机器主动释放任务时写 RELEASED.json。机器失联超过 20 分钟时，只能接管没有有效 lock 的分片。接管前读取 tracker 和 receipts，不能从头重传。接管后使用新的 machine<n> 前缀，不覆盖原机器目录。

状态文件是唯一事实来源，聊天只用于提醒。发现限流或速度下降，先写状态，再通知协调目录。
