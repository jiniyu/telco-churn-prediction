# 数据来源与处理说明

## 数据来源

IBM Telco Customer Churn（Kaggle 公开数据集，7032 行 × 19 列），字段含 customerID、gender、SeniorCitizen、Partner、Dependents、tenure、PhoneService、InternetService、Contract、MonthlyCharges、TotalCharges、Churn 等。

## 获取方式

在 Kaggle 搜索 `Telco Customer Churn` 下载官方 CSV（常见文件名 `WA_Fn-UseC_-Telco-Customer-Churn.csv` 或 `Telco_Customer_Churn.csv`），重命名为 `train.csv` 放入 `src/`。若使用已拆分版本，保持列名一致即可。

**本仓库不分发、不镜像任何原始数据文件**，也不包含数据快照、缓存或含个人信息的样本。

## 字段与规模

7032 行 × 19 列，目标变量 `Churn`（流失率 26.58%）；数值字段 tenure、MonthlyCharges、TotalCharges，其余为类别字段。

## 处理方式

TotalCharges 转数值、缺失与重复检查、去重（6982 行）→ 类别编码 → 构造 18 个派生特征（共 36 个）→ 分层 80/20 划分 → 标准化 + SMOTE + GridSearchCV → ROC / PR / 混淆矩阵 / 特征重要性与排列重要性 → 业务建议。

## 隐私与合规

- 仓库内只有源代码、文档与聚合统计结果；不含原始明细数据、密钥、身份信息或临时缓存。
- 整理时已移除源文件中的姓名、学号、本机绝对路径等标识；所有路径改为项目内相对路径。
- 使用课程 / 竞赛 / 第三方数据时，请先向提供方取得授权并遵守其许可与引用要求。
- 若自备数据含用户生成内容（评论、账号、联系方式），请自行完成脱敏后再运行。
