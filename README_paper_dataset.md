# Link16 风格公开仿真数据集项目

本项目用于生成一个**公开信息范围内的 Link16 风格公开仿真数据集**，用于通信鲁棒性评估研究。

边界声明：
- 本项目**不是**任何真实系统、真实军标或真实战术链路的精确复刻。
- 本项目采用工程上保守、稳定、可复现的默认实现，用于构建数据集、指标与后续评估研究基础。

## 当前分支结构

项目当前包含两条并行分支：

1. `outputs/link16_style_paper_dataset/`
   - 旧分支
   - 基于旧链路与论文式传统标签
   - 主要用于保留已有实验结果

2. `outputs/link16_style_param_dataset/`
   - 新分支
   - 面向 Link16 参数画像重构
   - 当前只生成链路数据、11 个指标与趋势检查
   - **不**生成 AHP / 熵权 / GRA 标签

## Link16 参数化分支

新分支链路固定为：

`info bits -> CRC-16-CCITT -> RS(31,15) -> repeated 23×4 interleaving -> 5-bit grouping -> CCSK(5,32) -> MSK-style chip waveform -> dual-pulse-style framing -> hop shifting`

接收链固定为：

`front-end -> dehop -> dual-pulse combining -> MSK chip demod -> CCSK correlation/decision -> regroup -> deinterleaving -> RS decode -> CRC check`

### 关键实现口径

- `RS(31,15)` 通过 **galois** 库实现，作为新分支硬依赖。
- 严禁回退到纯 Python 手写有限域译码循环实现。
- `CCSK(5,32)` 使用 5 级 LFSR 生成的 m 序列作为参考码字，再构造 32 个循环移位码字。
- `CCSK` 码片通过 **MSK 风格恒包络复基带** 承载。
- `dual-pulse-style framing proxy` 使用唯一固定的 pulse combining 策略，ref/jam 保持一致。
- `time_overlap` 作用在**真实物理样本时间轴**上，而不是逻辑包索引。

### 两层 padding

新分支固定记录两层 padding，并在接收端分别剥离：

1. `interleaver padding`
2. `CCSK grouping padding`

## 11 个指标

正式指标名称固定为：

1. `X1 amplitude_change`
2. `X2 frequency_dispersion_change`
3. `X3 phase_offset`
4. `X4 spectral_overlap_ratio`
5. `X5 temporal_overlap_ratio`
6. `X6 spread_error_correction_capability`
7. `X7 spread_gain_capability`
8. `X8 white_noise_similarity`
9. `X9 coding_error_correction_capability`
10. `X10 coding_efficiency`
11. `X11 interleaving_degree`

### X1 ~ X3

`X1 ~ X3` 基于**同层级接收端观测信号**进行对比：

- `s_ref = ref 接收端复基带样本`
- `s_jam = jam 接收端复基带样本`

观测点固定为：

- **dehop 前**
- **解扩前**

这样做是为了避免把发射端和接收端层级差异混入调制域指标。

### X2 说明

`X2` 采用 **wavelet-detail-based surrogate**，即基于小波细节系数的频率离散度代理量。  
母小波固定为 `db4`，目标分解层数固定为 `3`；若样本长度不足，则自动降层到允许的最大层数。

### X4 说明

`X4_raw = spectral_case / 51` 是场景原始量。  
`X4_eval` 是方向统一后的收益型指标，因此 `raw` 和 `eval` 的方向不同。

### X6 ~ X11 说明

`X6 ~ X11` 都来源于新链路的输出统计，不冒充任何论文中未公开的系统原始公式。

- `X6`：CCSK 符号判决抗扰能力损失
- `X7`：CCSK 相关器主峰/旁瓣判别能力损失（PSR）
- `X8`：接收残差白噪声相似度变化
- `X9`：RS 块成功率损失
- `X10`：有效信息传输效率损失
- `X11`：同随机实例下交织开关的 paired-run 收益损失

## 扰动 profile 说明

新分支保留三类 disturbance profile：

- `comb_like_partialband`
- `broadband_overlap`
- `swept_partialband`

所有 profile 的比较都建立在**统一原生功率归一化之后**。  
并且 profile 机制已经校准，以满足冻结稿中的 benchmark 趋势约束：

`comb_like_partialband > swept_partialband > broadband_overlap`

## 趋势检查

新分支**不使用 `score_paper`**。  
趋势检查统一使用：

- 单指标均值趋势
- `proxy_trend_score = mean(X1_eval, ..., X11_eval)`

输出文件：

- `outputs/link16_style_param_dataset/trend_check.csv`

## 运行顺序

### 1. 先校准归一化参数

```powershell
python -m src.dataset.calibrate_link16_param_norm
```

### 2. 先做小样本 smoke

```powershell
python -m src.dataset.run_link16_param_dataset --limit 20 --serial
```

### 3. 再跑全量

```powershell
python -m src.dataset.run_link16_param_dataset
```

## 依赖

基础依赖见 `requirements.txt`。  
新分支特别要求：

- `galois`

如果环境缺失 `galois`，应先安装依赖，而不是退回到纯 Python 手写 RS 译码。
