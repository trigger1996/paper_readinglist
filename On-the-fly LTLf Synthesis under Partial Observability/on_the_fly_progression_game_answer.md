# On-the-fly Progression 与 Reachability Game 的理解整理

## 核心结论

不是“随机地去找”。更准确地说：

$$
\textbf{on-the-fly 不是 blind search，而是 goal-directed game solving。}
$$

它的效率要求仍然存在，只是它不要求**预先构造完整状态空间**。目标状态也不是完全不知道；目标由 $fp$ 返回的 accepting flag $b=\top$ 或 accepting terminal 给出。只是你不提前枚举所有状态，而是在递归求解中遇到目标时立即知道。

---

## 1. 目标状态其实是知道的

在 LTLf progression 里，每次计算：

$$
fp(s,w)=(s',b)
$$

或在 partial observation 下：

$$
fpObs(s,w_o)=(s',b).
$$

其中：

$$
b=\top
$$

表示：**当前这条 transition 可以接受，可以终止**。

所以目标不是“找到了才知道它是不是目标”，而是每次展开 transition 时，$fp$ 会告诉你：

$$
\text{这条边是否已经满足 specification。}
$$

在 MTDFA 里，这对应 accepting terminal / accepting transition。论文中 terminal $(\alpha,b)$ 中的 $\alpha$ 是目标状态，$b$ 表示是否可以停止；accepting terminal 是 reachability game 的 target。

所以目标可以理解为：

$$
\boxed{
\text{目标}=\{(s,w)\mid fp(s,w)=(s',\top)\}
}
$$

而不是必须提前知道所有目标状态集合。

---

## 2. 不是随机找，而是按 game 量词找

Mealy 情况下，当前状态 $s$ 的 winning 判断是：

$$
\operatorname{Win}(s)
=
\forall i\in\mathbb{B}^{I},
\exists o\in\mathbb{B}^{O}:
\left[
b=\top
\vee
\operatorname{Win}(s')
\right],
$$

其中：

$$
(s',b)=fpObs(s,i\sqcup o).
$$

所以它不是随机试 $i,o$，而是有明确逻辑结构：

1. 对环境输入 $i$：必须全部考虑；
2. 对系统输出 $o$：只需要找到一个能赢的；
3. 如果某个 $o$ 直接让 $b=\top$，这一支成功；
4. 如果 $b=\bot$，就递归检查 $s'$ 是否 winning；
5. 如果所有 $o$ 都不行，则当前 $i$ 下失败；
6. 只要某个 $i$ 无法应对，则当前状态 losing。

所以“只展开需要的 successor”不是随便跳，而是利用：

$$
\forall i,
\exists o
$$

的结构剪枝。

---

## 3. 效率有没有要求？

有，只是不是“最优性”意义上的效率。

这里有两类效率要区分。

### 3.1 算法运行效率

这个当然有要求。on-the-fly 的目的就是减少构造无用状态，提高求解效率。

比如 Example 1 里，如果已经发现：

$$
\Psi \xrightarrow{i=0,o=0} \psi_2
$$

并且证明：

$$
\operatorname{Win}(\psi_2)=\top,
$$

那么对于 $i=0$，就不必再展开：

$$
\Psi \xrightarrow{i=0,o=1} \psi_1.
$$

因为系统只需要一个可行输出 $o$。

这提升的是**求解器运行效率**。

### 3.2 策略最优性

这个不一定保证。

也就是说，算法保证：

$$
\text{找到一个 winning controller}
$$

但不一定保证：

$$
\text{最少步数、最小 controller、最小代价。}
$$

除非你额外定义优化目标，比如：

$$
\min \text{ completion time}
$$

或者：

$$
\min \text{ number of states}.
$$

这篇文章主要解决的是 realizability / synthesis，而不是 cost-optimal synthesis。

所以：

$$
\boxed{
\text{它追求求解效率，但不保证策略最优性。}
}
$$

---

## 4. “只有找到了才知道状态”这句话有一半是对的

对的部分是：

$$
\text{on-the-fly 不提前知道所有 reachable states。}
$$

状态是通过 $fp$ 或 $fpObs$ 逐步生成的。

比如从：

$$
s_0=\Psi
$$

出发，只有当你计算：

$$
fpObs(\Psi,i=0,o=0)
$$

时，才知道这个 successor 是：

$$
\psi_2.
$$

只有当你计算：

$$
fpObs(\Psi,i=0,o=1)
$$

时，才知道这个 successor 是：

$$
\psi_1.
$$

所以状态空间确实是“边走边生成”。

但是不对的部分是：

$$
\text{不是生成出来以后才模糊判断目标。}
$$

因为每次 $fpObs$ 返回：

$$
(s',b)
$$

时，$b$ 直接告诉你当前 transition 是否 accepting。

所以你在生成 successor 的同时就知道：

$$
\text{这条边是否已经到达可接受终止点。}
$$

---

## 5. Example 1 中不是随机找，而是有策略地找

从：

$$
s=\Psi
$$

开始。

Mealy 下，必须考虑两个环境输入：

$$
i=0,
\qquad
 i=1.
$$

### 5.1 对 $i=0$

系统尝试一个输出，比如：

$$
o=0.
$$

计算：

$$
fpObs(\Psi,i=0,o=0)=(\psi_2,\bot).
$$

不是目标，因为：

$$
b=\bot.
$$

但继续递归检查：

$$
\operatorname{Win}(\psi_2).
$$

在 $\psi_2$ 里，只要让：

$$
i\vee o=1
$$

即可。系统可以选：

$$
o=1.
$$

那么无论环境给：

$$
i=0
$$

还是：

$$
i=1,
$$

都有：

$$
i\vee o=1.
$$

所以：

$$
fpObs(\psi_2,i,o=1)=(tt,\top).
$$

于是：

$$
\psi_2
$$

是 winning。

因此对于 $i=0$，选择 $o=0$ 是可以的。

### 5.2 对 $i=1$

系统可以选：

$$
o=1.
$$

计算：

$$
fpObs(\Psi,i=1,o=1)=(tt,\top).
$$

直接目标，成功。

于是策略可以是：

$$
\begin{cases}
 i=0: & o=0,\text{ 转到 }\psi_2,\\
 i=1: & o=1,\text{ 直接接受}.
\end{cases}
$$

这不是随机，而是在每个 $i$ 下找一个能够满足递归 winning 条件的 $o$。

---

## 6. On-the-fly 的真实含义

### 6.1 传统方法

先构造整个图：

$$
S,\delta,T
$$

然后在图上求：

$$
\operatorname{Win}(S).
$$

也就是：

$$
\text{完整 belief-state DFA}
\rightarrow
\text{reachability game solving}.
$$

### 6.2 On-the-fly 方法

从初始状态开始：

$$
s_0=\Psi.
$$

当需要判断某个分支时才计算：

$$
(s',b)=fpObs(s,i,o).
$$

如果：

$$
b=\top,
$$

直接成功。

如果：

$$
b=\bot,
$$

才递归判断：

$$
s'.
$$

如果某个状态已经被证明 winning / losing，就缓存起来，下次直接用。

所以它是：

$$
\boxed{
\text{边生成状态，边做 reachability game 的 fixed-point / recursive solving。}
}
$$

---

## 7. 和 DES 里的可达性类比

在 DES 里，如果你有显式 automaton：

$$
G=(Q,\Sigma,\delta,q_0),
$$

你可以直接知道所有 $Q$。

但在这里，$Q$ 没有提前列出来，而是隐式定义为：

$$
Q=\operatorname{ReachB}(\Psi).
$$

其中每个状态通过：

$$
fpObs
$$

生成。

也就是说：

$$
q_0=\Psi,
$$

$$
q_{k+1}=\pi_1(fpObs(q_k,w_o)).
$$

所以状态空间是“隐式自动机”。on-the-fly 就是在这个隐式自动机上求 game。

---

## 8. 最关键的回答

你的理解可以修正为：

$$
\boxed{
\text{不是随机找，而是按 }\forall i\exists o\text{ 的 game 结构有目的地搜索。}
}
$$

$$
\boxed{
\text{目标不是完全未知，而是由 }fp/fpObs\text{ 的 }b=\top\text{ 在线判定。}
}
$$

$$
\boxed{
\text{状态确实不是预先全部知道，而是通过 progression 按需生成。}
}
$$

$$
\boxed{
\text{on-the-fly 提高的是求解效率；若无额外优化目标，不保证最短/最优策略。}
}
$$

