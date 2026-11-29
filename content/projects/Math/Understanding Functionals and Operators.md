---
title: Understanding Functionals and Operators
draft: false
created: 2026-11-30 00:46
modified: 2026-11-30 00:49
tags:
  - mathematics
  - functional-analysis
  - statistics
  - machine-learning
---

对一条时间序列取全局均值，得到一个数。取滚动均值，则得到一条新的序列。这两个运算分别提供了一个泛函和一个算子的例子。期望、微分和训练损失也可以从输入与输出的类型来理解。

## 1. Function and Mapping

函数的一般形式为：

$$
f:X\rightarrow Y
$$

其中 $X$ 是定义域（Domain），$Y$ 是陪域（Codomain）。

例如：

$$
f:\mathbb{R}\rightarrow\mathbb{R},\qquad f(x)=x^2
$$

输入一个实数，输出一个实数。

函数也可以接收和返回多项式。令 $\mathcal{P}$ 表示实系数多项式构成的集合，定义：

$$
D:\mathcal{P}\rightarrow\mathcal{P}
$$

$$
D(p)=p'
$$

对于多项式：

$$
p(x)=3x^2+2x+1
$$

有：

$$
D(p)(x)=6x+2
$$

这里，映射的输入是一个完整的多项式，输出也是一个完整的多项式。

## 2. Functional — 泛函

### 2.1 从曲线到数值

取区间 $[a,b]$ 上的连续可微函数空间。

$$
\mathcal{F}=C^1([a,b])
$$

对每个 $y\in\mathcal{F}$，计算其图像的弧长。

$$
L[y]=\int_a^b\sqrt{1+y'(x)^2}\,dx
$$

弧长 $L[y]$ 为每个函数 $y$ 给出一个实数。

$$
L:\mathcal{F}\rightarrow\mathbb{R}
$$

这样的映射称为泛函（Functional）。

例如，在区间 $[0,1]$ 上：

$$
y_1(x)=0
$$

$$
y_2(x)=x
$$

$$
y_3(x)=\sin(2\pi x)
$$

它们对应的曲线长度分别为：

$$
L[y_1]=1
$$

$$
L[y_2]=\sqrt{2}
$$

$$
L[y_3]\approx4.19
$$

泛函 $L$ 将不同的曲线映射为可比较的标量。

### 2.2 泛函是对空间元素的数值描述

从更加一般的角度来看，我们可以用泛函来描述一个空间中元素的某种数值性质。

例如：

| 输入 | 泛函 | 输出 |
|---|---|---|
| 曲线 | 曲线长度 | 实数 |
| 函数 | 定积分 | 实数 |
| 函数 | 最大值 | 实数 |
| 多项式 | 最高非零项的阶数 | 非负整数 |
| 随机变量 | 期望 | 实数 |
| 随机变量 | 方差 | 非负实数 |
| 概率分布 | Shannon Entropy | 实数 |
| 预测函数 | Loss Function | 非负实数 |

多项式的次数也能作为标量输出。

对于非零多项式：

$$
p(x)=\sum_{k=0}^{n}a_kx^k
$$

定义：

$$
\operatorname{deg}(p)=
\max\{k:a_k\neq0\}
$$

则：

$$
\operatorname{deg}:
\mathcal{P}\setminus\{0\}
\rightarrow\mathbb{N}_0
$$

如果将非负整数嵌入实数空间，也可以将它视为一个实值泛函。

这里的映射只定义在非零多项式上。连续性需要指定所用的拓扑。

### 2.3 Expectation and Variance

对于统计学背景的读者，期望与方差可能是最熟悉的泛函。

给定概率空间 $(\Omega,\mathcal{A},P)$，考虑定义在该空间上的随机变量 $X$。

期望为：

$$
\mathbb{E}[X]
=
\int_\Omega X(\omega)\,dP(\omega)
$$

如果将所有可积随机变量视为一个空间 $L^1(P)$，则：

$$
\mathbb{E}:L^1(P)\rightarrow\mathbb{R}
$$

期望将一个随机变量映射为一个实数。

类似地，对于具有有限二阶矩的随机变量：

$$
\operatorname{Var}[X]
=
\mathbb{E}\left[
(X-\mathbb{E}[X])^2
\right]
$$

有：

$$
\operatorname{Var}:L^2(P)\rightarrow\mathbb{R}_{\geq0}
$$

期望描述随机变量的中心位置，方差描述其离散程度。两者都是定义在随机变量空间上的泛函。

我们也可以从概率分布的角度定义泛函。

例如，对于概率分布 $P$：

$$
T(P)=\int_{\mathbb{R}}x\,dP(x)
$$

此时输入是一个概率分布，输出是该分布的均值。

均值、中位数、分位数和方差都可以被理解为 Statistical Functionals。

从样本估计总体均值或分位数，就是在估计未知分布的泛函。

### 2.4 Linear and Nonlinear Functionals

泛函可以是线性的，也可以是非线性的。

如果泛函 $J$ 满足：

$$
J[\alpha f+\beta g]
=
\alpha J[f]+\beta J[g]
$$

则称其为线性泛函（Linear Functional）。

例如，定积分：

$$
J[f]=\int_a^b f(x)\,dx
$$

满足：

$$
J[\alpha f+\beta g]
=
\alpha J[f]+\beta J[g]
$$

因此它是一个线性泛函。

期望同样具有线性性质：

$$
\mathbb{E}[\alpha X+\beta Y]
=
\alpha\mathbb{E}[X]
+
\beta\mathbb{E}[Y]
$$

但是方差不满足线性性质：

$$
\operatorname{Var}(\alpha X+\beta Y)
=
\alpha^2\operatorname{Var}(X)
+
\beta^2\operatorname{Var}(Y)
+
2\alpha\beta\operatorname{Cov}(X,Y)
$$

曲线长度也不是线性泛函。

在线性泛函的基础上进一步引入连续性，就会得到泛函分析中的一个重要概念：连续线性泛函（Continuous Linear Functional）。

对于赋范向量空间 $V$，其所有连续线性泛函构成的空间称为对偶空间（Dual Space）：

$$
V^*=
\{J:V\rightarrow\mathbb{R}
\mid J\text{ is linear and continuous}\}
$$

这里假设 $V$ 为实向量空间；复向量空间则使用复数域。

对偶空间是由作用在原空间元素上的线性数值测量方式构成的空间。

## 3. Operator — 算子

### 3.1 Differentiation as an Operator

算子的输出可以是另一个函数。以微分算子为例。

$$
D=\frac{d}{dx}
$$

对于函数：

$$
f(x)=x^3+2x
$$

应用微分算子：

$$
Df(x)=3x^2+2
$$

输入是一个函数，输出仍然是一个函数。

可以将其写为：

$$
D:C^1([a,b])\rightarrow C([a,b])
$$

注意，输入空间与输出空间不一定相同。

一个连续可微函数的导数是连续函数，但导数未必仍然连续可微。

因此，定义算子时，需要明确其定义域与输出空间。

### 3.2 Rolling Mean as an Operator

时间序列中的 Moving Average 是另一个非常直观的算子。

给定长度为 $T$ 的时间序列：

$$
x=(x_1,x_2,\ldots,x_T)
$$

定义窗口大小为 $w$ 的 Rolling Mean：

$$
(M_wx)_t=
\frac{1}{w}
\sum_{i=0}^{w-1}x_{t-i}
$$

其中：

$$
t=w,w+1,\ldots,T
$$

如果只保留完整窗口，则：

$$
M_w:\mathbb{R}^{T}
\rightarrow\mathbb{R}^{T-w+1}
$$

例如，取 $w=3$：

```text
Original:       2    4    6    8    10

Window 1:      [2    4    6]         → 4
Window 2:           [4    6    8]    → 6
Window 3:                [6    8    10] → 8

Rolling Mean:   4    6    8
```

算子 $M_3$ 将原始时间序列转换为新的时间序列。

实际上，有限时间序列上的 Rolling Mean 可以直接写成矩阵乘法：

$$
M_3=
\frac{1}{3}
\begin{bmatrix}
1&1&1&0&0\\
0&1&1&1&0\\
0&0&1&1&1
\end{bmatrix}
$$

于是：

$$
M_3
\begin{bmatrix}
2\\4\\6\\8\\10
\end{bmatrix}
=
\begin{bmatrix}
4\\6\\8
\end{bmatrix}
$$

这也说明了线性代数与算子理论之间的联系：有限维空间中的线性算子或线性映射，在选定基之后，可以通过矩阵表示。

### 3.3 Feature Engineering as Operators

机器学习中的许多 Feature Engineering 方法都可以自然地表示为算子。

以时间序列为例：

| Operator | Definition | Purpose |
|---|---|---|
| Lag | $(L_kx)_t=x_{t-k}$ | 历史信息 |
| Difference | $(\Delta x)_t=x_t-x_{t-1}$ | 局部变化 |
| Rolling Mean | $(M_wx)_t=\frac{1}{w}\sum_{i=0}^{w-1}x_{t-i}$ | 局部水平 |
| Rolling Maximum | $(R_wx)_t=\max_{0\leq i<w}x_{t-i}$ | 局部峰值 |
| Rolling Std | $(S_wx)_t=\operatorname{Std}(x_{t-w+1:t})$ | 局部波动 |
| Cumulative Sum | $(Cx)_t=\sum_{i=1}^{t}x_i$ | 累积状态 |
| Exponential Moving Average | $y_t=\alpha x_t+(1-\alpha)y_{t-1}$ | 指数衰减的历史信息 |

其中 Lag、Difference、固定窗口的 Rolling Mean 和 Cumulative Sum 都是线性映射。

Rolling Maximum 与 Rolling Std 则是非线性的。

例如，对于两个时间序列 $x,y$：

$$
M_w(\alpha x+\beta y)
=
\alpha M_w(x)+\beta M_w(y)
$$

但是通常有：

$$
R_w(x+y)\neq R_w(x)+R_w(y)
$$

从算子的视角来看，Feature Engineering 可以理解为：选择并组合一系列映射，从原始数据中提取具有预测价值的结构。

### 3.4 Operator Composition

算子可以进行复合（Composition）。

例如，先对销量时间序列进行差分，再计算 Rolling Mean：

$$
z=(M_w\circ\Delta)x
$$

即：

$$
z=M_w(\Delta x)
$$

对应的 Feature Pipeline 为：

```mermaid
flowchart LR
    A[Original Series] --> B[Difference]
    B --> C[Rolling Mean]
    C --> D[Smoothed Change]
```

这里需要考虑算子复合的顺序。

例如，令 $R_2$ 表示窗口大小为 2 的 Rolling Maximum，$\Delta$ 表示一阶差分。

给定：

$$
x=(1,3,2,5)
$$

先计算 Rolling Maximum，再差分：

$$
R_2(x)=(3,3,5)
$$

$$
\Delta(R_2(x))=(0,2)
$$

如果交换顺序：

$$
\Delta(x)=(2,-1,3)
$$

$$
R_2(\Delta(x))=(2,3)
$$

因此：

$$
\Delta\circ R_2
\neq
R_2\circ\Delta
$$

两个算子的复合不一定具有交换性。

这也是为什么即使使用完全相同的一组特征处理方法，不同的 Feature Pipeline 仍然可能产生不同的结果。

## 4. Functional and Operator

泛函可以看作以标量域为陪域的算子。

例如：

$$
A:V\rightarrow W
$$

是一个算子或空间之间的映射。

当输出空间为实数域时：

$$
J:V\rightarrow\mathbb{R}
$$

我们通常称其为泛函。

以时间序列为例，给定：

$$
x=(x_1,\ldots,x_T)
$$

定义：

$$
J(x)=\frac{1}{T}\sum_{t=1}^{T}x_t
$$

这是一个泛函，因为它将完整时间序列映射为一个均值。

定义：

$$
(M_wx)_t=
\frac{1}{w}\sum_{i=0}^{w-1}x_{t-i}
$$

这是一个算子，因为它将完整时间序列映射为另一个时间序列。

两者使用了相同的平均值运算，但具有不同的输入输出结构。

```mermaid
flowchart LR
    A[Time Series] --> B[Global Mean]
    B --> C[Scalar]
    A --> D[Rolling Mean]
    D --> E[New Time Series]
```

进一步来看，Rolling Mean 可以被理解为一组局部泛函的集合。

对每个时点 $t$，定义：

$$
J_t(x)=
\frac{1}{w}\sum_{i=0}^{w-1}x_{t-i}
$$

每一个 $J_t$ 都是一个标量泛函。

将这些泛函组合起来：

$$
M_w(x)=
\begin{bmatrix}
J_w(x)\\
J_{w+1}(x)\\
\vdots\\
J_T(x)
\end{bmatrix}
$$

便构成了 Rolling Mean 算子。

从这个角度看，许多 Feature Engineering 算子实际上就是将一系列局部数值测量组织成新的数据表示。

## 5. Transformation — 变换

Transformation 通常强调对象的表示形式、坐标系统或者所在空间发生了变化。

例如，Fourier Transform：

$$
\mathcal{F}[f](\omega)
=
\int_{-\infty}^{+\infty}
f(t)e^{-i\omega t}\,dt
$$

它将时域函数映射为频域函数。

$$
f(t)\longmapsto\hat{f}(\omega)
$$

对于适当的函数空间，Fourier Transform 是一个线性算子，同时也是一种变换。

之所以使用 Transformation 这个名称，是因为其主要作用是改变信号的表示方式。

原始信号在时域中描述振幅随时间的变化，在频域中则描述信号的频率组成。

类似的例子还包括：

| Transformation | Input Representation | Output Representation |
|---|---|---|
| Fourier Transform | Time Domain | Frequency Domain |
| Laplace Transform | Time Domain | Complex Frequency Domain |
| Wavelet Transform | Original Signal | Time-scale Representation |
| PCA | Original Features | Principal Components |
| Coordinate Transformation | Original Coordinates | New Coordinates |

其中，PCA 在均值和投影方向确定后，可以表示为：

$$
z=W^\top(x-\mu)
$$

这是一个仿射映射。如果输入已经中心化，则是线性映射。

Transformation 并没有一个适用于所有数学分支的独立、统一的形式定义。它通常用于强调映射对对象表示形式或结构的改变。

因此，同一个数学对象可以同时被称为 Mapping、Operator 和 Transformation。

Fourier Transform 就是这样的例子。

## 6. Applications in Machine Learning

### 6.1 A Loss Function as a Functional

在机器学习中，我们通常将模型表示为：

$$
f_\theta:X\rightarrow Y
$$

这里考虑实值预测。给定训练数据集

$$
\mathcal{D}=
\{(x_i,y_i)\}_{i=1}^{n}
$$

定义 Mean Squared Error：

$$
J[f]=
\frac{1}{n}\sum_{i=1}^{n}
(y_i-f(x_i))^2
$$

这里需要区分两个不同的映射层级。

模型函数：

$$
f:X\rightarrow Y
$$

将特征映射为预测值。

而损失泛函：

$$
J:\mathcal{H}\rightarrow
\mathbb{R}_{\geq0}
$$

将假设空间 $\mathcal{H}$ 中的每一个候选预测函数映射为一个数值。

训练模型可以被理解为在假设空间中寻找一个使损失泛函尽可能小的函数：

$$
f^*=
\arg\min_{f\in\mathcal{H}}J[f]
$$

如果模型由有限维参数 $\theta$ 描述，那么实际优化问题可以写为：

$$
\theta^*=
\arg\min_{\theta\in\Theta}
J[f_\theta]
$$

定义参数空间上的目标函数：

$$
L(\theta)=J[f_\theta]
$$

便得到了通常意义上的参数优化问题。

因此，模型训练既可以从函数空间中的泛函优化来描述，也可以从参数空间中的数值优化来描述。

### 6.2 Regularization as a Functional

正则化同样可以从泛函的视角理解。

例如，我们希望拟合一个平滑的函数，可以构造如下目标：

$$
J[f]=
\frac{1}{n}
\sum_{i=1}^{n}(y_i-f(x_i))^2
+
\lambda\int_a^b(f''(x))^2\,dx
$$

第一项衡量预测误差。第二项惩罚二阶导数的平方积分。

定义：

$$
R[f]=\int_a^b(f''(x))^2\,dx
$$

则 $R$ 是一个用于评价函数平滑程度的泛函。

参数 $\lambda$ 决定拟合误差与平滑程度之间的权衡。

这种形式在 Smoothing Splines 等非参数统计方法中非常常见。

相比直接对模型参数进行惩罚，这里我们明确地对函数本身的几何性质进行了约束。

### 6.3 Convolution as an Operator

卷积神经网络中的核心运算也可以用算子的形式来描述。

考虑连续情形下的卷积：

$$
(T_kf)(x)=
\int_{\mathbb{R}}k(x-u)f(u)\,du
$$

其中 $k$ 为固定的卷积核。

$$
T_k:f\longmapsto k*f
$$

对于固定的 $k$，这是一个线性算子。

在神经网络中，卷积核通常通过训练获得。训练完成后，每一个固定卷积核都确定了一个作用于输入数据的算子。

在这个意义上：

- Moving Average 是一种使用均匀权重的卷积式运算。
- Gaussian Smoothing 使用高斯形状的核。
- CNN 学习适合任务的卷积核。

它们共享相似的数学结构。

深度神经网络则可以进一步理解为多个参数化线性或仿射映射与非线性算子的复合：

$$
f_\theta=
A_L\circ\sigma_{L-1}
\circ A_{L-1}
\circ\cdots\circ\sigma_1\circ A_1
$$

其中 $A_i$ 表示线性或仿射层，$\sigma_i$ 表示非线性激活。

## 7. From Functions to Functional Analysis

为什么数学需要专门研究函数空间中的泛函与算子？

考虑一个普通向量：

$$
v=(v_1,v_2,\ldots,v_n)
\in\mathbb{R}^n
$$

我们可以定义它的长度：

$$
\|v\|_2=
\sqrt{\sum_{i=1}^{n}v_i^2}
$$

也可以定义两个向量之间的内积：

$$
\langle u,v\rangle=
\sum_{i=1}^{n}u_iv_i
$$

现在，将研究对象从有限维向量扩展到函数。

对于适当的实值平方可积函数，可以定义：

$$
\|f\|_{L^2}
=
\sqrt{\int_a^b|f(x)|^2\,dx}
$$

以及：

$$
\langle f,g\rangle_{L^2}
=
\int_a^b f(x)g(x)\,dx
$$

有限维向量空间中的长度、距离、角度、投影等概念，由此可以推广到函数空间。

例如，对于一个固定的非零函数 $g$，定义：

$$
J_g[f]=\langle f,g\rangle
$$

这是一个线性泛函。

再定义：

$$
P_g[f]=
\frac{\langle f,g\rangle}
{\langle g,g\rangle}g
$$

这是一个投影算子，将函数 $f$ 投影到由 $g$ 张成的一维子空间中。

它与有限维线性代数中的正交投影具有完全相同的结构。

有限维赋范空间上的线性映射都连续。对无限维函数空间，连续性要结合具体范数判断。

例如，在 $C^1([0,2\pi])$ 上考虑函数序列：

$$
f_n(x)=\frac{\sin(nx)}{n}
$$

在一致范数下：

$$
\|f_n\|_\infty=\frac{1}{n}
\rightarrow0
$$

但其导数为：

$$
Df_n(x)=\cos(nx)
$$

因此：

$$
\|Df_n\|_\infty=1
$$

尽管输入函数一致趋近于零，输出函数却没有一致趋近于零。

这意味着，当定义域使用一致范数时，微分算子并不连续。

如果改用：

$$
\|f\|_{C^1}
=
\|f\|_\infty+\|f'\|_\infty
$$

则：

$$
\|Df\|_\infty
\leq
\|f\|_{C^1}
$$

微分算子成为有界线性映射。

同一个微分操作，在不同的空间结构下具有不同的连续性性质。

对同一个微分算子，一致范数只衡量函数值的变化，$C^1$ 范数同时衡量导数的变化。

## 8. Summary

| Concept | Typical Mathematical Form | Emphasis |
|---|---|---|
| Mapping | $f:X\rightarrow Y$ | 集合元素之间的对应关系 |
| Function | $f:X\rightarrow Y$ | 输入与输出之间的确定关系 |
| Functional | $J:V\rightarrow\mathbb{R}$ | 对空间元素的标量评价 |
| Operator | $A:V\rightarrow W$ | 空间元素之间的映射 |
| Transformation | $T:X\rightarrow Y$ | 表示形式或结构的改变 |

## References

1. Erwin Kreyszig. *Introductory Functional Analysis with Applications*. Wiley, 1978.
2. Walter Rudin. *Functional Analysis*. 2nd Edition, McGraw-Hill, 1991.
3. Larry Wasserman. *All of Statistics: A Concise Course in Statistical Inference*. Springer, 2004.
4. Trevor Hastie, Robert Tibshirani, Jerome Friedman. *The Elements of Statistical Learning*. 2nd Edition, Springer, 2009.
5. Gilbert Strang. *Introduction to Linear Algebra*. Wellesley-Cambridge Press.
