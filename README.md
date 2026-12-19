# 黄文生 · 性能工程

面向高并发系统的性能与可靠性实践。这里发布的每个数字都带测量条件——机器规格、命令、原始采样，可以照着重跑，也可以带着自己的数据来反驳。

- 站点：[chinasvip.com](https://chinasvip.com) — 390 篇实测记录，含基准真值表、症状索引、GPU 与算力账本
- 数据：[perf](https://github.com/willinghuang/perf) — 5 台机器 69 条读数、24 张 GPU 规格、3 个可运行工具，CC BY 4.0
- 规矩：先量再调；脱离测量条件的数字不算数据

关注的方向：P99 长尾与采样误差、线程池与连接池的边界、无 swap 云主机上的内存账、SQLite 与 Redis 的隐性成本、GPU 显存与带宽核算。

---

Performance engineering for high-concurrency systems. Every number I publish ships with the conditions that produced it — machine spec, the exact command, and the raw samples — so it can be re-run and challenged.

Site: [chinasvip.com](https://chinasvip.com) · Dataset: [perf](https://github.com/willinghuang/perf), CC BY 4.0.