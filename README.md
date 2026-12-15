# Model Atlas · 模型架构图谱

[打开交互式图谱](https://xujiaz2000.github.io/model-atlas/)

从整体架构进入单层计算图，查看算子输入输出、公式、实现与原始资料。单击节点查看详情，双击展开子图。按 `M` 切换模型，按 `/` 搜索，按 `0` 让画布适应窗口。分享当前地址可直接定位到选中的模块和标签页。

| 模型入口 | 适合从这里开始 |
| --- | --- |
| [DeepSeek-V4.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=deepseek-v4.1-flash) | 搜索 L25，回溯解码层复用的 KV 和稀疏选位。 |
| [GLM-5.4](https://xujiaz2000.github.io/model-atlas/#model=glm-5.4) | 搜索 L27，对照同一物理层在两轮计算中的位置。未公开的实现用伪代码表示。 |
| [MiniMax-M3.1-Flash](https://xujiaz2000.github.io/model-atlas/#model=minimax-m3.1-flash) | 展开稀疏注意力查看分组选块，进入 MoE 查看路由专家。 |

## 运行与发布

下载仓库后直接打开 `index.html` 即可离线浏览。网页不运行推理，也不包含模型权重。外部文档与分片链接需要联网。

GitHub Pages 从 `main` 分支根目录发布。各模型的结构和数据位于 `models/`，注册逻辑位于 `registry.js`。新增模型时在 `index.html` 中按数据、模型的顺序加载相应脚本，并保留资源的相对路径。

交互方式参考 [Model Atlas · MiniMax-M3](https://cxy-katrina.github.io/model-atlas/)。模型资料见图谱内的来源链接。DeepSeek 参考代码、Lobe Icons、KaTeX、Inter 与 IBM Plex Mono 的许可随 [assets](assets/) 分发。
