# 🛒 超市销售数据六阶段完整分析 | Supermarket Sales Analytics

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![ECharts](https://img.shields.io/badge/ECharts-5.5-AA344D?logo=apacheecharts&logoColor=white)](https://echarts.apache.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-0.14-4051B5)](https://www.statsmodels.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**从数据清洗到商业仪表盘，一个完整的端到端数据分析项目。涵盖描述统计、交叉分析、时间序列、回归诊断、聚类分类、交互式可视化六大阶段，每个代码单元格附带数学原理讲解。**

> A complete end-to-end data analysis project — from raw CSV to interactive ECharts dashboard. Every code cell is accompanied by inline mathematical explanations in Chinese.

---

## 📊 项目概览 | Overview

| 项目 | 详情 |
|------|------|
| **数据集** | [Kaggle — Supermarket Sales](https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales) |
| **数据规模** | 1,000 笔交易 × 17 列 |
| **时间跨度** | 2019年1月–3月 |
| **地理范围** | 缅甸三城（Yangon, Naypyitaw, Mandalay） |
| **分析工具** | Python (Pandas, NumPy, SciPy, Statsmodels, Scikit-learn) + ECharts |
| **产出格式** | 5 个 Jupyter Notebook + 1 个独立 HTML 仪表盘 + 40 张图表 |

---

## 🔬 六阶段分析架构

```
01_数据预处理    → 缺失值诊断 · IQR/Z-score交叉验证异常值 · SQL风格一致性校验
02_单变量EDA     → 描述统计 · 正态性检验 · 效应量 · 非参数决策
03_交叉分析      → ANOVA/Kruskal-Wallis · 卡方 · 分层细分(评分/消费/低评诊断)
04_时间序列      → STL分解 · ARIMA(1,1,1) · 时段热力 · 周末效应检验
05_建模分析      → OLS全诊断体系 · K-Means+DBSCAN+PCA · 逻辑回归+随机森林
06_综合仪表盘    → ECharts独立HTML · 4 KPI卡片 · 分店筛选 · 6联动图表
```

### 各阶段关键统计方法

| 阶段 | 方法 | 说明 |
|------|------|------|
| 预处理 | IQR × Z-score 交叉验证 | 双方法交叉锁定异常值，降低误判率 |
| 预处理 | 浮点精度陷阱识别 | Gross margin percentage 标准差 6×10⁻¹⁴ → 恒定值常量 |
| EDA | Shapiro-Wilk + D'Agostino-Pearson | 双检验确认：**所有数值变量均不服从正态分布** → 全程非参数 |
| EDA | Cohen's h / Cohen's d / η² | 全检验汇报效应量，区分"统计显著"与"实际显著" |
| 交叉分析 | Kruskal-Wallis + Mann-Whitney U | 非正态数据下的非参数检验 |
| 时间序列 | STL 分解 (Loess平滑) | 趋势-季节-残差三成分分解 |
| 时间序列 | ARIMA(1,1,1) | 一阶差分平稳化 + 1阶自回归 + 1阶移动平均 |
| 回归 | OLS 完整诊断体系 | VIF · Durbin-Watson · Breusch-Pagan · Condition Number · Cook's Distance · HC3稳健标准误 |
| 聚类 | K-Means + DBSCAN + PCA | 肘部法则 + 轮廓系数 + Davies-Bouldin 三法定k |
| 分类 | Logistic Regression + Random Forest | ROC-AUC · 混淆矩阵 · 特征重要性排序 |
| 仪表盘 | ECharts 5.5 | 独立HTML · 分店联动筛选 · 嵌入式JSON数据 |

---

## 🔑 核心发现

### ⚠️ 数据集高度均匀 — 疑似合成/教学数据

经五阶段统计检验交叉验证，**所有零假设均无法拒绝**：

- 三分店销售额无显著差异 (ANOVA p > 0.05)
- 会员与非会员客单价无显著差异 (Mann-Whitney U p > 0.05)
- 各品类评分无显著差异 (Kruskal-Wallis p > 0.05)
- Rating 相关系数矩阵全无显著 (Pearson/Spearman)
- OLS 预测 Rating：R² = 0.01（所有特征几乎无预测力）
- 分类模型 AUC ≈ 0.48–0.50（≈ 随机猜测）

**这是一个有价值的发现**：真实商业数据不可能在 17 个维度上全部均匀。该数据集更适合作为教学工具，而非预测建模素材。

### 数学恒等式（非发现）

Tax / Total / COGS 之间 ρ = 1.0 的"完美相关"实为数学恒等式：
```
Total = Unit price × Quantity + Tax
Tax   = COGS × 0.05
```
这**不是**数据挖掘发现，而是会计恒等式。教学 notebook 中专门讲解了这项"数据泄漏"的识别。

---

## 📁 项目结构

```
Supermarket-Sales/
├── README.md                              ← 项目主页
├── requirements.txt                       ← Python 依赖
├── .gitignore
│
├── supermarket_sales - Sheet1.csv         ← 原始数据 (Kaggle)
├── 清洗后数据.csv                          ← 阶段一产出
├── About Dataset.txt                       ← 原始数据说明
├── Supermarket-Sales_分析大纲_2026-07-09.md ← 完整分析大纲
│
├── 01_数据预处理.ipynb                     ← 阶段一：数据清洗与质量诊断 (38 cells)
├── 02_单变量EDA.ipynb                      ← 阶段二：描述统计与分布检验 (40 cells)
├── 03_交叉分析.ipynb                       ← 阶段三：多维度交叉 + 分层细分 (59 cells)
├── 04_时间序列分析.ipynb                   ← 阶段四：时序分解与 ARIMA (35 cells)
├── 05_建模分析.ipynb                       ← 阶段五：回归·聚类·分类全流程 (57 cells)
├── 06_综合仪表盘.html                      ← 阶段六：ECharts 独立仪表盘
│
└── 图表输出/                              ← 40 张静态/交互图表 PNG
    ├── 01_异常值箱线图.png
    ├── 02_QQ图.png
    ├── 04_STL分解.png
    ├── 05_PCA聚类可视化.png
    ├── 05_残差诊断四图.png
    └── ... (共 40 张)
```

---

## 🚀 如何运行

### 环境要求

```bash
# conda 环境（推荐）
conda create -n supermarket python=3.10
conda activate supermarket

# 安装依赖
pip install -r requirements.txt
```

### 启动

```bash
jupyter notebook
# 依次打开 01 → 02 → 03 → 04 → 05
```

仪表盘可直接浏览器打开：
```bash
# 直接双击或用浏览器打开
06_综合仪表盘.html
```

### 在线仪表盘

部署至 GitHub Pages 后：
```
https://didoqueen123.github.io/Supermarket-Sales/06_综合仪表盘.html
```

---

## 🛠 技术栈

| 层级 | 工具 |
|------|------|
| **数据处理** | Pandas, NumPy |
| **统计检验** | SciPy (Shapiro-Wilk, Kruskal-Wallis, Mann-Whitney U, Chi-square, Binomial test) |
| **回归诊断** | Statsmodels (OLS, VIF, Durbin-Watson, Breusch-Pagan, HC3) |
| **机器学习** | Scikit-learn (K-Means, DBSCAN, PCA, LogisticRegression, RandomForest) |
| **可视化** | Matplotlib, Seaborn, Plotly, ECharts 5.5 |
| **notebook 构建** | nbformat |

---

## 📝 教学特色

每个 notebook 在关键代码单元格之后均嵌有 **markdown 教学单元格**，涵盖：

- 数学公式与算法原理（如 IQR = Q3 − Q1，Loess 局部加权回归）
- 方法选择决策逻辑（如为何用 Kruskal-Wallis 而非 ANOVA：数据非正态）
- 常见陷阱警示（如浮点精度 → 误判方差为零；One-Hot 列预测自身 → 数据泄漏）
- 结果解读框架（p 值 → 效应量 → 检验力 → 业务含义）

---

## ⚖️ License

MIT License — 详见 [LICENSE](LICENSE)

---

## 📮 作者

**GitHub**: [@didoqueen123](https://github.com/didoqueen123)

---

*“真实商业数据不可能在 17 个维度上全部均匀。识别数据的局限，比跑通模型更重要。”*
