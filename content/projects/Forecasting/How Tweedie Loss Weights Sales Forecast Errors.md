---
title: "How Tweedie Loss Weights Sales Forecast Errors"
draft: false
created: 2026-12-01 20:39
modified: 2026-12-01 21:01
tags:
  - forecasting
  - retail
  - lightgbm
  - tweedie
---

两款商品实际卖了 10 件和 1,000 件，模型对两者都低估了 10%。平方误差给后者的损失是前者的 10,000 倍。用 $p=1.5$ 的 Tweedie deviance，这个比例是 10 倍。对同时拟合畅销款和长尾商品的销量模型，这会改变各类样本对训练的影响。

## 1. Tweedie Distribution 是什么？

Tweedie 是指数离散分布族（Exponential Dispersion Family）中的一类分布，其核心性质是：

$$
\boxed{\operatorname{Var}(Y)=\phi\mu^p}
$$

其中：

- $\mu=\mathbb E[Y]$：期望值
- $\phi$：离散参数（dispersion）
- $p$：方差幂参数（variance power）

通过改变 $p$，可以得到不同的概率分布。

| $p$ | 对应分布 | 方差与均值的关系 |
| --- | --- | --- |
| 0 | Normal 正态分布 | 常数 |
| 1 | Poisson 泊松分布（或其缩放形式） | $\phi\mu$ |
| 1～2（不含端点） | Compound Poisson-Gamma | $\phi\mu^p$ |
| 2 | Gamma 分布 | $\phi\mu^2$ |
| 3 | Inverse Gaussian 逆高斯分布 | $\phi\mu^3$ |

在销量预测中，我们主要关注 **$1<p<2$** 的情况，也就是复合泊松-Gamma 分布。

这个区间内，分布在零点有概率质量，正值部分是连续的。

## 2. 零销量与异方差

### 2.1 从数据生成过程来看

当 $1<p<2$ 时，Tweedie 可以表示为：

$$
Y=\sum_{i=1}^{N}X_i
$$

其中：

$$
N\sim\operatorname{Poisson}(\lambda)
$$

$$
X_i\overset{\mathrm{iid}}{\sim}\operatorname{Gamma}(\alpha,\theta)
$$

用零售业务来理解：

- $N$：一段时间内发生的购买事件数量；
- $X_i$：单次购买事件贡献的销售金额或销售量；
- $Y$：这段时间内的总销售。

如果没有购买事件，销量就是 0；如果发生了购买事件，销量就是若干随机变量之和。

![[0-assets/01-compound-poisson-gamma.svg]]

*图 1. 零点为离散概率质量，正值部分为连续概率密度。示意图中的正值部分采用一组具体的复合泊松-Gamma 参数计算。*

Tweedie 的零值概率由同一组分布参数决定。Hurdle Model 可以单独拟合销量大于零的概率。

$$
\Pr(Y=0)=e^{-\lambda},\qquad
\lambda=\frac{\mu^{2-p}}{\phi(2-p)}
$$

Gamma 的正值部分是连续的。用它描述整数销量时，可以把它理解为对销量波动的近似。

### 2.2 销量具有明显的异方差性（Heteroscedasticity）

假设有三款商品：

| 商品 | 周均销量 | 周销量标准差（假设） | CV |
| --- | ---: | ---: | ---: |
| 滞销款 | 10 | 5 | 50% |
| 普通款 | 100 | 30 | 30% |
| 热销款 | 1,000 | 180 | 18% |

通常销量越大的商品，绝对波动越大，但相对波动可能越小。

Tweedie 恰好能够表达这一关系：

$$
\sigma=\sqrt{\phi}\mu^{p/2}
$$

$$
CV=\frac{\sigma}{\mu}=\sqrt{\phi}\mu^{p/2-1}
$$

当 $1<p<2$，且 $\phi$ 固定时：

- 销量越大，标准差越大；
- 销量越大，变异系数越小。

![[0-assets/02-mean-variance.svg]]

*图 2. 双对数坐标下的均值-方差关系，固定 $\phi=1$。例如，当 $p=1.5$ 时，均值扩大 10 倍，方差扩大约 31.6 倍，CV 变为原来的约 56.2%。*

对于一个同时学习几千个 SKC（款色）的 Global Model，这种性质尤其重要，因为不同商品之间的销量规模和噪声水平可能相差几个数量级。

## 3. Tweedie Loss 究竟改变了什么？

普通的 LightGBM regression 使用平方损失：

$$
L_{\mathrm{MSE}}(y,\mu)=\frac12(y-\mu)^2
$$

而 Tweedie 使用的损失函数（忽略与预测值无关的项及共同的尺度因子）为：

$$
L_{\mathrm{Tweedie}}(y,\mu)=
-\frac{y\mu^{1-p}}{1-p}
+\frac{\mu^{2-p}}{2-p}
$$

对预测均值求导：

$$
\frac{\partial L_{\mathrm{Tweedie}}}{\partial\mu}
=\frac{\mu-y}{\mu^p}
$$

对比 MSE：

$$
\frac{\partial L_{\mathrm{MSE}}}{\partial\mu}
=\mu-y
$$

对均值求导时，同样的绝对误差会按 $\mu^{-p}$ 缩放。

在预测值接近实际值且 $y>0$ 时，通过二阶近似，可以将 Tweedie 损失理解为：

$$
\boxed{
L_{\mathrm{Tweedie}}(y,\mu)\approx
\frac{(y-\mu)^2}{2\mu^p}+C(y)
}
$$

它近似于使用逆方差加权的平方误差：

$$
\frac{(y-\mu)^2}{\operatorname{Var}(Y)}
$$

上式描述正销量附近的局部行为。零销量和远离实际值的预测按完整损失计算。

### 一个具体案例

假设我们有两个 SKC，模型对它们都低估了 10%。

| | SKC A | SKC B |
| --- | ---: | ---: |
| 实际销量 | 10 | 1,000 |
| 预测销量 | 9 | 900 |
| 绝对误差 | 1 | 100 |
| 相对误差 | 10% | 10% |

在不同损失函数下，大销量商品和小销量商品的损失贡献比：

![[0-assets/03-loss-contribution.svg]]

*图 3. SKC B 的损失除以 SKC A 的损失，对数刻度。对于概率分布对应的损失，采用 deviance 计算，去除与预测无关的常数项。*

平方误差下两者的贡献比是 10,000，Tweedie deviance（$p=1.5$）下是 10，按绝对百分比误差则相同。

更一般地，如果实际值和预测值同时扩大 $c$ 倍，Tweedie deviance 的变化为：

$$
D_p(cy,c\mu)=c^{2-p}D_p(y,\mu)
$$

图里的 10 倍来自这个精确关系。实际值和预测值都扩大 100 倍时，deviance 扩大 $100^{2-1.5}=10$ 倍。

## 4. 从 LightGBM 的内部机制来看

**Tweedie 使用 log-link。**

普通回归学习的是：

$$
\hat y=F(x)
$$

Tweedie 回归学习的是：

$$
\hat y=\exp(F(x))
$$

其中 $F(x)$ 是初始分数与所有树输出（含学习率）之和。

因此，两者的 Boosting 过程也有一定区别。

![[0-assets/04-additive-vs-multiplicative.svg]]

*图 4. 普通回归对预测值进行加法修正，而 Tweedie 对预测值进行乘法修正。图中树输出已包含学习率。*

零售业务中的很多因素，本身就更接近乘法关系。

例如促销带来 20% 的销量提升、节假日带来 30% 的增长、渠道变化带来 15% 的销量下降。

这使得不同规模的商品在共享特征和学习规律时，乘法结构具有更自然的归纳偏置（Inductive Bias）。

在 [LightGBM 的实际源码](https://github.com/lightgbm-org/LightGBM/blob/main/src/objective/regression_objective.hpp) 中，设 raw score 为 $f$，预测值为 $\mu=e^f$，其 Gradient 和 Hessian 分别为：

$$
g=\mu^{1-p}(\mu-y)
$$

$$
h=(p-1)y\mu^{1-p}+(2-p)\mu^{2-p}
$$

这两个量会直接参与 LightGBM 的 Split Gain 和 Leaf Value 计算。因此，同样的数据、特征和超参数，仅仅修改 objective，就可能得到完全不同的树结构。

同时，指数链接函数也天然避免了负销量预测。

## 5. 为什么在 M5 等零售预测竞赛中经常出现 Tweedie？

M5 Accuracy Competition 的[冠军方案](https://www.kaggle.com/competitions/m5-forecasting-accuracy/writeups/yeonjun-in-stu-1st-place-solution)就使用了基于 Tweedie Regression 的 LightGBM 模型，其他优秀方案中也出现了类似方法。

我认为有以下几个原因：

| 零售预测问题 | Tweedie 的优势 |
| --- | --- |
| 商品销量规模差异大 | 调整不同规模样本的误差贡献 |
| 大量间歇性销量 | 分布允许零值 |
| 销量长尾、右偏 | 可以表达非对称分布 |
| 销量具有异方差性 | 显式引入均值与方差的关系 |
| 跨商品 Global Model | 更容易共享相对变化规律 |
| 预测非负 | Log-link 天然满足 |
| 多层级销量汇总 | 预测条件均值，具有可加性 |

MSE 和 Tweedie 在理论上都以条件均值 $\mathbb E[Y\mid X]$ 为最优预测目标，而 MAE 对应的是条件中位数。

如果一个商品有 80% 的概率卖 0 件，20% 的概率卖 10 件，那么：

| 预测目标 | 最优预测值 |
| --- | ---: |
| 条件均值（MSE / Tweedie） | 2 |
| 条件中位数（MAE） | 0 |

如果你需要对 1,000 个类似的商品进行销量汇总，那么均值预测的合计是 2,000 件，而中位数预测的合计则是 0。前者与实际总销量的期望一致。

在这个例子中，逐商品的中位数加总低于总销量的期望。固定评估样本且分母为正时，WAPE 与绝对误差之和给出的模型排序相同。用 WAPE 选模型时，可以另看汇总 Bias。

各层级独立训练时，可以另外检查上层预测和下层预测加总的差值。M5 冠军还集成了按门店、门店与品类、门店与部门组织数据训练的多个模型。[M5 竞赛结果论文](https://doi.org/10.1016/j.ijforecast.2021.11.013)

## 6. 如何选择 tweedie_variance_power？

LightGBM 的默认值是 1.5，支持的范围为 $1\leq p<2$。详见 [LightGBM 参数文档](https://lightgbm.readthedocs.io/en/stable/Parameters.html#tweedie_variance_power)。

```python
import lightgbm as lgb

model = lgb.LGBMRegressor(
    objective="tweedie",
    tweedie_variance_power=1.5,
    learning_rate=0.05,
    n_estimators=1000,
    num_leaves=63,
)
```

可以先从历史数据估计方差幂，再用滚动回测选择 $p$。

$$
\operatorname{Var}(Y)=\phi\mu^p
$$

两边取对数：

$$
\log\operatorname{Var}(Y)=\log\phi+p\log\mu
$$

因此，在离散参数相对稳定的条件下，我们其实可以通过历史数据，对 $p$ 进行经验估计。

![[0-assets/05-estimating-variance-power.svg]]

*图 5. 合成示意数据：每个散点代表一个可比样本组的销量均值与方差，双对数回归的斜率对应于 $p$。*

估计时按相近生命周期和业务条件分组。跨全生命周期直接回归，会混入季节性、促销和缺货造成的波动。

也可以用按时间切分的样本外预测残差。按预测均值分组，计算组内残差方差，同时查看平均残差。

然后将统计估计结果与 rolling backtest 的最优 $p$ 进行对比。两者未必一致：前者描述噪声结构，后者还受到模型容量、正则化、特征质量和评价指标的影响。

## 7. 如何验证 Tweedie 的收益来自哪里？

从平方损失基线出发，比较对数标签、同为 log-link 的损失，以及把零销量单独建模的 Hurdle Model。

| 实验 | Objective | 研究目的 |
| --- | --- | --- |
| A | MSE | 原始基准 |
| B | MAE | 条件中位数预测 |
| C | Log-target + MSE | 研究对数目标变换 |
| D | Poisson | 线性均值-方差关系，使用 log-link |
| E | Tweedie 1.2 | 较弱的异方差调整 |
| F | Tweedie 1.5 | 中等异方差调整 |
| G | Tweedie 1.8 | 较强的异方差调整 |
| H | Hurdle Model | 分离发生概率与正值规模 |

固定数据、特征、预测窗口及样本范围，分别比较：

- WAPE、Bias、汇总层级误差；
- 不同销量分位组的误差贡献；
- Top-K Recall、Spearman Rank Correlation；
- 不同生命周期阶段的预测表现。

C 组的 `expm1(prediction)` 还原的是对数尺度上的预测，估计原尺度条件均值需要考虑反变换偏差。H 组用正销量概率乘以正销量条件均值，得到给定特征下的销量均值。

D 到 G 的对比尤其有价值：这些 objective 都采用 log-link，却具有不同的方差幂参数，可以在相同模型结构下研究损失函数的尺度效应。先固定超参数观察 objective 的影响，再给予各组相同的调参预算，可以减少超参数适配程度带来的干扰。

按销量分位和生命周期报告结果，看看差异集中在哪些商品，以及汇总 Bias 是否同步变化。训练损失、业务指标和标签之间的关系见 [[Loss, Objective, and Evaluation Metrics in LightGBM]]。

## 参考资料

1. [Tweedie likelihood computations — R package vignette](https://cran.ma.ic.ac.uk/web/packages/tweedie/vignettes/tweedie.html)
2. [LightGBM — Parameters](https://lightgbm.readthedocs.io/en/stable/Parameters.html)
3. [LightGBM — Regression objective source code](https://github.com/lightgbm-org/LightGBM/blob/main/src/objective/regression_objective.hpp)
4. [M5 Forecasting — Accuracy: 1st place solution](https://www.kaggle.com/competitions/m5-forecasting-accuracy/writeups/yeonjun-in-stu-1st-place-solution)
5. [Makridakis et al. (2022). M5 accuracy competition: Results, findings, and conclusions](https://doi.org/10.1016/j.ijforecast.2021.11.013)
