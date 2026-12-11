## 七 · RVC v2 语音模型 v1.0.0

音色：**七**（甜，偏少女，200 epoch 早期收敛，高频略糊）

### 文件

| 文件 | 大小 | SHA256 |
| --- | --- | --- |
| `xiaoqi.pth` | 53 MB | `__PTH_SHA__` |
| `added_IVF2051_Flat_nprobe_1_xiaoqi_v2.index` | 241 MB | `__IDX_SHA__` |

### 参数

- 架构：RVC v2
- 采样率：40 kHz
- f0：有（支持变调）
- 训练轮次：200 epoch
- 索引：faiss `IVF2051,Flat`，nprobe = 1，768 维 / 80019 条向量
- 权重精度：half

### 快速上手

```
assets/weights/xiaoqi.pth
logs/xiaoqi/added_IVF2051_Flat_nprobe_1_xiaoqi_v2.index
```

WebUI → 模型推理 → 选 `xiaoqi.pth` → 音高算法 `rmvpe` → index rate `0.5~0.75`。

### 说明

- 训练：来点电子盐
- 许可：模型权重 CC BY-NC-SA 4.0，代码 MIT
- 禁止伪造身份、诈骗、虚假内容、色情内容与商业售卖
- 二次分发请保留署名
