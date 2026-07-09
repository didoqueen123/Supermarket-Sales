# Supermarket-Sales 数据分析大纲（定稿）

**数据集**: 超市历史销售数据，1000条 × 17列，2019年1-3月，3分店（缅甸）
**分析日期**: 2026-07-09
**状态**: 已确认，待执行

---

## 用户决策记录

| # | 决策项 | 结论 |
|---|--------|------|
| 1 | 分析深度 | **六阶段全做** |
| 2 | 聚类可行性 | **探索性聚类，能做即做**（无客户ID则做交易聚类） |
| 3 | 可视化 | **双轨**：静态（matplotlib/seaborn）+ 交互式（ECharts/Plotly） |
| 4 | 统计深度 | **完整报告**：效应量（Cohen's d / η² / Cramér's V）+ 检验力分析 + p值 |
| 5 | 产出形式 | **主产出 .ipynb**，溢出的交互内容用 HTML 仪表盘 |
| 6 | 执行节奏 | **逐阶段确认后推进**，边做边讲解 |

---

## 第一阶段：数据预处理与质量诊断 → 产出 `01_数据预处理.ipynb`

### 1.1 数据结构审查
- 列名规范化（去空格、统一大小写）
- 数据类型检查与修正（Date → datetime, Time → time, 数值列确保 float/int）
- 数据维度确认（shape, memory usage, info, dtypes）

### 1.2 缺失值诊断
- 逐列缺失计数与比例
- 缺失模式分析（MCAR / MAR / MNAR 判断依据）
- 缺失值处理策略（删除 / 填充，按列决策并说明理由）

### 1.3 重复值与异常值
- Invoice ID 唯一性校验
- 数值列异常值检测（IQR + Z-score 双方法交叉验证）
  - Unit price 负值/极端值
  - Quantity 异常大单
  - Rating ∈ [1, 10] 边界检查
- 异常值处置：剔除 / 盖帽（Winsorize）/ 保留，每项说明理由

### 1.4 数据一致性校验（SQL 风格验算）
- `Total` = `Unit price` × `Quantity` + `Tax 5%` 逐行验算
- `Tax 5%` = `cogs` × 0.05 验算
- `gross income` ≡ `Tax 5%` 等价性验证
- `gross margin percentage` 方差 = 0 确认
- 日期 ∈ [2019-01-01, 2019-03-31] 范围校验
- 分类变量取值白名单校验（Branch, Payment, Customer type, Gender, Product line）

### 1.5 冗余字段决策与清洗执行
- 删除 `gross margin percentage`（恒定值）
- `gross income` 与 `Tax 5%` 保留其一（保留 Tax 5%，列名改为 `tax`）
- 最终保留字段列表 + 清洗后数据写出 CSV

---

## 第二阶段：单变量 EDA → 产出 `02_单变量EDA.ipynb`

### 2.1 分类变量
| 变量 | 方法 |
|------|------|
| Branch / City | 频数 + 占比表 + 条形图（seaborn countplot）+ 饼图 |
| Customer type | 同上 + **二项检验**（H₀: p = 0.5），报告效应量 Cohen's h |
| Gender | 同上 + 二项检验 |
| Product line | 频数排名 + 销售额排名（双重排序），水平条形图 |
| Payment | 频数 + 占比 + 饼图 |

### 2.2 数值变量
| 变量 | 方法 |
|------|------|
| Unit price / Quantity / Total / cogs / Rating | 描述统计表（mean, median, std, skewness, kurtosis, Q1, Q3, IQR）|
| 全部数值变量 | 直方图 + KDE（seaborn histplot）|
| 全部数值变量 | 箱线图（seaborn boxplot）+ 小提琴图 |
| Total / cogs | Q-Q 图检验正态性（scipy.stats.probplot）|
| 全部数值变量 | Shapiro-Wilk / D'Agostino-Pearson 正态性检验 |

### 2.3 静态图 + 交互图双轨
- matplotlib/seaborn 输出 PNG 嵌入 ipynb
- Plotly Express 生成交互版本，ipynb 内可直接操作

---

## 第三阶段：多维度交叉分析 → 产出 `03_交叉分析.ipynb`

### 3.1 分店维度
- 分组聚合：总销售额、交易量、客单价（Total / 交易数）、平均 Rating、毛利率
- 可视化：分组柱状图（静态 + 交互双版本）
- **单因素 ANOVA**（H₀: 三店 Total 均值相等）→ 报告 η² + 检验力
- 若 ANOVA 显著 → Tukey HSD 事后比较
- 若方差不齐 → Welch ANOVA + Games-Howell 事后

### 3.2 产品线 × 多维度
- Product line × Branch 热力图（交易量 / 销售额）
- Product line × Gender 堆叠柱状图 + **卡方检验**（报告 Cramér's V + 检验力）
- Product line × Customer type 同上
- 各产品线毛利率对比（cogs vs Total）

### 3.3 客户画像
- Member vs Normal：
  - 客单价差异 → **独立样本 t 检验**（或 Mann-Whitney U，视正态性而定）
  - 报告 Cohen's d + 检验力
- Gender 消费差异：同上方法
- Payment × 客单价：**单因素 ANOVA** + η²
- Payment × Product line 交叉

### 3.4 统计检验汇总表
- 每项检验列出：检验方法、原假设、统计量、p 值、效应量、检验力、结论

---

### 3.5 分层细分补充分析（追加）
- **评分分层**：低(≤5)/中(5.5-7.5)/高(≥8)三层，Kruskal-Wallis + 卡方全维度扫描
- **消费分层**：按 Total 四分位 Q1-Q4，产品线偏好倍率 + 人口统计差异检验
- **低评分诊断**：Rating≤5 订单的逐维度偏差分析，低评 vs 高评全维度对比

---

## 第四阶段：时间序列分析 → 产出 `04_时间序列分析.ipynb`

### 5.1 日粒度时序
- `groupby('Date')` 聚合：日销售额、日交易量、日平均客单价
- 折线图（静态 matplotlib + 交互 Plotly，带 hover 数据点）
- 7 日移动平均平滑
- 识别 Top 5 峰值日与低谷日，结合业务解读

### 4.2 周粒度
- 按周聚合（ISO week），观察周趋势
- 检验周末效应：工作日 vs 周末 **t 检验**（Cohen's d + 检验力）

### 4.3 月粒度
- 1月 vs 2月 vs 3月销售额柱状图 + 增长率标注
- 月度产品线结构变化（堆叠面积图）

### 4.4 时段分析（日内规律）
- 按小时聚合（10am–21pm）
- 销售额时段热力折线图
- 时段 × 产品线堆叠柱状图（识别品类-时段偏好）
- 时段 × 分店对比

### 4.5 时间序列分解（STL / Classical Decomposition）
- 日销售额序列的趋势-季节-残差分解
- 若季节成分明显，拟合基础 ARIMA 或 SARIMA

---

## 第五阶段：关联性与建模 → 产出 `05_建模分析.ipynb`

### 5.1 相关性分析
- 数值变量 Spearman + Pearson 相关矩阵
- seaborn heatmap + Plotly 交互热力图
- 重点解读：Rating vs Total、Quantity vs Unit price

### 5.2 回归分析
#### 模型 1：预测销售额 Total
- 特征工程：One-Hot 编码 Branch, Product line, Customer type, Gender, Payment；提取 Hour, DayOfWeek
- 多元线性回归（OLS，statsmodels）
- 完整诊断报告：
  - R² / Adjusted R² / F 检验
  - 各系数 t 检验 + 置信区间
  - **VIF 多重共线性诊断**
  - 残差图（残差 vs 拟合值、Q-Q、Scale-Location、Cook's distance）
  - Breusch-Pagan 异方差检验
  - 若违反假设 → 对数变换 / Box-Cox / 稳健标准误

#### 模型 2：预测 Rating
- 同上流程，特别注意解释度预期较低

### 5.3 聚类分析（探索性）
- **方案 A**：尝试构造客户标识
  - 若 Invoice ID 无法关联到客户，跳过传统 RFM
- **方案 B**：交易级聚类
  - 特征矩阵：Unit price, Quantity, Total, Rating, Hour（标准化处理）
  - K-Means：肘部法则（inertia）+ 轮廓系数（silhouette_score）定 k
  - DBSCAN 对比（eps 调参）
  - 聚类结果：各簇统计画像 + 业务命名
  - PCA 降维至 2 维可视化散点图

### 5.4 分类建模
#### 任务 1：预测 Customer type（Member/Normal，二分类）
- 逻辑回归 + 随机森林
- 训练/测试 7:3，分层抽样
- 混淆矩阵 + Precision/Recall/F1 + ROC-AUC
- 特征重要性排序

#### 任务 2：预测 Payment（三分类）
- 多项逻辑回归 / 随机森林
- 同上评估体系

---

## 第六阶段：综合可视化报告 → 产出 `06_综合仪表盘.html`

### 6.1 商业仪表盘（独立 HTML）
- 基于 ECharts 构建，包含：
  - **KPI 卡片行**：总销售额、交易总量、平均客单价、平均评分
  - **分店筛选器** + 联动更新全部图表
  - **销售趋势折线图**（日粒度，支持时间范围选择）
  - **产品线销售额柱状图**（可下钻到分店）
  - **支付方式占比饼图**
  - **评分分布直方图**
  - **时段热力图**（小时 × 星期几）

### 6.2 最终结论 Markdown
- 嵌入 ipynb 末尾或单独文件
- 最赚钱的分店与产品线排名
- 核心客户画像（典型客户特征锚定）
- 时间规律总结（最佳营业日/时段）
- 3-5 条可操作的业务建议

---

## 最终产出结构

```
D:\知识库与办公库\我的业务与我的工程\Supermarket-Sales\
├── About Dataset.txt                          # 原始数据说明
├── supermarket_sales - Sheet1.csv             # 原始数据
├── archive.zip                                # 原始压缩包
├── Supermarket-Sales_分析大纲_2026-07-09.md    # 本大纲（定稿）
├── 01_数据预处理.ipynb                         # 阶段一
├── 02_单变量EDA.ipynb                          # 阶段二
├── 03_交叉分析.ipynb                           # 阶段三
├── 04_时间序列分析.ipynb                       # 阶段四
├── 05_建模分析.ipynb                           # 阶段五
├── 06_综合仪表盘.html                          # 阶段六（独立仪表盘）
├── 清洗后数据.csv                              # 阶段一产出
└── 图表输出/                                  # 若 ipynb 外单独导出图片
```

---

## 讲解约定

每阶段执行过程中，我会同步解释：
1. **为什么用这个方法**（数学原理，控制在关键处讲透）
2. **代码每块在做什么**（不假设你已懂，从数据操作到函数参数逐一说明）
3. **结果怎么读**（p 值、效应量、检验力分别说明什么业务含义）
4. **如果换方法会怎样**（如 t 检验 vs Mann-Whitney 的选择逻辑）

每阶段完成后暂停，等你确认没问题再推进下一阶段。
