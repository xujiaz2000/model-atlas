# Model Atlas · 模型架构图谱

[打开交互式图谱](https://xujiaz2000.github.io/model-atlas/)

从整体架构进入单层计算图，查看算子输入输出、公式、实现与原始资料。单击节点查看详情，双击展开子图。

点击左上角的模型名或按 `M` 打开系列菜单。悬停或点选系列，再选择具体型号。型号按发布时间从新到旧排列，点击「发布时间」可反转顺序。也可以搜索中英文名称或架构关键词，用 ↑ ↓ 移动、→ 进入、← 返回，按 Enter 打开型号。

按 `/` 在当前图谱内搜索，按 `[` 和 `]` 切换相邻有效层，按 `0` 让画布适应窗口。分享当前地址可直接定位到选中的模块和标签页。

| 模型入口 | 发布时间 | 适合从这里开始 |
| --- | --- | --- |
| [DeepSeek-V4.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4.1-flash) | [2026-09-10](https://api-docs.deepseek.com/zh-cn/updates/) | 打开 [CED 执行路径](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4.1-flash&view=ced)，再[追踪 L25 的主 KV 与 Top-K](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4.1-flash&view=csa2&layer=25)。 |
| [DeepSeek-V4-Pro](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-pro) | [2026-08-13](https://api-docs.deepseek.com/zh-cn/updates/) | [CSA 与 HCA](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-pro&view=attention&layer=2) · 对照 Top-1024 和全部完整块，首两层使用 HCA。 |
| [DeepSeek-V4-Flash](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-flash) | [2026-07-31](https://api-docs.deepseek.com/zh-cn/updates/) | [混合注意力](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4-flash&view=attention&layer=2) · 在 43 层中切换 L0 的滑窗、L2 的 CSA 和 L3 的 HCA。 |
| [Qwen4-35B-A3B](https://xujiaz2000.github.io/model-atlas/#model=qwen4-35b-a3b) | [2026-12-04](https://github.com/QwenLM/Qwen4) | [四层分组](https://xujiaz2000.github.io/model-atlas/#model=qwen4-35b-a3b&view=group&op=slot1) · 40 层共 10 组，仅首组 L1 有 N-gram 注入。 |
| [Qwen3.8-Flash-Next](https://xujiaz2000.github.io/model-atlas/#model=qwen3.8-flash-next) | [2026-08-26](https://github.com/QwenLM/Qwen4) | [微块选位](https://xujiaz2000.github.io/model-atlas/#model=qwen3.8-flash-next&view=index&layer=3&op=top&example=4099) · 在 48 层架构预览中调节可见长度，观察整块预算和尾部。 |
| [Kimi K3.1 Pro](https://xujiaz2000.github.io/model-atlas/#model=kimi-k3.1-pro) | [2026-10-24](https://kw.beijing.gov.cn/xwdt/kcyx/xwdtyqqy/202610/t20261026_4918451.html) | [块间残差](https://xujiaz2000.github.io/model-atlas/#model=kimi-k3.1-pro&view=res&layer=12&op=bank) · 切换 L11、L12 查看历史写槽，再从主干对照 L91、L92 的连续 DSA。 |
| [GLM-5.4](https://xujiaz2000.github.io/model-atlas/#model=glm-5.4) | [2026-11-23](https://www.ithome.com/1/030/809.htm) | [同层两轮](https://xujiaz2000.github.io/model-atlas/#model=glm-5.4&view=layer&step=28) · 切换 L28 的首轮与次轮，对照第 28 和 56 步的 KV 和索引。未公开的实现用伪代码表示。 |
| [GLM-5.3-Flash](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3-flash) | [2026-08-26](https://www.bjnews.com.cn/detail/1787785473129513.html) | [四键池化](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3-flash&view=pool&layer=3&op=tail&example=2053) · 查看 512 个完整池与 1 个尾部位置如何合成 2,049 个候选。 |
| [GLM-5.3](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3) | [2026-08-14](https://www.ithome.com/0/989/689.htm) | [索引复用](https://xujiaz2000.github.io/model-atlas/#model=glm-5.3&view=index&layer=3&op=reuse) · 从 L3 回看 L2 产生的下标，确认各层单独保存 KV。 |
| [MiMo-V2.6-Flash](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-flash) | [2026-09-22](https://mimo.mi.com/docs/zh-CN/news/latest/v2-6) | [滑窗与全局](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-flash&view=attention&layer=1) · 查看 39 层滑窗和 9 层全局注意力的 KV 头数差异。 |
| [MiMo-V2.6-Pro](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-pro) | [2026-09-22](https://mimo.mi.com/docs/zh-CN/news/latest/v2-6) | [DFlash 取样](https://xujiaz2000.github.io/model-atlas/#model=mimo-v2.6-pro&view=draft&op=tap) · 从五个取样位置回到 70 层主干，区分草稿网络与 MTP。 |
| [MiniMax-M3.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=minimax-m3.1-flash) | [2026-10-19](https://minimax.cn/blog/minimax-m31f) | [MSA 选块](https://xujiaz2000.github.io/model-atlas/#model=minimax-m3.1-flash&view=indexer&layer=3&op=pick&example=8194) · 当前块占用一个名额，每组最多再选 15 个历史块。 |
| [Step 5](https://xujiaz2000.github.io/model-atlas/#model=step-5) | [2026-12-01](https://www.stepfun.com/news/step-5) | [分组选块](https://xujiaz2000.github.io/model-atlas/#model=step-5&view=blocks&layer=3&op=current&example=8194) · 每组最多 512 个完整历史块，另加当前块前缀。正式版沿用 Preview 架构，参数与权重取自[公开 Preview 检查点](https://huggingface.co/stepfun-ai/Step-5-Preview/tree/364b3b03fed2477aa0953fe855a2c4c8c48ee3cc)。 |

日期链接指向发布资料。各型号按公开发布日排序，DeepSeek V4 的两款型号采用各自正式版的发布日期。同日发布的型号保持注册顺序。

两款 MiMo-V2.6 采用首发 RL 版的分片映射，另附 MOPD 配置。权重索引按 safetensors 文件头展示，MiMo 附加的 `mask_embedding.pt` 不计入该索引。GLM-5.4 仅依据公开架构资料拆解，未提供权重索引。

总览提供三个直达入口。点击代表层可以对照当前计算图的变化。示例中的 `T` 代表可见长度，`p` 和 `t` 代表从 0 开始的词元位置。修改数字并点击「计算」，或直接选择预设值。浅色空格表示尚不可见的位置。计算结果只说明候选数量和范围，具体选中哪些历史块由模型打分决定。复制当前视图链接即可保留示例值。

## 读懂 DeepSeek-V4.1-Flash

在总览中展开「CED · L20 投影」，切换有界预填充、单步解码和全量预填充。以 2,048 个 token 为例，有界预填充的每格代表 128 个位置。左侧显示全长 KV 投影，右侧显示解码器后续计算的范围。单步解码从已有 2,048 个位置追加 1 个位置。全量预填充对应公开的 PyTorch 参考前向。部署时的有界重放是近似优化，示例没有测量实际加速比。

在「CSA2 跨层复用」中选择任一层，或按 `[` 和 `]` 逐层查看。点选来源节点查看公式、权重和代码，双击跳转到对应层。以 L25 为例，主 KV 来自 L20，选位来自 L24，查询和局部 KV 由 L25 生成。分享链接保留当前视图、层号、模块和详情页签。

参考 [DeepSeek 模型卡](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)、[技术报告第 9–11、20 页](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/blob/314113f8a7dadb388215396ba5fbee2c610a04d6/DeepSeek_V41_Tech_Report.pdf) 和 [vLLM 的解码器重放实现](https://github.com/vllm-project/vllm/blob/5f7b3c4f6110c5c0153b35e9f37316767eb62861/vllm/models/deepseek_v41/nvidia/model.py#L1080-L1119)。

## 运行与发布

下载仓库后直接打开 `index.html` 即可离线浏览。网页不运行推理，也不包含模型权重。外部文档与分片链接需要联网。

GitHub Pages 从 `main` 分支根目录发布。各模型的结构和数据位于 `models/`，注册逻辑位于 `registry.js`。新增型号时在 `index.html` 中依次加载数据脚本与模型脚本，保留资源的相对路径。

每款具体型号调用一次 `registerModel`，填写系列名 `series` 和发布日期 `released`（格式为 `YYYY-MM-DD`）。菜单会自动合并同名系列并按日期排序，缺失日期的型号排在末尾。同一系列可共享画图函数，每款型号的配置、层序与分片索引应独立核验。

交互方式参考 [Model Atlas · MiniMax-M3](https://cxy-katrina.github.io/model-atlas/)。模型资料见图谱内的来源链接。DeepSeek 参考代码、Lobe Icons、KaTeX、Inter 与 IBM Plex Mono 的许可随 [assets](assets/) 分发。
