# 灵渠 · 推理通信观测与 RSI 基准

[打开 RSI 实验](https://cyberpunkmatt2099-collab.github.io/lingqu-atlas/#rsi) · [查看集群拓扑](https://cyberpunkmatt2099-collab.github.io/lingqu-atlas/#cluster)

用一组受控案例观察 KV 提交、传输完成、就绪与 Decode 调度。先切换延迟所在阶段，再把其他条件就绪时刻从 4 ms 改为 35 ms，观察通信延迟被其他工作覆盖的情形。

- 时间线实验可将同钟事件送入推理诊断。
- 实验矩阵包含 240 个计划窗口，均未实际运行。
- 预测评分包含 40 个合成样本和两组参考输出。样本用于演示评分方法。
- 在页面下载调研报告与 Python 基准包。运行 `python3 bench.py demo` 可重建示例。
- 工作台还提供 17 组模拟拓扑、UB-Mesh 实验、指标本体和采集字典。

此仓库只包含独立静态站点。导入和计算在浏览器本地完成。请勿将凭据或敏感运行日志粘贴到公开站点。拓扑参考 [Ascend 3D 实验室](https://mengchengtang.github.io/ascend-lab-3d/)，3D 场景在原作者站点打开。研究来源和适用边界见页面内完整报告。
