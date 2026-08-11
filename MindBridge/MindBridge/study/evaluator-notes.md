# MindBridge 评测框架学习笔记

> 来源：`evaluation/evaluator.py`

---

## IntentEvaluator 是什么

**一句话定义**：IntentEvaluator 是一个自动化"考官"，专门检验 MindBridge 的意图识别模块识别得准不准。

### 它解决什么问题

MindBridge 收到用户消息后，必须先判断用户的意图（是"投诉"？还是"退款"？还是"技术报错"？），再路由给对应 Agent。一旦意图识别错了，后面整条链路都会跑偏。IntentEvaluator 就是用来量化这个"判断准不准"的。

### 工作原理（代码级）

```
IntentEvaluator.evaluate(cases: List[IntentTestCase])
```

| 步骤 | 做什么 |
|------|--------|
| 1 | 拿一批带标签的测试用例（每条包含：用户消息 + 期望意图） |
| 2 | 把每条消息送进 `IntentRecognizer.recognize()` |
| 3 | 收集预测结果 vs 标注标签 |
| 4 | 用纯 Python 计算 Accuracy 和 Macro-F1 |
| 5 | 返回详细报告（每条预测 + 置信度 + 推理理由） |

### 两个核心指标

#### Accuracy（准确率）
```
accuracy = 预测正确的条数 / 总条数
```
- 简单直观，但**对类别不平衡敏感**
- 比如 8 条测试里有 7 条都是 "query"，傻模型全猜 "query" 也能得 87.5% 准确率

#### Macro-F1
```
对每个类别单独计算 F1 = 2×P×R / (P+R)
Macro-F1 = 所有类别的 F1 取平均
```
- **不受类别数量影响**，每个类别权重相同
- 即使某个类别测试样本很少（如 "greeting"），它的 F1 照样算进来
- 更真实反映模型在所有意图类别上的综合表现

#### 及格线
代码里 `PASS_THRESHOLD = 0.75`，即 accuracy < 75% 则该测试项标记为 `passed=False`。

### 内置测试用例（开箱即用）

```python
DEFAULT_INTENT_CASES = [
    IntentTestCase("我的订单什么时候到？",  "query"),
    IntentTestCase("帮我取消订单",          "request"),
    IntentTestCase("你们服务太差了！",       "complaint"),
    IntentTestCase("应用一直报500错误",      "technical"),
    IntentTestCase("为什么扣了两次款？",     "billing"),
    IntentTestCase("我要投诉，转人工！",     "escalation"),
    IntentTestCase("你好",                   "greeting"),
    IntentTestCase("修改我的邮箱地址",       "account"),
]
```
覆盖 8 类意图，调用 `POST /eval/run` 时如果不传自定义用例，默认跑这 8 条。

---

## 评测框架全局结构

```
EndToEndEvaluator.run()
  ├── IntentEvaluator       → Accuracy / Macro-F1
  ├── 对话质量评测循环
  │     └── LLMJudge        → relevance / accuracy / completeness / helpfulness
  ├── _detect_regressions() → 与上次基线对比，退化>5%报警
  └── _recommendations()    → 自动生成优化建议
```

---

## 常见混淆点

| 混淆 | 澄清 |
|------|------|
| Accuracy 越高越好？ | 不一定，类别不均衡时 Accuracy 虚高，要看 Macro-F1 |
| LLM Judge 的 "accuracy" 和 IntentEvaluator 的 "accuracy" 是同一个指标？ | **不是**。前者是 LLM 对 Agent 回复内容"信息是否正确"的主观评分（0~1浮点数）；后者是意图识别的分类正确率（0~1比例）。同名不同义。 |
| IntentEvaluator 需要外部 LLM 调用吗？ | **不需要**。它只调用本地的 `IntentRecognizer`，指标计算是纯 Python，不消耗 API token。 |

---

## 微产出任务（掌握检查用）

> 尝试用自己的话回答：如果我想评测 MindBridge 对"账单投诉"这类意图识别得准不准，应该怎么构造一个 `IntentTestCase`？Macro-F1 比 Accuracy 更适合在什么场景下用？

