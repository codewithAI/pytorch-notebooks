# PyTorch 2.x 实战 Notebook 合集

> **B 站 UP 主：`nn思嗒嘀`（nnStudy）** 官方开源教学代码库  
> 告别网上过时的 PyTorch 0.x `Variable` / `.data[0]` / `volatile=True` 报错教程，所有 Notebook 均在 **PyTorch 2.x + CPU 笔记本** 实测 1 秒跑通出高清中文图，可直接用于高校机器学习/深度学习期末实验与课程设计。

如果这组代码帮你快速跑通了实验、看懂了原理，欢迎右上角点一个 **Star ⭐** 支持持续更新！

---

## 目录导航（持续更新）

| 集数 | 主题 | 核心内容与配套产出 | 目录 |
|---|---|---|---|
| **Ep01** | **线性回归 + 梯度下降（3D 可视化）** | 20 行现代 PyTorch 2.x 极简核心版、`optimizer.zero_grad()` 漏清零梯度爆炸对照实验、自动求导与反向传播课后自测笔记（含 2 张高清中文实验图） | [`ep01_linear_regression/`](./ep01_linear_regression/) |
| **Ep02** | 多层神经网络（MLP）与手写数字识别 | 筹备更新中（点 Star 不迷路） | `coming soon` |
| **Ep03** | 决策树 / 逻辑回归 / K-Means 期末全家桶 | 筹备更新中 | `coming soon` |

---

## 三步快速运行

1. 克隆或下载本仓库（点击右上角绿色 **Code → Download ZIP** 解压即可）：
   ```bash
   git clone https://github.com/codewithAI/pytorch-notebooks.git
   cd pytorch-notebooks/ep01_linear_regression
   ```
2. 确认本机已有基础依赖（CPU 环境即可，无需 GPU、无需下载外部大数据集）：
   ```bash
   python -m pip install "torch>=2,<3" matplotlib "numpy<2"
   ```
3. 在 Jupyter Lab / VS Code 中打开 `01_pytorch_linear_regression_minimal.ipynb`，点击 **Run All / 全部运行**，即可直接生成可直接贴入实验报告的 `fig1_fit_and_loss.png` 与 `fig2_zero_grad_bug.png`。

---

## 交流与国内直链

- **B 站主页**：搜索 **`nn思嗒嘀`**（每集均配 5 分钟 3D 可视化动画与逐块 Notebook 解说）
- **进不去 GitHub 的同学**：关注 B 站 **`nn思嗒嘀`** 后私信回复数字 **`1`** 获取国内网盘直链。
- 欢迎提 Issue 贴出报错信息或你想看下一期拆解的期末实验题目！
