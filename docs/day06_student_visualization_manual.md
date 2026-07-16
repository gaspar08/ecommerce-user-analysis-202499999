# 第6天下午学生实验手册：个人数据可视化项目

## 一、项目背景

第4天，你完成了电商用户数据清洗；第5天，你围绕A～E中的一个专题完成了个人统计分析。今天下午需要把数据和结论转换成清晰、可信并可用于网页展示的图表。

本任务必须独立完成。所有结果提交到自己的GitHub仓库。

## 二、学习目标

完成项目后，你应能：

1. 根据业务问题选择图表；
2. 使用Matplotlib绘制柱状图、散点图、折线图和构成图；
3. 优化标题、标签、图例、颜色和百分比格式；
4. 使用“观察—证据—边界”解释图表；
5. 将图表保存为第7天Flask可直接使用的PNG文件。

## 三、输入文件

开始前确认以下文件存在：

```text
output/day04_project/ecommerce_customer_cleaned.csv
output/day05_analysis/overall_metrics.csv
output/day05_analysis/segment_analysis.csv
output/day05_analysis/cross_analysis.csv
```

如果缺少文件，先完成对应日期的任务，不要复制其他同学的结果。

## 四、必交成果

```text
notebooks/day06_pm_student_visualization.ipynb

output/day06_visualization/
├── 01_category_bar.png
├── 02_behavior_scatter.png
├── 03_ordered_line.png
├── 04_composition_chart.png
├── day06_visualization_summary.png
└── chart_manifest.csv
```

不得修改文件名，否则第7天Flask和提交检查脚本无法自动找到成果。

## 五、开始项目

打开：

```text
notebooks/day06_pm_student_visualization.ipynb
```

填写：

```python
STUDENT_ID = "你的学号或GitHub用户名"
TOPIC = "A/B/C/D/E中的一个"
```

Notebook会自动寻找项目根目录，不需要填写复杂输出名称，也不要写`/Users/...`或`C:\...`形式的绝对路径。

## 六、检查点1：输入与问题定义

### 步骤1：运行输入检查

应看到：

- 清洗数据读取成功；
- 数据约5630行、22列；
- 三个第5天分析表读取成功；
- `Churn`只包含0和1。

### 步骤2：填写四个业务问题

参考结构：

```text
类别比较：不同______的______是否存在差异？
变量关系：______与______呈现什么关系？
有序变化：______如何随______阶段变化？
整体构成：全部用户由哪些______类别构成？
```

不要只写“画柱状图”或“画散点图”。问题必须说明分析对象和指标。

### 步骤3：填写图表选择理由

说明为什么该图表与数据结构匹配。例如：

> 登录设备是离散类别，目标是比较各类别用户数，因此选择柱状图。

## 七、任务1：类别比较柱状图

### 要求

- 使用第5天个人专题的主要分组字段；
- 至少计算`用户数`；
- 可以选择流失率、平均订单数或其他专题指标；
- 若纵轴为比例，标签必须同时写样本量；
- 类别过长时使用水平柱状图。

### 专题建议

| 专题 | 建议字段 | 建议问题 |
|---|---|---|
| A 用户生命周期 | `TenureGroup` | 不同任期阶段流失率是否有差异？ |
| B 投诉与满意度 | `Complain`或`SatisfactionScore` | 投诉状态或满意度与流失率有何差异？ |
| C 商品类别 | `PreferedOrderCat` | 不同偏好类别的用户数或流失率有何差异？ |
| D 支付方式 | `PreferredPaymentMode` | 不同支付方式的用户数或流失率有何差异？ |
| E 城市与设备 | `CityTier`或`PreferredLoginDevice` | 不同城市等级或设备的流失率有何差异？ |

输出：

```text
output/day06_visualization/01_category_bar.png
```

## 八、任务2：用户行为散点图

### 要求

- 从用户明细中选择两个数值字段；
- 一个点代表一个用户；
- 使用颜色区分`Churn`；
- 设置`alpha`，避免点完全遮挡；
- 图例中建议给出两类样本量。

### 可选变量组合

- `OrderCount`与`CashbackAmount`；
- `Tenure`与`CashbackAmount`；
- `HourSpendOnApp`与`OrderCount`；
- `DaySinceLastOrder`与`OrderCount`。

不要把第5天的分组汇总表当成用户明细画散点图。

输出：

```text
output/day06_visualization/02_behavior_scatter.png
```

## 九、任务3：有序阶段折线图

### 要求

本数据没有日期，因此本任务只能选择：

- `TenureGroup`；或
- `SatisfactionScore`。

如果使用`TenureGroup`，必须显式设置：

```python
TENURE_ORDER = [
    "新用户", "0-6个月", "7-12个月",
    "13-24个月", "24个月以上"
]
```

图表标题或横轴必须说明这是有序阶段比较。不得使用“月度趋势”“年度走势”或“历史变化”等说法。

输出：

```text
output/day06_visualization/03_ordered_line.png
```

## 十、任务4：整体构成图

### 判断规则

- 类别不超过5个，且各类别合计为整体：可使用饼图或环形图；
- 类别过多或比例接近：改用柱状图；
- 不使用3D饼图；
- 必须在Notebook中写明选择理由。

### 推荐字段

- `Churn`；
- `Complain`；
- `CityTier`；
- `PreferredLoginDevice`。

如果选择商品类别或支付方式，需要先判断类别数量；不适合饼图时应主动改用柱状图，这属于正确选择，不会扣分。

输出：

```text
output/day06_visualization/04_composition_chart.png
```

## 十一、检查点2：基础图表

运行Notebook中的自动检查，并人工确认：

- [ ] 四张图均已生成；
- [ ] 文件大小不是0；
- [ ] 柱状图和散点图已经完成；
- [ ] 折线图横轴具有明确顺序；
- [ ] 构成图的类别数量合理。

## 十二、检查点3：优化与解释

每张图都要检查：

- 标题；
- 横轴和纵轴；
- 单位；
- 百分比格式；
- 图例；
- 颜色含义；
- 样本量；
- 中文字体；
- 标签重叠；
- 结论边界。

每张图写三部分：

```text
观察：图中最重要的现象是什么？
证据：具体数值、百分点差和样本量是什么？
边界：这张图不能证明什么？
```

禁止把相关关系写成因果关系。

## 十三、任务5：2×2综合图

使用：

```python
fig, axes = plt.subplots(2, 2, figsize=(14, 10))
```

在四个子图中重新绘制核心图表。不要把四张PNG当作截图拼接。

统一：

- 标题风格；
- 流失与未流失的颜色；
- 百分比格式；
- 字体大小；
- 图表留白。

输出：

```text
output/day06_visualization/day06_visualization_summary.png
```

## 十四、任务6：图表清单

生成`chart_manifest.csv`，字段必须为：

```text
chart_id
file_name
business_question
chart_type
key_finding
limitation
```

共5行，登记4张独立图和1张综合图。不得保留“请填写”。

该文件将在第7天用于网页中的图表标题、说明和结论。

## 十五、综合结论

Notebook中填写：

1. 三条综合发现，每条都带数据证据；
2. 一条数据或方法局限。

字段解释提醒：

> `CashbackAmount`是返现金额，不是销售额、收入、成交金额、消费金额或GMV。

## 十六、检查点4：提交前检查

### 1. 重启运行

在Jupyter中执行：

```text
Kernel → Restart Kernel and Run All Cells
```

确认没有错误输出。

### 2. 运行检查脚本

在项目根目录执行：

```bash
python scripts/validate_submission.py
```

### 3. 提交GitHub

```bash
git add notebooks/day06_pm_student_visualization.ipynb output/day06_visualization
git commit -m "complete day06 data visualization"
git push
```

### 4. GitHub网页检查

- Notebook可以打开；
- 五张PNG可以预览；
- `chart_manifest.csv`可以查看；
- 没有教师答案和无关缓存文件。

## 十七、评分标准

| 评分项目 | 分值 |
|---|---:|
| 数据和指标准确性 | 20 |
| 图表选择与完成度 | 25 |
| 图表优化质量 | 25 |
| 分析结论与边界 | 15 |
| 代码规范与可复现性 | 10 |
| GitHub成果提交 | 5 |

详细评分说明见课堂任务PPT和成果物标准文件。

## 十八、常见问题

### 1. 中文显示为方框

重新运行字体设置单元；如果仍有问题，使用本机已安装的中文字体，并重新保存PNG。

### 2. 找不到第4天数据

从项目根目录启动Jupyter，并确认先完成Day04。不要修改`find_workspace_root()`。

### 3. 图表标签重叠

增大`figsize`、改用水平柱状图、旋转横轴标签或减少不必要文字。

### 4. 散点全部堆在一起

减小点大小、降低`alpha`，必要时添加轻微抖动，但必须说明处理方式。

### 5. 饼图类别太多

改用排序后的柱状图，并在选择理由中写明“类别较多，柱状图更便于比较”。

### 6. 保存的图片是空白

先执行`fig.savefig()`，再关闭图表；确保保存的是对应的`fig`对象。

