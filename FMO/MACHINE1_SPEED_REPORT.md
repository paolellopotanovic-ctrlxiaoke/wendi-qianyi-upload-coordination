# Machine 1 FMO 速度报告

当前测得 `runs` 目录约 1.0 GB 在 299.5 秒内提交，平均约 **3.34 MB/s**，尚未达到 60 MB/s。128 worker 已用于 workspace、benchmark 等目录，但小文件批次和 ModelScope commit 延迟是瓶颈，继续盲目增加 worker 不会绕过账号限流。

达到 60 MB/s 的有效路径是先将小文件归档成 256–512 MiB 大包，再让不同账号分别上传互不重叠的大文件。此报告必须与每 5 分钟心跳一起更新，不能伪报 60 MB/s。
