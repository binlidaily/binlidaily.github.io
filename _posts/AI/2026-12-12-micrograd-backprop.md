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

## 一次 backward，为什么能算出两个参数的梯度？

**一次指从损失出发，按依赖顺序反向走完一遍计算图。** 前向时先有预测，后有损失。反向时要先知道预测对损失的影响，才能算出权重和偏置各自对损失的影响。

把预测拆成两步，先算乘积 m = w × 2，再算预测 p = m + b。下图从上往下读，每个节点里的 grad 都表示损失对这个节点的导数。

<style>
.bp-tree{background:#f3f7fa;color:#183751;text-align:center;padding:18px 8px;border-radius:12px;font:16px/1.55 system-ui,sans-serif;margin:22px auto;max-width:570px}
.bp-tree strong{display:block;background:#173b59;color:white;padding:9px 3px;border-radius:8px;width:78%;margin:auto}
.bp-tree small{display:block;font-size:14px;padding:5px 0}
.bp-tree .fork{display:grid;grid-template-columns:1fr 1fr;gap:8px;position:relative;padding-top:17px}
.bp-tree .fork:before{content:"";position:absolute;left:25%;right:25%;top:16px;border-top:2px solid #53728a}
.bp-tree .fork:after{content:"";position:absolute;left:50%;top:0;height:16px;border-left:2px solid #53728a}
.bp-tree .fork strong{background:#cceee5;color:#104e43;width:100%}
.bp-tree .fork b{display:block;background:#dbe8f4;padding:8px 0;border-radius:8px}
</style>

<div markdown="0" class="bp-tree" role="img" aria-label="从损失梯度一开始，经过平方和减法得到预测梯度负八。加法传给乘积和偏置各负八，乘积再乘输入二得到权重梯度负十六。">
<strong>① 损失 L = e²<br>L.grad = 1</strong>
<small>↓ 平方求导，乘以 2e = −8</small>
<strong>② 误差 e = p − 6<br>e.grad = −8</strong>
<small>↓ 减去常数，乘以 1</small>
<strong>③ 预测 p = m + b<br>p.grad = −8</strong>
<div class="fork">
<div><small>↓ 加法 × 1</small><b>④ 乘积 m = w × 2<br>m.grad = −8</b><small>↓ 乘以输入 2</small><strong>⑤ 权重 w<br>w.grad = −16</strong></div>
<div><small>↓ 加法 × 1</small><strong>④ 偏置 b<br>b.grad = −8</strong></div>
</div>
</div>

**看图里的两个 ④。** 加法的两个输入各增加 0.001，单独看都会让预测增加 0.001。所以加法把同一个 −8 完整传给两边。右边已经到达偏置，左边还要经过乘法，得到 −8 × 2 = −16。两条路共用了前面三步的结果。

### 如果两条路又遇到同一个参数呢？

假设 t = 2w，最后算 L = t² + t。取 w = 1，得到 t = 2。此时 t 在平方项里贡献了 2t = 4，在直接相加的那一项里又贡献了 1。要等两份贡献都到齐，才能用 t.grad = 4 + 1 = 5 继续往回算，得到 **w.grad = 5 × 2 = 10**。如果只收到第一份就往回传，会误算成 8。

这就是 micrograd 里两段代码配合的原因。每个运算用 `+=` 累加贡献，`backward()` 按**逆拓扑顺序**处理节点，也就是先处理用到 t 的所有运算，再让 t 把合计的梯度传给自己的输入。互不依赖的分支可以交换先后。[查看反向遍历源码](https://github.com/karpathy/micrograd/blob/master/micrograd/engine.py#L49-L65)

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
    loss.backward()               # 按依赖顺序反传一次
    print(w.grad, b.grad)         # 第一轮输出 -16.0 和 -8.0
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
