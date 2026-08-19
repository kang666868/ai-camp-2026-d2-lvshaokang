# 混凝土裂缝图像初步筛查

本项目使用真实混凝土表面照片，将图像初步分类为 `crack` 或 `no_crack`，供设施维护人员安排人工复核。它不用于现场检查、工程师判断或安全鉴定。

## 数据

- 数据集：Surface Crack Detection
- 发布者：Arun Pandian R
- 来源：https://www.kaggle.com/datasets/arunrk7/surface-crack-detection
- 许可标签：Data files © Original Authors
- 本地位置：`data/raw/Positive` 与 `data/raw/Negative`

下载并解压完整数据集后，先运行以下命令。程序会验证两个类别各有 20,000 张图像：

```powershell
.\.venv\Scripts\python.exe train.py --check-data
```

预期输出包含：

```text
REAL DATA CHECK PASSED
counts: {'Negative': 20000, 'Positive': 20000}
```

不要提交 `data/raw/` 中的原始图像。

## 环境与安装

需要 Python 3 和 PowerShell。创建虚拟环境并安装依赖：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 运行

先运行测试：

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

使用相同的真实数据子集、固定随机种子和相同的数据划分运行多数类基线：

```powershell
.\.venv\Scripts\python.exe train.py --model baseline --max-per-class 600 --seed 2026
```

运行小型卷积神经网络：

```powershell
.\.venv\Scripts\python.exe train.py --model cnn --epochs 2 --max-per-class 600 --seed 2026
```

程序为每个类别最多选择 600 张图像，并按每类 75% 训练、25% 测试划分。因此本次比较使用 900 张训练图像和 300 张测试图像。输出写入 `runs/<model>.json` 和 `runs/<model>-errors.png`。

## 已保存结果

以下结果来自 `runs/baseline.json` 与 `runs/cnn.json`，均使用 `--max-per-class 600 --seed 2026`：

| 指标 | 多数类基线 | SmallCNN（2 epochs） |
| --- | ---: | ---: |
| 准确率 | 0.5000 | 0.8133 |
| 裂缝精确率 | 0.5000 | 0.8917 |
| 裂缝召回率 | 1.0000 | 0.7133 |
| 裂缝漏检数 | 0 | 43 |

SmallCNN 的训练损失从 0.6818 降至 0.6186。其混淆矩阵按行表示真实标签、按列表示预测标签，标签顺序为 `no_crack`、`crack`：

```text
[[137, 13],
 [ 43, 107]]
```

一个保存的失败案例为 `data/raw/Positive/09570.jpg`：真实标签是 `crack`，CNN 预测为 `no_crack`。错误样本图像见 `runs/cnn-errors.png`。

## 项目结构

```text
models.py              SmallCNN 模型定义
train.py               数据检查、训练、评估与结果保存
tests/test_models.py   模型形状、数据划分和漏检统计测试
runs/                  本次运行生成的指标与错误图像
report.md              每日书面报告
presentation.pptx      3 分钟答辩演示文稿
submission.json        提交清单
```

## 限制

本项目使用数据集中的固定随机子集和随机划分，不能代表所有现场光照、表面状况、拍摄设备或结构类型。当前 CNN 在测试集中漏检了 43 个真实裂缝，输出必须由人工复核，不能代替任何安全决策。
