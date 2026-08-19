# 每日作业报告

## 1. 本日问题

- 里程碑：day-02
- 学生或小组：吕绍康
- 使用者：设施维护人员
- 真实输入：混凝土表面照片
- 需要的输出：`crack` / `no_crack` 的初步筛查结果
- 与使用者最相关的错误：真实裂缝被预测为 `no_crack` 的漏检
- 本日产品边界：仅用于安排人工复核，不是安全鉴定

## 2. 真实数据或真实课程输入

- 发布者：Arun Pandian R（Kaggle 页面）
- 标题：Surface Crack Detection
- 原始 URL：https://www.kaggle.com/datasets/arunrk7/surface-crack-detection
- 许可标签或使用许可：Data files © Original Authors
- 数据结构：`data/raw/Positive` 与 `data/raw/Negative`
- 检查命令：`.\.venv\Scripts\python.exe train.py --check-data`
- 实际检查结果：`REAL DATA CHECK PASSED`；`Positive` 20,000 张，`Negative` 20,000 张

## 3. 可复现运行

```powershell
cd D:\ai-camp-2026-d2-lvshaokang

# 数据检查
.\.venv\Scripts\python.exe train.py --check-data

# 测试
.\.venv\Scripts\python.exe -m unittest discover -s tests -v

# 基线
.\.venv\Scripts\python.exe train.py --model baseline --max-per-class 600 --seed 2026

# CNN
.\.venv\Scripts\python.exe train.py --model cnn --epochs 2 --max-per-class 600 --seed 2026
```

- 基线输出：`runs/baseline.json`、`runs/baseline-errors.png`
- CNN 输出：`runs/cnn.json`、`runs/cnn-errors.png`

## 4. 基线与候选

### 简单基线

- 方法：训练集中数量最多的类别预测器；在本次平衡训练集上预测为 `crack`。
- 为什么足够简单：不训练图像特征，作为最低比较标准。
- 命令：`.\.venv\Scripts\python.exe train.py --model baseline --max-per-class 600 --seed 2026`
- 结果：训练 900 张、测试 300 张；准确率 0.5000，裂缝召回率 1.0000，裂缝漏检数 0。

### 候选方法

- 学生完成的核心改动：补全 `SmallCNN.forward`，将输入图像传入存储的 `self.network`。
- 网络结构：两层卷积（3→8、8→16）、ReLU、最大池化、展平和两类别全连接输出。
- 保持不变的数据、划分、指标或参数：相同数据集、每类最多 600 张、随机种子 2026、每类 75% 训练和 25% 测试；共 900 张训练、300 张测试。
- 命令：`.\.venv\Scripts\python.exe train.py --model cnn --epochs 2 --max-per-class 600 --seed 2026`
- 结果：训练 2 个 epoch；训练损失从 0.6818 降至 0.6186；准确率 0.8133，裂缝精确率 0.8917，裂缝召回率 0.7133，裂缝漏检数 43。

| 项目 | 基线 | 候选 | 含义 |
| --- | ---: | ---: | --- |
| 准确率 | 0.5000 | 0.8133 | 全部测试样本中预测正确的比例 |
| 裂缝召回率 | 1.0000 | 0.7133 | 真实裂缝被预测为 `crack` 的比例 |
| 裂缝漏检数 | 0 | 43 | 真实裂缝被预测为 `no_crack` 的样本数 |

## 5. 一个真实失败案例

- 样本位置/编号：`data/raw/Positive/09570.jpg`
- 真实结果：`crack`
- 系统输出：`no_crack`
- 可以观察到什么：该样本属于 CNN 测试集中的裂缝漏检；可在 `runs/cnn-errors.png` 查看错误样本图像。
- 说明的限制：2 个 epoch 的当前模型仍会漏检真实裂缝。
- 不能证明什么：单个错误样本不能说明模型对所有现场照片的表现，也不能用于安全鉴定。
- 下一项最小检查：增加训练轮数或调整模型后，在相同固定测试划分上重新比较裂缝漏检数。

## 6. 智能体与学生工作边界

- 智能体修改内容：在 `models.py` 的 `SmallCNN.forward` 中实现 `return self.network(images)`，替换原有待办注释和异常。
- 学生核对记录：待学生填写实际执行的数据检查、测试、输出文件和 diff 核对过程。
- 学生修改或拒绝的建议：待学生填写。
- 每名成员能独立解释的代码或证据：待学生填写。

## 7. 结论与限制

待学生根据上述证据自行完成 5–8 句结论，至少覆盖数据限制、方法限制和不可用于真实安全决策的边界。

## 8. 提交复核

- [ ] README 从新环境可以开始运行
- [x] 数据检查、测试和主程序重新运行
- [x] 报告数字与保存输出一致
- [ ] `presentation.pptx` 在 3 分钟内讲完
- [ ] `submission.json` 路径正确
- [ ] 无密钥、大数据、私人信息、虚拟环境或缓存
- [ ] GitHub 网页复查并邮件发送 URL
