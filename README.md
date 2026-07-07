# AI 漫剧管道System Prompt

这是对 `MemeCalculate/moyin-creator` 中 AI 漫剧制作管线的 system prompt、prompt-like 模板、知识库、素材库和自动存储链路的整理。

整理目标：

- 拆清楚剧本、角色、场景、导演、S 级等不同环节的 system prompt
- 标明每个 prompt 的身份、技能、参数、输入输出和上下游连接
- 梳理 `SeriesMeta` 剧级知识库、项目知识库 Markdown、个人资产库和素材库
- 解释生成结果如何自动保存，并如何再次作为资产被后续 prompt 引用

来源：

- 仓库：`MemeCalculate/moyin-creator`
- 本地来源版本：`origin/main`
- commit：`8836dd9`
- tag：`V0.2.9`

文档：

- [00-索引.md](./00-索引.md)
- [01-剧本与分镜-system-prompts.md](./01-剧本与分镜-system-prompts.md)
- [02-角色-system-prompts.md](./02-角色-system-prompts.md)
- [03-场景-system-prompts.md](./03-场景-system-prompts.md)
- [04-导演与S级-system-prompts.md](./04-导演与S级-system-prompts.md)
- [05-通用与视觉分析-system-prompts.md](./05-通用与视觉分析-system-prompts.md)
- [06-知识库素材库与管线链路.md](./06-知识库素材库与管线链路.md)

说明：

- 这里整理的是 prompt 和管线分析，不包含用户 API Key、模型绑定、服务商配置。
- 少量不是 `role: "system"` 但承担同等指令作用的 prompt builder，会在文档中明确标注为 prompt-like 模板。
- 源项目包含其自身许可证信息；本整理仅作为研究和复盘资料。
