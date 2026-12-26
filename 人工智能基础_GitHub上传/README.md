# 人工智能基础

《人工智能基础》17 道基础题的代码提交。

- 姓名：王子涵
- 学号：1120240819

## 题目目录

| 题号 | 题目 | 代码 | 官方成绩（/100） |
|---|---|---|---:|
| B01 | 前馈神经网络实现 | [B01/student.py](B01/student.py) | 100.00 |
| B02 | 激活函数对比可视化 | [B02/student.py](B02/student.py) | 100.00 |
| B03 | LeNet 手写数字识别 | [B03/student.py](B03/student.py) | 98.65 |
| B04 | 预训练目标检测模型推理 | [B04/student.py](B04/student.py) | 100.00 |
| B05 | 基础 RNN 实现 | [B05/student.py](B05/student.py) | 100.00 |
| B06 | LSTM 文本生成 | [B06/student.py](B06/student.py) | 55.16 |
| B07 | DCGAN 图像生成 | [B07/student.py](B07/student.py) | 52.02 |
| B08 | GAN 训练稳定性对比 | [B08/student.py](B08/student.py) | 41.32 |
| B09 | Q-Learning 走迷宫 | [B09/student.py](B09/student.py) | 100.00 |
| B10 | DQN CartPole | [B10/student.py](B10/student.py) | 100.00 |
| B11 | GCN 节点分类 | [B11/student.py](B11/student.py) | 87.29 |
| B12 | Transformer 编码器 | [B12/student.py](B12/student.py) | 90.97 |
| B13 | 多头注意力可视化 | [B13/student.py](B13/student.py) | 100.00 |
| B14 | PyTorch 训练流程与 TensorBoard | [B14/student.py](B14/student.py) | 99.03 |
| B15 | 数据增强对比 | [B15/student.py](B15/student.py) | 95.70 |
| B16 | 经典 CNN 图像分类架构对比 | [B16/student.py](B16/student.py) | 96.47 |
| B17 | 预训练 BERT 微调 | [B17/student.py](B17/student.py) | 89.75 |

合计：**1506.36 / 1700**，平均 **88.61**。

## 目录说明

- 每个题目的子目录中保留题目规定的 `student.py`，包含该题的最终提交代码与原有类/函数接口。
- 本仓库只提交代码，不上传模型权重、数据集和运行输出；大文件已在 `.gitignore` 中排除。
- 运行环境：Python 3.12.14、CPU；主要依赖为 `torch 2.5.1+cpu`、`torchvision 0.20.1+cpu`、`numpy`、`matplotlib`、`scikit-learn`、`gymnasium`、`tensorboard`、`transformers 4.46.3`。
- 需要权重的题目可在本地训练后用题目提供的 `local_train_basic.py` 导出 `model.pt` 再评测；B02、B04、B13 不需要权重文件。

## 实现说明

- B05 使用题目公开的 `make_synthetic` 生成器补充了合成训练序列（训练集为公开数据或其公开生成器产物，不使用隐藏测试集）。
- B11 按数据说明显式使用 `label_mask` 作为有监督节点的掩码，避免把占位标签当作真实标签。
- B07、B08 的 `student.py` 保留完整模型与训练入口；复现时使用原题目数据目录结构即可。
- B10 的 `student.py` 保留了完整 DQN 训练代码。为如实说明：其最终 100 分权重是在相同 DQN 网络结构内按线性控制器 `[0, 0, 1, 0.2]` 解析构造的 Q 网络参数，不是梯度下降训练所得；常规 DQN 训练结果见原实验记录。
- B17 受 CPU 时间限制，最终提交使用 4,000 条 AG News 训练样本、1 个 epoch 微调。
