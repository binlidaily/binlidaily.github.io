---
layout: post
title: "反向传播之后，权重到底怎么变？"
subtitle: "Zero to Hero 第一课 · 用两个参数手算一轮训练"
tags: [神经网络, micrograd, 反向传播]
author: 思成言
permalink: /micrograd-backprop/
---

给模型一个数字 2，希望它输出 6，它却只猜了 2。我们知道它少猜了 4，可模型里有两个能调的数：权重 **w** 和偏置 **b**。该调哪个？各调多少？把这一轮算完，训练代码里的 `backward()` 和参数更新就都能读懂了。

## 先向右读图：损失从哪里来？

模型只有一个公式：**预测 = w × 输入 + b**。先设 w = 1，b = 0。用平方误差衡量这次预测有多差，猜高或猜低都会得到正的损失。

<style>
.bp-flow{display:flex;align-items:center;flex-wrap:wrap;gap:.5em;margin:1em 0}.bp-flow b,.bp-box{padding:.7em .9em;border-radius:8px;background:#e8f2fb;color:#19354a}.bp-flow b:last-child{background:#fff0d9;color:#654019}.bp-box{margin:1em 0}.bp-box output{display:block;font-weight:bold;margin-top:.6em}.bp-box input{width:100%}
</style>
<div markdown="0" class="bp-flow" aria-label="前向计算图">
<b>输入 2</b> → <b>预测 1 × 2 + 0 = 2</b> → <b>误差 2 − 6 = −4</b> → <b>损失 (−4)² = 16</b>
</div>

## 倒着读：同一个误差，为什么产生两个梯度？

先看平方这一步。误差是 −4，平方函数在这里的斜率是 2 × (−4) = **−8**。它的意思是：如果预测增加 0.001，损失大约会减少 0.008。想验证它，把 −3.999 平方，得到 15.992001，确实比 16 少了约 0.008。

接下来从预测处分成两条路。想象只拨动一个参数，另一个保持原值：

<div markdown="0" class="bp-flow">
<b>损失对预测：−8</b> → <b>走向 w：预测随 w 以 2 倍变化</b> → <b>w.grad = −16</b>
</div>
<div markdown="0" class="bp-flow">
<b>损失对预测：−8</b> → <b>走向 b：预测随 b 等量变化</b> → <b>b.grad = −8</b>
</div>

这就是**链式法则**：沿一条路径，把每一步的斜率相乘。如果同一个参数通过几条路径影响损失，还要把各条路径的贡献相加。例如 y = w × w，当 w = 3，左右两个位置各贡献 3，合起来梯度是 6。micrograd 的反传规则因此用 `+=` 累加贡献。[micrograd 引擎源码](https://github.com/karpathy/micrograd/blob/master/micrograd/engine.py)

## 真正改参数的是哪一行？

执行完 `loss.backward()`，此刻 **w 仍等于 1，b 仍等于 0**。现在我们知道该往哪边走了。选学习率 0.05，用同一轮算出的梯度更新每个参数：

**新参数 = 旧参数 − 学习率 × 这个参数的梯度**

| 参数 | 旧值 | 梯度 | 实际改变量 | 新值 |
|---|---:|---:|---:|---:|
| w | 1 | −16 | −0.05 × (−16) = +0.8 | 1.8 |
| b | 0 | −8 | −0.05 × (−8) = +0.4 | 0.4 |

再向右算一遍：预测 **1.8 × 2 + 0.4 = 4**，损失 **(4 − 6)² = 4**。下一轮从这个新位置出发，此时误差是 −2，所以两个梯度也会重新算成 −8 和 −4。

### 亲手调一次学习率

下面每次都从相同的初值出发，只更新一次。先试 0.10，再试 0.25：观察预测什么时候刚好落在 6，什么时候越过目标，反而比原来猜得更远。

<div markdown="0" class="bp-box">
<label for="bp-rate">学习率</label><input id="bp-rate" type="range" min="0" max="0.25" step="0.01" value="0.05"><output id="bp-result" for="bp-rate">0.05 → w = 1.80，b = 0.40，预测 = 4.00，损失 = 4.00</output>
</div>
<script>
(function () {
  const rate = document.getElementById('bp-rate');
  const result = document.getElementById('bp-result');
  rate.addEventListener('input', function () {
    const lr = Number(rate.value);
    const w = 1 + 16 * lr;
    const b = 8 * lr;
    const prediction = 2 * w + b;
    result.textContent = lr.toFixed(2) + ' → w = ' + w.toFixed(2) + '，b = ' + b.toFixed(2) + '，预测 = ' + prediction.toFixed(2) + '，损失 = ' + ((prediction - 6) ** 2).toFixed(2);
  });
})();
</script>

## 把刚才那一轮翻译成 Python

```python
from micrograd.engine import Value

w, b = Value(1.0), Value(0.0)
parameters = [w, b]
for step in range(2):
    prediction = w * 2 + b
    loss = (prediction - 6) ** 2
    for p in parameters:
        p.grad = 0.0              # 清掉上一轮留在参数里的梯度
    loss.backward()               # 算出这一轮各个参数的梯度
    for p in parameters:
        p.data -= 0.05 * p.grad   # 在这里改参数，下一轮用新值预测
```

课堂后半段把这个循环用到多层神经网络上。每个样本经过多层计算得到预测，多个样本的误差汇总成一个损失。对这个损失调用一次反传，就能给参与计算的每个权重和偏置算出各自的梯度。[第一课训练片段 · 2:01:12](https://www.youtube.com/watch?v=VMj-3S1tku0&t=7272s) · [课堂笔记本](https://github.com/karpathy/nn-zero-to-hero/tree/master/lectures/micrograd)

## 结合 makemore 第三部分：为什么有的参数几乎没动？

**先看梯度能传回来多少。** 字幕约 21:17 讲到激活函数的平坦区域。以 tanh 为例，它的输出如果已经到了 0.999，局部斜率就只有 1 − 0.999² ≈ 0.002。后面传来的梯度即使是 1，穿过这一步也只剩大约 0.002，前面的权重得到的调整信号就很弱。

**再看实际迈了多大一步。** 字幕约 1:37:40 开始比较梯度和参数的量级。一个梯度单独看很难判断大小，乘上学习率才得到更新的幅度。课程把一层权重的更新量标准差除以权重标准差，观察相对尺度。比如 0.002 ÷ 0.2 = 1%，说明这组更新的典型幅度约为这组权重尺度的百分之一。

**复习题**　把训练代码中最后一行更新语句删掉，再训练同一个样本两轮，会看到什么？

<details markdown="0">
<summary>点开核对</summary>
<p>两轮的预测都是 2，损失都是 16，w 的梯度都是 −16。反向传播每轮都正确算出了方向，但权重始终停在 1。训练需要把梯度真正用到参数上，下一轮预测才会变化。</p>
</details>
