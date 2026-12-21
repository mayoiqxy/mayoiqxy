# 大模型后训练与推理实验

### [**MiniRL**](https://github.com/mayoiqxy/MiniRL)　终局奖励提前了两列

动作掩码为 `0 0 1 1 1 0` 时，回答有三个动作。旧实现用长度减一，把 PPO 的终局奖励写到了列 2，后面的数字拿不到这笔奖励。改为查找最后一个有效列后，奖励落在列 4。

在 100 道加法题上，从同一份 SFT 权重出发，三组种子的平均准确率从 **30.0% 升到 85.7%**。图中每条线连接同一种子修复前后的结果。

![TinyGPT 加法题准确率。种子 42 从 33% 到 90%，43 从 39% 到 91%，44 从 18% 到 76%。](banner.svg)

<details>
<summary>位置回归测试、失败配置与独立的 Qwen 实验</summary>

<p>在仓库根目录运行 <code>python -m pytest -q tests/test_alignment.py</code>。测试用真实分词检查终局奖励是否落在 EOS 上，以及数字位置是否能收到回报。逐轮读数见 <code>evidence/ppo_position.csv</code>。另一套使用奖励模型的 40 轮配置，修正后三个种子最终都为 0%。两组学习率和 KL 系数也不同，无法单独归因给奖励来源。</p>
<p>另一次 Qwen2.5-0.5B-Instruct 的 100 步 LoRA GRPO 实验中，GSM8K 从 548 题答对变为 600 题。运行 <code>python scripts/replay.py</code> 可查看 161 题改对和 109 题改错的分解。只有一次训练，未做格式奖励消融。</p>
</details>

### [**MiniInfer**](https://github.com/mayoiqxy/MiniInfer)　共享 KV 后的五条分歧

520 token 输入、八路各生成 64 token，共享预填让首 token 时延从 319.65 降到 52.66 ms，整组只节省了 276.97 ms。输入缩短到 256 token 时，整组反而慢了 332.01 ms。

<details>
<summary>从第一次数值偏差追到第 30 个输出 token</summary>

<p>原生批量对照有 139/144 条序列一致。检查其中一条时，第一层 K 投影的输入完全相同，写 KV 前的 BF16 投影输出已经出现 0.0078125 的最大绝对差。前 29 个输出一致，第 30 个分别采到 264 和 592。</p>
<p>把独立缓存的预填也改为逐路执行，保持相同解码批形状后，144/144 条序列和对数概率一致。此控制组单独运行，不参与计时。运行 <code>python scripts/replay.py</code> 复算五组中位数，诊断读数在 <code>evidence/divergence.csv</code>。</p>
</details>

### [**BenchForge**](https://github.com/mayoiqxy/BenchForge)　选项轮换带来的权重变化

36 道手写示例中，12 道选择题各轮换四次，形成 72 对作答。选择题占比从三分之一升到三分之二。按变体计分，7B 比 1.5B 高 15.28 个百分点。先按原题平均，差值变为 15.97 个百分点。

<details>
<summary>配对区间与 14 条 JSON 判分用例</summary>

<p>安装仓库依赖后运行 <code>python -m scripts.replay_evidence</code>。按原题聚类抽样，变体等权的差值区间为 [4.17, 28.58] 个百分点，置信水平 95%。该区间仅适用于第一种计分方法。</p>
<p><code>python -m scripts.replay_checks</code> 还会比较两套判分规则。截取对象后检查字段和关键词，会放过重复键和错误类型。改为检查完整输出后，10 个定向负例中误放行数从 8 降到 0，4 个正例均通过。</p>
</details>

### [**EchoMind-Stream-Lab**](https://github.com/mayoiqxy/EchoMind-Stream-Lab)　谁先取消，决定怎样收尾

上游自行取消时，消费者仍在等待，生产者要发一帧错误。用户已经断开时，往满队列里补发结束帧会让清理过程阻塞。这个独立 Python 示例将两条退出路径分开测试。

<details>
<summary>满队列时怎样验证上游已经关闭</summary>

<p>运行 <code>python -m unittest -v</code>。断开用例先消费第一帧，用第二帧填满容量为 1 的队列，让第三次写入阻塞。退出消费上下文后，测试在两秒内检查源生成器的清理标记。七项标准库测试覆盖本地生命周期，未连接实际 HTTP 或推理服务。</p>
</details>
