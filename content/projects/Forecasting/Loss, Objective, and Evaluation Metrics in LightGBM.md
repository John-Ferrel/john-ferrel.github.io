---
title: "Loss, Objective, and Evaluation Metrics in LightGBM"
draft: false
created: 2026-12-01 20:42
modified: 2026-12-01 21:01
tags:
  - machine-learning
  - forecasting
  - lightgbm
---

预测未来八周销量时，可以用平方误差训练 LightGBM，再用 WAPE 评价结果。换成 Tweedie objective 后，模型改用另一套训练损失，并通过指数函数把树的原始分数转换为销量。预测窗口、标签和评价指标可以沿用。

## 1. 从销量标签到模型评价

![[0-assets/01-training-flow.svg]]

| 概念 | 回答的问题 | 销量预测示例 |
|---|---|---|
| Target | 我们要预测什么？ | 未来 8 周累计销量 |
| Label | 某个样本的真实答案是什么？ | 120 件 |
| Prediction | 模型给出的答案是什么？ | 100 件 |
| Loss | 如何度量预测错误？ | Squared Error |
| Objective | 模型要优化什么？ | 最小化训练集平方误差 |
| Metric | 如何评价模型表现？ | WAPE、Bias |

## 2. Loss、Objective 和 Metric

### Loss：定义什么是错误

假设实际销量为 $y$，预测销量为 $\hat y$。

常用损失如下。

| Loss | 数学表达 |
|---|---|
| Squared Error | $(y-\hat y)^2$ |
| Absolute Error | $\lvert y-\hat y\rvert$ |
| Relative Squared Error | $(y-\hat y)^2/y^2$（$y\ne 0$） |
| Tweedie Loss | $\frac{\hat y^{2-p}}{2-p}-\frac{y\hat y^{1-p}}{1-p}$（$1<p<2$） |

表中的 Tweedie 损失要求销量非负、预测均值为正。表达式省略了与预测无关的项。

### Objective：定义模型的优化问题

有了 Loss，我们就可以定义一个优化问题：

$$
\theta^*=\arg\min_\theta
\left[
\sum_{i=1}^{n}L(y_i,f_\theta(x_i))
+\Omega(\theta)
\right]
$$

其中：

- $L$：Loss Function。
- $f_\theta$：模型。
- $\theta$：模型参数。
- $\Omega$：正则化项。

单样本 Loss 汇总后可加上正则化项，构成优化目标。LightGBM 的 `objective` 参数指定训练损失及其导数的计算方式。

### Metric：定义如何评价模型

Metric 同样可以接受真实值与预测值，返回一个数值。

例如：

$$
\operatorname{WAPE}
=\frac{\sum_i|y_i-\hat y_i|}{\sum_i|y_i|}
$$

当实际值的绝对值之和为正时，可以计算 WAPE。MSE 则可以同时用于训练和评价。

但是有些 Metric 不适合直接用于梯度优化，例如 Top-K Recall，因为它对于预测值的微小变化通常保持不变，在排名发生变化时又可能产生跳跃，无法提供有效的梯度信息。

## 3. LightGBM 为什么需要区分 Objective 和 Metric？

下面两组配置都用 MAE 评价验证集。

```python
import lightgbm as lgb

model = lgb.LGBMRegressor(
    objective="regression",
    metric="mae"
)
```

这个配置意味着：

- 使用平方误差产生梯度，指导每一棵树的构建；
- 使用 MAE 评价验证集上的模型效果（训练时传入验证集）。

我们也可以这样配置：

```python
model = lgb.LGBMRegressor(
    objective="tweedie",
    tweedie_variance_power=1.5,
    metric="mae"
)
```

此时，评价标准保持不变，但模型的学习方式变了。[LightGBM 官方参数文档](https://lightgbm.readthedocs.io/en/latest/Parameters.html) 也明确区分了这两个参数；如果不指定 Metric，通常会根据 Objective 选择默认的评价指标。

![[0-assets/02-optimization-paths.svg]]

*概念示意：Objective 决定模型的迭代路径，Metric 评价路径上各个模型的表现。图中不代表真实实验结果。*

训练指标可以通过 Early Stopping 决定保留多少棵树，也可以用于超参数搜索和模型选择。离线回测仍可按业务口径报告 WAPE。

## 4. Target 和 Label 呢？

在这篇文章里，Target 指预测对象的定义，Label 指按该定义从每个训练样本算出的值。

例如，我们拥有同一份原始销售数据：

| SKC | Week 1 | Week 2 | Week 3 | Week 4 |
|---|---:|---:|---:|---:|
| A | 10 | 20 | 15 | 25 |
| B | 5 | 3 | 2 | 0 |
| C | 30 | 25 | 40 | 35 |

我们可以定义完全不同的 Target，并从同一份数据中构造不同的 Label。

| Target Definition | Label A | Label B | Label C |
|---|---:|---:|---:|
| 未来四周累计销量 | 70 | 10 | 130 |
| 周均销量 | 17.5 | 2.5 | 32.5 |
| 是否进入 Top 1 | 0 | 0 | 1 |
| 销量排名（降序） | 2 | 3 | 1 |
| 对数累计销量 `log1p` | 4.26 | 2.40 | 4.88 |

同一份销售历史既能构造销量回归标签，也能构造分类或排序标签。

## 5. 回到 Tweedie，它究竟取代了什么？

假设我们正在预测未来四周销量。

![[0-assets/03-objective-comparison.svg]]

Target 仍然是未来四周累计销量，Label 仍然是实际销量，模型架构仍然是 Boosted Decision Trees：

$$
F(x)=\sum_{t=1}^{T}f_t(x)
$$

两种 objective 使用不同的逆链接函数、损失和导数。下表的梯度对模型 raw score 求导。

| | 默认 LightGBM | Tweedie LightGBM |
|---|---|---|
| 逆链接函数 | $\hat y=F(x)$ | $\hat y=\exp(F(x))$ |
| Loss Function | $\frac12(y-\hat y)^2$ | $\frac{\hat y^{2-p}}{2-p}-\frac{y\hat y^{1-p}}{1-p}$ |
| Gradient | $\hat y-y$ | $\hat y^{1-p}(\hat y-y)$ |

Evaluation Metric 仍然可以是 WAPE。

在相应损失的期望有限且条件均值为正时，平方损失和 Tweedie 损失的最优点预测都是条件均值。

$$
\mathbb E[Y\mid X]
$$

实际训练中，梯度和 Hessian 会影响分裂与叶节点取值。销量规模如何改变样本的损失贡献，见 [[How Tweedie Loss Weights Sales Forecast Errors]]。

## 6. 从统计学角度重新理解 Objective

不少训练损失可以从概率模型的负对数似然推导出来。

| 概率分布假设 | 对应的负对数似然损失（忽略常数及固定比例因子） |
|---|---|
| Gaussian（固定方差） | MSE |
| Laplace（固定尺度） | MAE |
| Bernoulli | Binary Cross Entropy |
| Poisson | Poisson Loss |
| Tweedie（固定 $p$ 和离散参数） | Tweedie Loss |

例如，假设：

$$
Y\mid X\sim\mathcal N(f(X),\sigma^2)
$$

那么负对数似然为：

$$
-\log p(y\mid x)
=\frac{(y-f(x))^2}{2\sigma^2}
+C
$$

当 $\sigma^2$ 为常数时，最大化似然等价于最小化平方误差。

这是平方损失的似然解释。把它用于点预测时，最小化期望平方误差对应条件均值。

---

## 7. 对预测研究的启发

做预测实验时，可以先记录本轮改动落在哪一项。

| 研究维度 | 可以研究什么 |
|---|---|
| Target Engineering | 销量、排名、分位数、增长率 |
| Feature Engineering | Lag、Rolling、商品属性 |
| Model Architecture | LightGBM、TFT、CatBoost |
| Objective Engineering | MSE、Tweedie、Huber、Quantile |
| Evaluation Design | WAPE、Bias、Top-K Recall、MASE |

例如，从 SKC 精确销量预测转向 Top-K 排名预测，主要是在研究 Target 和 Evaluation Design。分位数预测还可能涉及 Objective 的改变（例如 Quantile Loss）。

而在保持销量预测目标不变的情况下，使用 Tweedie 替换 MSE，属于另一个维度：Objective Engineering。

比较 MSE 和 Tweedie 时，可以固定预测窗口、标签、特征与回测指标，观察差异主要出现在哪些商品和汇总层级。
