# Model Atlas · 模型架构图谱

[打开交互式图谱](https://xujiaz2000.github.io/model-atlas/)

从整体架构进入单层计算图，查看算子输入输出、公式、实现与原始资料。单击节点查看详情，双击展开子图。按 `M` 打开模型列表，用中英文型号或架构关键词筛选。按 `/` 在当前图谱内搜索，按 `[` 和 `]` 切换相邻有效层，按 `0` 让画布适应窗口。分享当前地址可直接定位到选中的模块和标签页。

| 模型入口 | 适合从这里开始 |
| --- | --- |
| [DeepSeek-V4.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4.1-flash) | 搜索 L25，回溯解码层复用的 KV 和稀疏选位。 |
| [DeepSeek-V4-Flash](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-flash) | 在 43 层调度表中对比 L0 的纯滑窗、L2 的 CSA 和 L3 的 HCA。 |
| [DeepSeek-V4-Pro](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-pro) | 检查首两层 HCA、CSA 的 Top-1024 和 384 选 6 的专家路由。 |
| [Qwen4 系列](https://xujiaz2000.github.io/model-atlas/#model=qwen4) | 进入[公开版本对照](https://xujiaz2000.github.io/model-atlas/#model=qwen4&view=compare)，从共用架构跳到两个具体检查点。 |
| [Qwen4-35B-A3B](https://xujiaz2000.github.io/model-atlas/#model=qwen4-35b-a3b) | 打开 L1 的 N-gram 嵌入路径，追踪 40 层主干中的 GDN 和 QSA。 |
| [Qwen3.8-Flash-Next](https://xujiaz2000.github.io/model-atlas/#model=qwen3.8-flash-next) | 对照 48 层架构预览版中的 GDN、稀疏选块与多词预测。 |
| [Kimi K3.1 Pro](https://xujiaz2000.github.io/model-atlas/#model=kimi-k3.1-pro) | 从 93 层调度表查看 KDA 与 Gated DSA，追踪潜空间专家和视觉编码器。 |
| [GLM-5.4](https://xujiaz2000.github.io/model-atlas/#model=glm-5.4) | 搜索 L27，对照同一物理层在两轮计算中的位置。未公开的实现用伪代码表示。 |
| [GLM-5.3](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3) | 追踪 L3 复用的 L2 选位结果，区分跨层共享的下标和各层自己的 KV。 |
| [GLM-5.3-Flash](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3-flash) | 从 34 层 KDA 与 11 层 DSA 进入状态递推、四键池化和 mHC。 |
| [MiMo-V2.6-Flash](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-flash) | 核对 39 层滑窗与 9 层全局注意力，查看视觉和音频输入。 |
| [MiMo-V2.6-Pro](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-pro) | 对照 70 层主干、MTP 参数和独立的 DFlash 草稿网络。 |
| [MiniMax-M3.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=minimax-m3.1-flash) | 展开稀疏注意力查看分组选块，进入 MoE 查看路由专家。 |

Qwen4 系列页只展示公开实例的共通机制与差异。各具体型号单独列出配置和层序。两款 MiMo-V2.6 采用首发 RL 版的分片映射，另附 MOPD 配置。权重索引按 safetensors 文件头展示，MiMo 附加的 `mask_embedding.pt` 不计入该索引。GLM-5.4 仅依据公开架构资料拆解，未提供权重索引。

## 运行与发布

下载仓库后直接打开 `index.html` 即可离线浏览。网页不运行推理，也不包含模型权重。外部文档与分片链接需要联网。

GitHub Pages 从 `main` 分支根目录发布。各模型的结构和数据位于 `models/`，注册逻辑位于 `registry.js`。新增模型时在 `index.html` 中按数据、模型的顺序加载相应脚本，并保留资源的相对路径。每个型号调用一次 `registerModel`。同一系列可共享画图函数，每一款的配置、层序与分片索引应独立核验。

交互方式参考 [Model Atlas · MiniMax-M3](https://cxy-katrina.github.io/model-atlas/)。模型资料见图谱内的来源链接。DeepSeek 参考代码、Lobe Icons、KaTeX、Inter 与 IBM Plex Mono 的许可随 [assets](assets/) 分发。
