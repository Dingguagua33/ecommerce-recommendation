markdown
# 源代码说明

## 项目结构
ecommerce-recommender-system/
├── notebooks/ecommerce_recommender.ipynb # 核心实现
├── run.py # 一键运行脚本
├── requirements.txt # 依赖配置
├── .gitignore # Git忽略规则
├── data/ # 数据目录
├── saved_models/ # 模型保存目录
├── logs/ # 日志目录
├── docs/ # 项目文档
└── 附录/ # 实验报告附件

## 核心代码模块说明

### 1. 数据处理模块 (DataProcessor类)
**文件位置**: notebooks/ecommerce_recommender.ipynb (单元格3-4)

**功能**:
- 数据加载与清洗
- 用户行为权重分配（浏览=1，加购=3，购买=5）
- 稀疏用户/商品过滤
- 用户-商品交互矩阵构建

**关键实现**:
```python
# 事件权重映射
event_weights = {'view': 1, 'addtocart': 3, 'transaction': 5}
self.events['weight'] = self.events['event'].map(event_weights)

# 过滤稀疏用户和商品（最小交互次数为3）
min_user_events = 3
min_item_events = 3

2. 模型实现模块
(1) 基线模型 (BaselineModels类)
位置: 单元格5

包含模型:

热门商品推荐

基于用户的协同过滤

基于商品的协同过滤

(2) 高级模型 (AdvancedModels类)
位置: 单元格6

包含模型及参数:

ALS模型: factors=64, regularization=0.1, iterations=15

BPR模型: factors=64, iterations=100

LightGBM模型: n_estimators=100, learning_rate=0.1, max_depth=7

XGBoost模型: n_estimators=100, learning_rate=0.1, max_depth=7

(3) 混合推荐系统 (HybridRecommender类)
位置: 单元格7

实现特点:

ALS/BPR模型推荐 + 内容相似度

可调节融合权重 alpha=0.7

TF-IDF商品内容特征提取

3. 评估模块 (Evaluator类)
位置: 单元格8

评估指标:

Precision@K

Recall@K

NDCG@K

F1分数

覆盖率

关键方法:
def evaluate_model(self, recommender, model_type='als', top_n_list=[5,10,20])
def _calculate_precision_recall(self, pred_items, true_items, top_n)
def _calculate_ndcg(self, pred_items, true_items, top_n)
代码运行流程
主要执行顺序 (notebook单元格顺序):
单元格1: 安装依赖包

单元格2: 导入所有库

单元格3-4: 数据加载与预处理

单元格5: 训练基线模型

单元格6: 训练高级模型

单元格7: 构建混合推荐

单元格8: 模型评估

单元格9-10: 结果分析与可视化

单元格11-13: 示例推荐与模型保存

关键参数配置
数据参数:
数据采样比例: sample_frac=0.3

训练测试分割: test_size=0.2

最小用户交互: min_user_events=3

最小商品交互: min_item_events=3

模型参数:
# ALS参数
factors=64, regularization=0.1, iterations=15

# LightGBM参数  
n_estimators=100, learning_rate=0.1, max_depth=7

# 混合推荐权重
alpha=0.7  # 模型权重 vs 内容权重
关键算法实现
1. 协同过滤相似度计算
# 基于用户的协同过滤
user_similarity = cosine_similarity(train_sparse)

# 基于商品的协同过滤  
item_similarity = cosine_similarity(train_sparse.T)
2. GBDT特征准备
正样本: 有交互的用户-商品对

负采样: 为每个用户采样未交互的商品

特征: 用户统计特征 + 商品统计特征 + 商品属性

3. 混合推荐分数融合
# 模型分数与内容分数加权融合
combined_score = alpha * model_score + (1 - alpha) * content_score
依赖库说明
主要依赖:
implicit: ALS、BPR隐式反馈推荐算法

lightgbm/xgboost: 梯度提升树模型

scikit-surprise: 传统推荐算法

scikit-learn: 机器学习工具库

数据处理:
pandas: 数据操作

numpy: 数值计算

scipy: 稀疏矩阵处理

可视化:
matplotlib: 基础绘图

seaborn: 统计可视化

代码特点
模块化设计: 每个功能封装为独立类

可配置性: 关键参数可灵活调整

完整评估: 多维度评估指标

易于扩展: 支持添加新模型和特征

生产就绪: 包含模型保存、日志记录等功能
注: 完整代码请查看 notebooks/ecommerce_recommender.ipynb 文件