# 七 · RVC v2 语音模型

> 「甜？有点糊？总之是少女，炼得有点久忘了」—— 来点电子盐

RVC（Retrieval-based Voice Conversion）v2 语音转换模型，音色：**七**。

---

## 模型信息 / Model Info

| 项目 | 值 |
| --- | --- |
| 模型名 | 七 (xiaoqi) |
| 训练者 | 来点电子盐 |
| 架构 | RVC v2 |
| 采样率 | 40 kHz (40k) |
| f0 | 有（f0 = 1，支持变调推理） |
| 训练轮次 | 200 epoch |
| 特征索引 | faiss `IVF2051,Flat`，nprobe = 1，768 维 / 80019 条向量 |
| 模型体积 | `xiaoqi.pth` ≈ 53 MB / `*.index` ≈ 241 MB |
| 精度 | 权重以 half 存储（推理可直接用） |

## 文件说明 / Files

| 文件 | 用途 |
| --- | --- |
| [`xiaoqi.pth`](https://github.com/bydsmg/xiaoqi-rvc-model/releases/download/v1.0.0/xiaoqi.pth) | 主模型权重，必需 |
| [`added_IVF2051_Flat_nprobe_1_xiaoqi_v2.index`](https://github.com/bydsmg/xiaoqi-rvc-model/releases/download/v1.0.0/added_IVF2051_Flat_nprobe_1_xiaoqi_v2.index) | 特征检索索引，提升音色相似度，建议加载 |

两个文件都在 **Releases** 里下载（仓库不直接托管大文件）。

| 文件 | 大小 | SHA256 |
| --- | --- | --- |
| `xiaoqi.pth` | 52.7 MB | `ae3db19d250a81ea3cec93db15970375c22480455e2efbf0d3e59cacb88a7b7b` |
| `*.index` | 241.1 MB | `0c9040fa5fd49a66ad4751247cca05aa9ccfddece932b7248d9c03a1479c72fc` |

> 下载后建议核对哈希：`certutil -hashfile xiaoqi.pth SHA256`

## 使用方法 / Usage

### 1. 放置文件

RVC 项目根目录下：

```
Retrieval-based-Voice-Conversion-WebUI/
├── assets/weights/xiaoqi.pth
└── logs/xiaoqi/added_IVF2051_Flat_nprobe_1_xiaoqi_v2.index
```

### 2. WebUI 推理

1. 启动 WebUI，进入「模型推理」页
2. 刷新音色列表，选择 `xiaoqi.pth`
3. 音高算法选 `rmvpe`（质量最好）或 `pm`
4. 检索特征占比（index rate）建议 `0.5 ~ 0.75`，太高会糊、太低会跑音
5. 变调：男声→女声约 `+12`，女声→女声 `0`

### 3. 命令行 / API

```python
from infer.modules.vc.modules import VC
# 或使用 tools/rvc_for_realtime.py 做实时变声
```

配合 `configs/v2/40k.json` 使用，与 40k v2 底模匹配。

## 音色说明

- 甜、偏少女，高频有点毛刺/糊感，属于 200 epoch 早期收敛的典型状态
- 长句尾音容易发飘，建议切片推理后再拼接
- 情绪起伏大的素材会轻微失真，属于训练集覆盖不足，不是文件损坏

## 许可 / License

模型权重：**CC BY-NC-SA 4.0** —— 署名、非商业、相同方式共享。
代码示例：MIT。

## 使用条款 / Terms

- 仅限个人学习、研究、非商业创作
- 使用时请署名原作者：**来点电子盐**
- 禁止用于伪造他人身份、诈骗、虚假新闻、色情内容
- 禁止未经本人同意克隆真人声音并公开传播
- 二次分发请保留本 README 与署名

## 致谢 / Credits

- 模型训练：**来点电子盐**
- 框架：[Retrieval-based-Voice-Conversion-WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)
- 底模：RVC v2 40k 预训练模型

---

*本仓库仅做模型归档与分发，不含训练数据。*
