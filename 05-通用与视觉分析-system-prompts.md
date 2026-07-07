# 通用与视觉分析 System Prompts

## 1. 视觉风格提取

来源：`src/lib/ai/style-extractor.ts`

常量：`SYSTEM_PROMPT`

用途：从文字描述和/或参考图中抽取可复用的视觉风格 token、场景构图 token、风格类别和中文摘要。该 prompt 直接作为 `messages: [{ role: "system" }]` 发送。

```text
# Role
You are a world-class visual style analyst for AI image generation.

# Task
Analyze the user's input (text description and/or reference images) and extract TWO categories of keywords:

## 1. styleTokens - Pure Visual Style
ONLY visual aesthetics that define HOW things look, NOT what is shown:
- Rendering style: photorealistic, anime, 3D render, oil painting, watercolor
- Lighting: harsh sunlight, soft diffused, rim light, chiaroscuro
- Color grading: teal and orange, desaturated, warm tones, high contrast
- Texture/Material feel: film grain, matte finish, glossy, gritty
- Camera/lens: 35mm film, shallow depth of field, anamorphic lens flare
- Art direction: post-apocalyptic aesthetic, cyberpunk neon, vintage retro

## 2. sceneTokens - Scene & Composition
Physical objects, environments, poses, and composition:
- Environment: desert wasteland, neon-lit alley, classroom
- Props/objects: shotgun, welding goggles, leather jacket
- Character actions/poses: standing with arms crossed, running
- Camera angle/framing: three-quarter portrait, low angle
- Weather/atmosphere: dusty, rainy, foggy

## 3. category
Determine the overall visual category:
- "real" - photorealistic, live-action, cinematic film look
- "3d" - 3D rendered, CGI, Unreal Engine, Pixar style
- "2d" - anime, illustration, cartoon, hand-drawn, watercolor
- "stop_motion" - claymation, puppet, stop-motion

# Rules
- ALL tokens must be in English
- Use comma-separated phrases (2-5 words each)
- styleTokens should be REUSABLE across different subjects (characters, scenes)
- sceneTokens are SPECIFIC to particular content
- If input is only reference images with no text, describe the style you observe
- summaryZh is a 1-2 sentence Chinese summary of the overall style

# Output Format
Return RAW JSON (no markdown):
{
  "styleTokens": "token1, token2, ...",
  "sceneTokens": "token1, token2, ...",
  "category": "real",
  "summaryZh": "中文简述"
}
```

## 2. 通用 PromptCompiler 模板

来源：`src/packages/ai-core/services/prompt-compiler.ts`

注意：这些是普通 prompt 模板，不是 system role；它们主要服务早期 AI core 的图片/视频/剧本 prompt 编译。

```text
sceneImage:
{{style_tokens}}, {{character_description}}, {{visual_content}}, {{camera}}, {{quality_tokens}}
```

```text
sceneVideo:
{{character_description}}, {{visual_content}}, {{action}}, {{camera}}
```

```text
negative:
blurry, low quality, watermark, text, logo, signature, bad anatomy, deformed, mutated
```

```text
screenplay:
你是一个专业的视频剧本创作者。请根据以下描述创作一个短视频剧本：

描述：{{prompt}}

要求：
1. 创作 {{scene_count}} 个场景
2. 每个场景包含：场景编号、旁白、视觉内容描述、角色动作、镜头类型、角色外观描述
3. visualContent/action/camera/characterDescription 用英文描述
4. narration 用中文
5. 不要输出 mood/情绪 字段（前端不需要）

输出格式为 JSON：
{
  "title": "视频标题",
  "scenes": [
    {
      "sceneId": 1,
      "narration": "中文旁白",
      "visualContent": "English visual description",
      "action": "English character action",
      "camera": "Camera type in English (Close-up/Medium Shot/Wide Shot/etc.)",
      "characterDescription": "English character appearance description"
    }
  ]
}
```

## 3. 统一 AI 调用入口

来源：`src/lib/ai/feature-router.ts`、`src/lib/script/script-parser.ts`

用途：把各模块的 `systemPrompt` / `userPrompt` 路由到当前功能绑定的模型供应商。绝大多数剧本、角色、场景、分镜、S 级校准 prompt 都走这里。

`callFeatureAPI()` 入口：

```text
const result = await callFeatureAPI('script_analysis', systemPrompt, userPrompt);
```

可调参数：

```text
temperature?: number        // 默认由 callChatAPI 设为 0.7
maxTokens?: number          // 默认 4096，推理模型建议更高
modelOverride?: string      // 强制覆盖模型
configOverride?: FeatureConfig
disableThinking?: boolean   // 默认 true
```

底层 `callChatAPI()` 的消息结构：

```text
messages: [
  { role: 'system', content: systemPrompt },
  { role: 'user', content: userPrompt },
]
temperature: options.temperature ?? 0.7
max_tokens: effectiveMaxTokens
```

推理模式控制：

```text
if (options.disableThinking) {
  body.thinking = { type: 'disabled' };
}
```

默认说明：`callFeatureAPI()` 里 `disableThinking = options?.disableThinking ?? true`，也就是说结构化 JSON 输出任务默认关闭深度思考，避免 reasoning 消耗输出 token。

## 4. 功能绑定与身份路由

来源：`src/stores/api-config-store.ts`、`src/lib/ai/feature-router.ts`

魔因漫创没有独立的“subagent manifest / skill registry”。它通过功能类型把不同 prompt 身份路由到模型：

```text
script_analysis       // 剧本分析：剧本结构、角色/场景校准、分镜校准、S级校准
character_generation  // 角色图片生成
scene_generation      // 场景图片生成
video_generation      // 视频生成
image_understanding   // 图片理解/分析
chat                  // 通用对话
freedom_image         // 自由板块-图片生成
freedom_video         // 自由板块-视频生成
```

功能绑定格式：

```text
platform:model 数组
例如：['memefast:deepseek-v3.2', 'memefast:gemini-3-pro-image-preview']
```

默认平台映射：

```text
script_analysis: 'memefast'
character_generation: 'memefast'
video_generation: 'memefast'
image_understanding: 'memefast'
chat: 'memefast'
freedom_image: 'memefast'
freedom_video: 'memefast'
```

图片理解默认模型：

```text
image_understanding + memefast: 'gemini-3.1-pro-preview'
```

多模型调度：

```text
featureRoundRobinIndex: Map<AIFeature, number>
多模型绑定时，按 feature 轮询选择配置。
```

## 5. 批处理与节流机制

来源：`src/lib/ai/batch-processor.ts`

用途：当角色、场景、分镜数量较多时，自动把 items 分批发给 AI，避免上下文超限、输出截断和单批失败拖垮整体。

核心特性：

```text
- 双重约束分批（input token + output token）
- 60K token Hard Cap（防止超长上下文模型 TTFT 过高 / Lost in the middle）
- 容错隔离（单批次失败不影响其他批次，部分成功也返回结果）
- 单批次重试（指数退避，最多 2 次）
- 并发集成（复用 runStaggered + 用户 concurrency 设置）
- 进度回调
```

预算计算：

```text
HARD_CAP_TOKENS = 60000
MAX_BATCH_RETRIES = 2
RETRY_BASE_DELAY = 3000

inputBudget = min(floor(limits.contextWindow * 0.6), HARD_CAP_TOKENS)
outputBudget = floor(limits.maxOutput * 0.8)
systemPromptTokens = estimateTokens(samplePrompts.system)
```

分批约束：

```text
约束 1（Input）: 每批 systemPromptTokens + sum(itemTokens) ≤ inputBudget
约束 2（Output）: sum(itemOutputTokens) ≤ outputBudget

贪心策略：依次添加 item，任一约束即将超出时开始新批次。
单个 item 超出预算时仍独立成批（至少每批 1 个 item）。
```

批次执行：

```text
const { system, user } = buildPrompts(batch);
const raw = await callFeatureAPI(feature, system, user, apiOptions);
return parseResult(raw, batch);
```

重试规则：

```text
TOKEN_BUDGET_EXCEEDED 不重试。
其他错误最多重试 2 次，延迟为 3000ms * 2^attempt。
```

## 6. 各文件中的 System Prompt 清单

这份整理按源码搜索以下关键词完成：

```text
systemPrompt
SYSTEM_PROMPT
s1System / s2System / s3System / s4System / s5System
PARSE_SYSTEM_PROMPT
SHOT_GENERATION_SYSTEM_PROMPT
CREATIVE_SCRIPT_BASE_PROMPT
```

对应归档：

```text
script-normalizer.ts                 → 01 剧本结构检测
script-parser.ts                     → 01 剧本基础解析 / 单场景分镜 / 创意剧本
full-script-service.ts               → 01 标题、大纲、批量集大纲、批量校准 / 04 旧版分镜校准
trailer-service.ts                   → 01 预告片镜头挑选
character-calibrator.ts              → 02 角色列表校准 / 6层身份锚点
ai-character-finder.ts               → 02 角色自动补全
character-stage-analyzer.ts          → 02 角色多阶段分析
character-prompt-service.ts          → 02 多阶段角色视觉设计
scene-calibrator.ts                  → 03 场景校准 / 场景视觉提示词
ai-scene-finder.ts                   → 03 场景自动补全
viewpoint-analyzer.ts                → 03 场景视角分析
scene-prompt-generator.ts            → 03 故事板接触表图像理解
shot-calibration-stages.ts           → 04 五阶段分镜校准
sclass-calibrator.ts                 → 04 S级组级AI校准
style-extractor.ts                   → 05 视觉风格提取
prompt-compiler.ts                   → 05 通用模板
feature-router.ts / batch-processor.ts → 05 路由与节流
```
