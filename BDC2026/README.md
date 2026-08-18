# BDC2026 项目镜像

> THU-BDC2026 大数据挑战赛 C 题（量化投资中的机器学习）项目快照，存放于本博客仓库的 `BDC2026/` 目录，不参与 Hexo 博客构建。

## 目录说明

```text
BDC2026/
├── docs/
│   ├── 方案.md            # 七步策略主文档（数据 → 特征 → 样本 → 切分 → 训练融合 → 精排 → 评分）
│   └── 升级方案.md        # baseline 一步到位升级路线（多模型融合 / Walk-forward / 两阶段选股）
└── baseline_code/         # 代码快照（详见其中 README.md）
    ├── code/src/          # 多模型融合选股代码
    ├── test/              # 评分脚本
    ├── data/              # 股票池、验证日期等小文件
    └── OPTIMIZE_LOG.md    # AutoML 实验日志
```

## 核心思路

```text
用历史行情和可解释的特征体系训练排序模型
先从沪深300股票池中召回Top30候选池
再通过精排选出最终Top5和权重
提交result.csv，由未来真实行情决定成绩
```

## 代码要点（baseline_code/）

- **模型**：`StockTransformer` + `XGBRanker` + `LGBMRanker` 多模型融合
- **推理**：两阶段 —— Top30 召回 → 精排 Top5（硬门控 / 行业约束 / 相关性约束 / 均值-方差权重优化）
- **标签**：绝对收益 / 超额收益 / 排序 / 方向 / 波动率五种口径
- **特征**：158+39 量价特征 + 申万行业 + 市场状态 + 横截面特征
- **验证**：Walk-forward 滚动验证 + 比赛口径 `final_score`
- **调参**：全部参数支持 `BDC_*` 环境变量覆盖

运行方法：进入 `baseline_code/`，`uv sync` → `python code/src/train.py` → `python code/src/predict.py`。
