---
layout: post
title: 从零手写自动微分：神经网络到底怎么“改参数”？
subtitle: Karpathy Zero to Hero 第 01 课精解：用 80 行 Python 造出 micrograd
tags: [LLM, Karpathy, micrograd, 反向传播, 深度学习]
author: 思成言
comments: true
published: true
css:
  - "/css/course.css"
---

<details class="ink-toc" markdown="0">
  <summary>目录</summary>
  <nav>
    <strong>第 01 课 · micrograd</strong>
    <a href="#为什么先写-micrograd">1. 为什么先写 micrograd？</a>
    <a href="#一个神经元的账本">2. 一个神经元的“账本”</a>
    <a href="#纸墨实验台亲手推演计算图">3. 纸墨实验台：亲手推演</a>
    <a href="#80-行写出-value-引擎">4. 80 行写出 Value 引擎</a>
    <a href="#两个必踩的经典翻车坑">5. 两个必踩的经典翻车坑</a>
    <a href="#41-个参数真的学会了">6. 实测：41 个参数如何降 Loss</a>
    <a href="#本课总结视频与一图复盘">7. 本课总结视频与一图复盘</a>
  </nav>
</details>

<div class="ink-lesson-banner" markdown="0">
  <span>所属路线：<a href="/llm-course/">LLM 系列课程（Karpathy Zero to Hero）</a> · 第 01 / 08 课</span>
  <span class="ink-badge is-teal">含交互实验台 · 总结视频</span>
</div>

写 PyTorch 的时候，我们每天都在敲同一行魔法代码：`loss.backward()`。敲完这一行，模型里几百万甚至几千亿个参数就神奇地知道了“我该往大调还是往小调”。

但这行代码背后到底发生了什么？如果把 PyTorch 拿走，只给你最朴素的 Python，你能不能让一堆随机初始化的数字，**自己找到降低误差的方向**？

这就是 Andrej Karpathy 的 *Zero to Hero* 第一课做的一件事：不碰 GPU，不碰矩阵，只用 **80 行纯 Python** 写出一个叫 `micrograd` 的自动微分引擎。写完它你会发现，哪怕是今天千亿参数的大语言模型，底层让参数更新的那套机制，和这 80 行代码**一模一样**。

<div class="ink-callout" markdown="0">
  <span class="ink-callout-title">本课核心直觉</span>
  <p>反向传播并不是什么神秘黑盒：它只是沿着计算图从终点倒着走回来，按三条小学就能算清的局部规则，把“最终误差对每个参数的敏感度”一路乘回去。</p>
</div>

## 为什么先写 micrograd？ {#为什么先写-micrograd}

学大模型最容易犯的错，是一上来就背 Transformer 架构图和一堆缩写（QKV、RoPE、GQA）。背完之后依然心虚：这些矩阵里的数字到底是怎么“学”出来的？

Karpathy 的思路反过来——**先把“学习”本身的最小闭环拆到裸露无遗**。在 `micrograd` 里，我们连向量和矩阵都不用，所有运算都发生在**单个标量数字**上。因为标量足够简单，你能亲眼盯住每一个节点的值、每一次加法和乘法，看清梯度是怎么诞生的。

## 一个神经元的“账本” {#一个神经元的账本}

我们拿一个最经典的单神经元作为全文锚点：输入是 $x_1 = 2.0, x_2 = 0.0$，权重是 $w_1 = -3.0, w_2 = 1.0$，偏置 $b = 6.8814$，经过激活函数 $\tanh$ 得到输出 $o$。

前向计算很直接：

1. $x_1 \cdot w_1 = 2.0 \times (-3.0) = -6.0$
2. $x_2 \cdot w_2 = 0.0 \times 1.0 = 0.0$
3. 加起来再加偏置：$n = -6.0 + 0.0 + 6.8814 = 0.8814$
4. 过激活函数：$o = \tanh(0.8814) \approx 0.7071$

现在问题来了：**假如我希望输出 $o$ 变大一点，该怎么动 $w_1$、$w_2$ 和 $b$？**

如果把每个节点看作一个“记账本”，它不仅记下前向算出来的值 `data`，还要记下一个数 `grad`——**“如果我把当前节点悄悄增加一点点（比如 $+0.001$），最终输出 $o$ 会跟着变多少？”**

用真实代码跑完一次反向传播，整张计算图长这样：

<figure class="ink-figure" markdown="0">
  <a href="/img/AI/llm-v2/lesson01-micrograd/neuron-graph.svg" target="_blank" title="点击查看高清 SVG">
    <img src="/img/AI/llm-v2/lesson01-micrograd/neuron-graph.svg" alt="单个神经元计算图：前向求值与反向梯度">
  </a>
  <figcaption>图 1：单个神经元的完整计算图（实测数值）。青色为前向求值 <code>data</code>，砖红色为反向传播梯度 <code>grad</code>。</figcaption>
</figure>

盯住这张图里的三个局部细节，你就看懂了整个反向传播：

- **$\tanh$ 节点（缩放器）**：终点 $o$ 对自己的梯度当然是 `1.0`。往回退一步到 $n$，$\tanh$ 的局部导数是 $1 - o^2 = 1 - 0.7071^2 = 0.5$，所以 `n.grad = 0.5`。
- **加法 `+`（路由器）**：加法对两个输入的局部导数都是 `1`，所以它什么也不改，直接把上游的 `0.5` **原样复制分发**给 `sum` 和 `b`，再继续分发给 `x1w1` 和 `x2w2`。
- **乘法 `×`（互换倍率）**：看 `x1 * w1`，上游梯度是 `0.5`。那 `w1` 变一点，影响会被 `x1` 放大，所以 `w1.grad = x1.data × 0.5 = 2.0 × 0.5 = +1.0`；反过来 `x1.grad = w1.data × 0.5 = -3.0 × 0.5 = -1.5`。

<div class="ink-callout is-teal" markdown="0">
  <span class="ink-callout-title">一眼看穿的直觉</span>
  <p>留意左下角的 <code>w2</code>：它的梯度是 <strong>0.00</strong>。为什么？因为它的搭档 <code>x2 = 0</code>，此时不管你怎么拧 <code>w2</code>，乘以 0 之后对输出毫无影响。反观 <code>w1</code> 的梯度是 <code>+1.0</code>，说明只要把 <code>w1</code> 往正方向微调，输出 <code>o</code> 就会立刻变大。</p>
</div>

## 纸墨实验台：亲手推演计算图 {#纸墨实验台亲手推演计算图}

光看静态图还不够过瘾。下面这个实验台把刚才的神经元搬到了浏览器里——你可以拖动权重或输入，然后依次点击**「① 前向计算」→「② 反向传播」→「③ 按梯度更新一步」**，亲眼看看把目标设成 `target = 1.0` 时，梯度如何自动把 `w1` 和 `b` 推向正确方向。

<div id="micrograd-lab" class="ink-lab" markdown="0">
  <div class="ink-lab-head">
    <h3>单个神经元 · 前向与反向单步推演台</h3>
    <span class="ink-lab-tag">LIVE AUTOGRAD</span>
  </div>

  <div class="ink-lab-controls">
    <label>x1 <input type="range" id="mg-x1" min="-3" max="3" step="0.5" value="2"><code id="mg-x1-v">2.0</code></label>
    <label>w1 <input type="range" id="mg-w1" min="-4" max="4" step="0.1" value="-3"><code id="mg-w1-v">-3.0</code></label>
    <label>x2 <input type="range" id="mg-x2" min="-3" max="3" step="0.5" value="0"><code id="mg-x2-v">0.0</code></label>
    <label>w2 <input type="range" id="mg-w2" min="-4" max="4" step="0.1" value="1"><code id="mg-w2-v">1.0</code></label>
    <label>b <input type="range" id="mg-b" min="-2" max="8" step="0.1" value="6.9"><code id="mg-b-v">6.88</code></label>
  </div>

  <div class="ink-lab-actions">
    <button type="button" class="ink-btn is-teal" id="mg-btn-fwd">① 前向计算 (Forward)</button>
    <button type="button" class="ink-btn is-primary" id="mg-btn-bwd">② 反向传播 (Backward)</button>
    <button type="button" class="ink-btn" id="mg-btn-step">③ 朝目标 1.0 更新一步 (lr=0.1)</button>
    <button type="button" class="ink-btn" id="mg-btn-reset">重置初始值</button>
  </div>

  <div id="mg-stage" style="margin-top:12px;overflow-x:auto;"></div>
  <div id="mg-log" class="ink-lab-log" aria-live="polite"></div>
</div>

<script>
(function () {
  const root = document.getElementById('micrograd-lab');
  if (!root) return;

  const state = { x1: 2.0, w1: -3.0, x2: 0.0, w2: 1.0, b: 6.8814, mode: 'bwd', stepCount: 0 };
  const els = {
    x1: root.querySelector('#mg-x1'), w1: root.querySelector('#mg-w1'),
    x2: root.querySelector('#mg-x2'), w2: root.querySelector('#mg-w2'),
    b: root.querySelector('#mg-b'),
    stage: root.querySelector('#mg-stage'), log: root.querySelector('#mg-log')
  };

  function compute() {
    const x1w1 = state.x1 * state.w1;
    const x2w2 = state.x2 * state.w2;
    const sum = x1w1 + x2w2;
    const n = sum + state.b;
    const o = Math.tanh(n);
    const target = 1.0;
    const loss = (o - target) * (o - target);

    // Backprop w.r.t. o (for intuition matching Karpathy's single neuron)
    const go = 1.0;
    const gn = (1 - o * o) * go;
    const gsum = gn;
    const gb = gn;
    const gx1w1 = gsum;
    const gx2w2 = gsum;
    const gx1 = state.w1 * gx1w1;
    const gw1 = state.x1 * gx1w1;
    const gx2 = state.w2 * gx2w2;
    const gw2 = state.x2 * gx2w2;

    // Gradient of loss = (o - 1)^2 w.r.t. o is 2*(o - 1)
    const dLoss_do = 2 * (o - target);
    return {
      x1w1, x2w2, sum, n, o, loss,
      go, gn, gsum, gb, gx1w1, gx2w2, gx1, gw1, gx2, gw2,
      dLoss_dw1: dLoss_do * gw1,
      dLoss_dw2: dLoss_do * gw2,
      dLoss_db: dLoss_do * gb
    };
  }

  function fmt(v) { return (v >= 0 ? '' : '') + v.toFixed(3); }
  function fmtG(v) { return (v > 0 ? '+' : '') + v.toFixed(3); }

  function render() {
    ['x1', 'w1', 'x2', 'w2', 'b'].forEach(k => {
      els[k].value = state[k];
      root.querySelector('#mg-' + k + '-v').textContent = state[k].toFixed(2);
    });
    const r = compute();
    const showG = state.mode !== 'fwd';
    const gText = (v) => showG ? fmtG(v) : '—';
    const gCol = (v) => !showG ? '#a8a296' : (Math.abs(v) < 1e-4 ? '#716e66' : '#9b4f36');

    els.stage.innerHTML = `
      <svg viewBox="0 0 760 250" width="100%" style="max-width:760px;display:block;margin:0 auto;font-family:SFMono-Regular,Menlo,monospace;">
        <g fill="none" stroke="${state.mode==='fwd'?'#2f6b69':'#b9b2a4'}" stroke-width="1.6">
          <path d="M124,48 L190,74"/><path d="M124,104 L190,78"/>
          <path d="M124,164 L190,190"/><path d="M124,220 L190,194"/>
          <path d="M294,76 L356,132"/><path d="M294,192 L356,136"/>
          <path d="M460,134 L516,134"/><path d="M460,214 L516,144"/>
          <path d="M614,134 L650,134"/>
        </g>
        ${[
          {x:12, y:24, lbl:'x1', d:state.x1, g:r.gx1, p:false},
          {x:12, y:80, lbl:'w1', d:state.w1, g:r.gw1, p:true},
          {x:12, y:140, lbl:'x2', d:state.x2, g:r.gx2, p:false},
          {x:12, y:196, lbl:'w2', d:state.w2, g:r.gw2, p:true},
          {x:192, y:52, lbl:'x1·w1', d:r.x1w1, g:r.gx1w1, p:false},
          {x:192, y:168, lbl:'x2·w2', d:r.x2w2, g:r.gx2w2, p:false},
          {x:358, y:110, lbl:'sum', d:r.sum, g:r.gsum, p:false},
          {x:358, y:190, lbl:'b', d:state.b, g:r.gb, p:true},
          {x:518, y:110, lbl:'n', d:r.n, g:r.gn, p:false}
        ].map(nd => `
          <g transform="translate(${nd.x},${nd.y})">
            <rect width="104" height="46" rx="6" fill="${nd.p?'#fffaf3':'#fbfaf7'}" stroke="${nd.p?'#9b4f36':'#24231f'}" stroke-width="${nd.p?1.5:1.1}"/>
            <text x="8" y="18" font-size="11" font-weight="700" fill="${nd.p?'#9b4f36':'#24231f'}">${nd.lbl}</text>
            <text x="96" y="18" text-anchor="end" font-size="11" fill="#2f6b69">${fmt(nd.d)}</text>
            <line x1="0" y1="24" x2="104" y2="24" stroke="#e4ded2"/>
            <text x="8" y="38" font-size="10.5" fill="#716e66">grad</text>
            <text x="96" y="38" text-anchor="end" font-size="11" font-weight="700" fill="${gCol(nd.g)}">${gText(nd.g)}</text>
          </g>
        `).join('')}
        <g transform="translate(652,102)">
          <rect width="96" height="64" rx="7" fill="#24231f"/>
          <text x="48" y="18" text-anchor="middle" font-size="10.5" fill="#eadbd2">o = tanh(n)</text>
          <text x="48" y="38" text-anchor="middle" font-size="14" font-weight="700" fill="#f6f3ed">${r.o.toFixed(4)}</text>
          <text x="48" y="54" text-anchor="middle" font-size="10.5" fill="#e89a7e">Loss ${r.loss.toFixed(4)}</text>
        </g>
      </svg>`;

    if (state.mode === 'fwd') {
      els.log.innerHTML = `<strong>① 前向计算完成：</strong>输出 <code>o = ${r.o.toFixed(4)}</code>，距离目标 <code>1.0</code> 的平方误差 <code>Loss = ${r.loss.toFixed(4)}</code>。此时还未反向传播，各节点梯度尚未知晓。`;
    } else if (state.mode === 'bwd') {
      els.log.innerHTML = `<strong>② 反向传播完成（对输出 o 求导）：</strong><code>w1.grad = ${fmtG(r.gw1)}</code>，<code>w2.grad = ${fmtG(r.gw2)}</code>，<code>b.grad = ${fmtG(r.gb)}</code>。${Math.abs(state.x2) < 1e-6 ? '因为 <code>x2 = 0</code>，此时 <code>w2</code> 的梯度严格为 0。' : '现在 <code>x2 ≠ 0</code>，<code>w2</code> 也分到了梯度！'}`;
    } else {
      els.log.innerHTML = `<strong>③ 已沿负梯度更新第 ${state.stepCount} 步：</strong>参数按 <code>p -= 0.1 * dLoss/dp</code> 移动，当前输出 <code>o = ${r.o.toFixed(4)}</code>，<code>Loss = ${r.loss.toFixed(4)}</code>。可以多点几次观察 <code>o</code> 如何逼近 <code>1.0</code>，同时观察 <code>n.grad</code> 逐渐变小（tanh 进入饱和区）。`;
    }
  }

  ['x1', 'w1', 'x2', 'w2', 'b'].forEach(k => {
    els[k].addEventListener('input', () => {
      state[k] = parseFloat(els[k].value);
      state.mode = 'bwd';
      render();
    });
  });
  root.querySelector('#mg-btn-fwd').addEventListener('click', () => { state.mode = 'fwd'; render(); });
  root.querySelector('#mg-btn-bwd').addEventListener('click', () => { state.mode = 'bwd'; render(); });
  root.querySelector('#mg-btn-step').addEventListener('click', () => {
    const r = compute();
    const lr = 0.1;
    state.w1 = Math.max(-4, Math.min(4, state.w1 - lr * r.dLoss_dw1));
    state.w2 = Math.max(-4, Math.min(4, state.w2 - lr * r.dLoss_dw2));
    state.b = Math.max(-2, Math.min(8, state.b - lr * r.dLoss_db));
    state.stepCount += 1;
    state.mode = 'step';
    render();
  });
  root.querySelector('#mg-btn-reset').addEventListener('click', () => {
    Object.assign(state, { x1: 2.0, w1: -3.0, x2: 0.0, w2: 1.0, b: 6.8814, mode: 'bwd', stepCount: 0 });
    render();
  });
  render();
})();
</script>

## 80 行写出 Value 引擎 {#80-行写出-value-引擎}

明白了规则之后，代码会短得让你吃惊。每个 `Value` 对象只要记住四件事：自己的数值 `data`、梯度 `grad`、父节点 `_prev`，以及一个闭包函数 `_backward`（负责把自己的梯度按局部规则传回父节点）：

```python
import math

class Value:
    def __init__(self, data, _children=(), _op=''):
        self.data = data
        self.grad = 0.0
        self._backward = lambda: None
        self._prev = set(_children)
        self._op = _op

    def __add__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data + other.data, (self, other), '+')
        def _backward():
            self.grad += 1.0 * out.grad
            other.grad += 1.0 * out.grad
        out._backward = _backward
        return out

    def __mul__(self, other):
        other = other if isinstance(other, Value) else Value(other)
        out = Value(self.data * other.data, (self, other), '*')
        def _backward():
            self.grad += other.data * out.grad
            other.grad += self.data * out.grad
        out._backward = _backward
        return out

    def tanh(self):
        t = math.tanh(self.data)
        out = Value(t, (self,), 'tanh')
        def _backward():
            self.grad += (1 - t**2) * out.grad
        out._backward = _backward
        return out

    def backward(self):
        topo, visited = [], set()
        def build(v):
            if v not in visited:
                visited.add(v)
                for c in v._prev:
                    build(c)
                topo.append(v)
        build(self)
        self.grad = 1.0
        for node in reversed(topo):
            node._backward()
```

最精妙的是 `backward()` 里的**拓扑排序（Topological Sort）**：它保证我们一定先算完所有下游节点的梯度，再回头算上游节点——绝不会出现“上游算早了，下游梯度还没传过来”的乌龙。

<details class="ink-fold" markdown="0">
  <summary>进阶数学推导：链式法则与 tanh 求导（可选展开）</summary>
  <div class="ink-fold-body">
    <p>对于复合函数 $L = f(g(x))$，链式法则写成：</p>
    $$\frac{\partial L}{\partial x} = \frac{\partial L}{\partial g} \cdot \frac{\partial g}{\partial x}$$
    <p>在代码里，<code>out.grad</code> 就是上游传来的 $\frac{\partial L}{\partial g}$，每个运算符的 <code>_backward</code> 只需要知道自己这一步的局部导数 $\frac{\partial g}{\partial x}$：</p>
    <ul>
      <li>加法 $g = a + b$：$\frac{\partial g}{\partial a} = 1,\ \frac{\partial g}{\partial b} = 1$</li>
      <li>乘法 $g = a \cdot b$：$\frac{\partial g}{\partial a} = b,\ \frac{\partial g}{\partial b} = a$</li>
      <li>双曲正切 $t = \tanh(n) = \frac{e^{2n}-1}{e^{2n}+1}$：$\frac{dt}{dn} = 1 - t^2$</li>
    </ul>
  </div>
</details>

## 两个必踩的经典翻车坑 {#两个必踩的经典翻车坑}

Karpathy 在课上特意演示了两个新手（甚至老手）都会踩的坑，有意思的是，**这两个坑正好互为因果**：

1. **翻车坑 ①：`_backward` 里写 `=` 而不是 `+=`**
   - 假如你写 `a = Value(3.0); b = a + a; b.backward()`。数学上 $b = 2a$，导数显然应该是 `2.0`。
   - 但如果你在 `__add__` 里写成了 `self.grad = 1.0 * out.grad`，同一变量 `a` 被用到两次时，第二次赋值会**直接覆盖**第一次，算出来的 `a.grad` 变成了 `1.0`——整整丢了一半梯度！
   - 所以多变量链式法则要求：**只要一个节点有多条出边，梯度必须累加（`+=`）**。
2. **翻车坑 ②：忘记在每轮训练前 `zero_grad()`**
   - 正因为上面必须写 `+=`，如果你在训练循环里忘了每次 `loss.backward()` 前把所有参数的 `p.grad = 0.0` 清零，上一轮的旧梯度就会永远留在节点里、和新一轮梯度叠加在一起。
   - 我们在下面 41 参数的小网络上实测了忘记清零的后果：第 2 步到第 3 步，Loss 直接从 `2.7047` **反向弹跳到 `2.9925`**，随后被叠加的巨大梯度强行砸进 `tanh` 饱和区（所有输出卡死在 `±1.0`）。

<div class="ink-callout is-warn" markdown="0">
  <span class="ink-callout-title">记住这条因果链</span>
  <p>因为同一个参数会被计算图多次复用，所以反向传播必须写 <code>+=</code>；正因为写了 <code>+=</code>，所以 PyTorch 里每一轮训练前必须调用 <code>optimizer.zero_grad()</code>。</p>
</div>

## 实测：41 个参数如何降 Loss {#41-个参数真的学会了}

用上面这个 `Value` 类，再套三层极简封装（`Neuron → Layer → MLP`），就能搭出一个 `3 → 4 → 4 → 1` 的多层感知机，一共 **41 个可学习参数**。我们用固定随机种子（`seed=42`）在 4 条样本上实测 25 步梯度下降（学习率 `lr = 0.05`，目标输出 `[1.0, -1.0, -1.0, 1.0]`）：

| 训练步数 | 正常训练（有 `zero_grad`）Loss | 忘记 `zero_grad` 的 Loss | 现象对比 |
| :---: | :---: | :---: | :--- |
| Step 0 | `5.2305` | `5.2305` | 随机初始化起点相同 |
| Step 1 | `2.7047` | `2.7047` | 第一轮尚无历史残留 |
| Step 2 | `1.8460` | **`2.9925` ↑** | 未清零组开始反向震荡 |
| Step 5 | `0.5957` | `0.2183` | 正常组稳步下降；未清零组靠异常大步长猛冲 |
| Step 15 | `0.1353` | `0.0000` | 未清零组已把 `tanh` 砸进饱和死区 |
| Step 24 | **`0.0667`** | `0.0000` | 正常组预测 `[0.864, -0.921, -0.839, 0.888]` 稳健贴近目标 |

没有调任何深度学习框架，仅仅靠 80 行标量自动微分 + 4 步训练闭环（**前向算 Loss → 清零梯度 → 反向传播 → 沿负梯度走一小步**），41 个随机数字就在 25 步内自己学会了拟合目标。

PyTorch 做的事情和它本质上毫无二致，只不过把这里的单个浮点数，换成了能在 GPU 上并行计算的 `Tensor`（张量）。

## 本课总结视频与一图复盘 {#本课总结视频与一图复盘}

如果你刚读完想在 1 分钟内把整节课的画面串起来，可以直接看下面这条配套的纸墨风总结视频：

<div class="ink-video" markdown="0">
  <div class="ink-video-bar">
    <span><strong>本课总结视频</strong> · 纸墨实验室（52 秒动态图解）</span>
    <span class="ink-badge">1080p · 30fps</span>
  </div>
  <video controls preload="metadata" poster="/img/AI/llm-v2/lesson01-micrograd/micrograd-poster.png">
    <source src="/img/AI/llm-v2/lesson01-micrograd/micrograd-summary.mp4" type="video/mp4">
    你的浏览器暂不支持 HTML5 视频。
  </video>
</div>

<figure class="ink-figure" markdown="0">
  <a href="/img/AI/llm-v2/lesson01-micrograd/lesson01-summary.svg" target="_blank" title="点击查看高清 SVG">
    <img src="/img/AI/llm-v2/lesson01-micrograd/lesson01-summary.svg" alt="第 01 课 micrograd 一图总结">
  </a>
  <figcaption>图 2：第 01 课一图总结——保存这张图，以后每次写 <code>loss.backward()</code> 都能立刻回想起背后的计算图。</figcaption>
</figure>

## 参考资料

<ol class="ink-refs">
  <li>Andrej Karpathy, <em>The spelled-out intro to neural networks and backpropagation: building micrograd</em>, Neural Networks: Zero to Hero (Lecture 1).</li>
  <li>Andrej Karpathy, <a href="https://github.com/karpathy/micrograd" target="_blank" rel="noopener">karpathy/micrograd</a> 官方开源代码仓库。</li>
</ol>

---

**下一课预告（Lesson 02 · makemore Bigram）**：现在我们知道了神经网络怎样“改参数”，下一课我们正式让它开始学语言——先用最笨的统计表数出字符频率，再把它改造成单层神经网络，亲眼看懂“猜下一个字”的 Loss 到底是怎么算出来的。
