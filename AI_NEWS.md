# 每日 AI 资讯归档

以官方原文为主要来源，分别记录整理日期与事件日期。

## 2026-12-09

整理日期：**2026-12-09** · 关注 AI 产品、模型与工具动态。

- **OpenAI 用 Codex 协助排查影响 Exchange 与 SharePoint 的 .NET 漏洞**（事件日期：2026-12-08）
  OpenAI、Searchlight Cyber 与微软协作调查 NemesIIS 漏洞，使用 Codex 分析 Exchange 和 SharePoint 二进制文件、确认受影响范围，并测试临时防护。OpenAI 表示已通知 CISA，建议组织尽快检查并应用微软安全更新。 [查看OpenAI原文](https://openai.com/index/vulnerability-response-with-ai/)

- **Millennium 与 OpenAI 达成多年合作，扩大 ChatGPT 与 Codex 使用**（事件日期：2026-12-08）
  全球另类投资机构 Millennium 将在多年协议下扩大员工使用 ChatGPT、Codex 及 OpenAI 专家支持。双方应用 AI 工程师将与其技术及业务团队合作，探索模型在研究、分析等复杂工作流中的应用。 [查看OpenAI原文](https://openai.com/index/millennium-expands-openai-access/)

## 2026-12-08

整理日期：**2026-12-08** · 关注 AI 产品、模型与工具动态。

- **Cohere 推出 Transcribe 2 与 Nano 开源语音模型**（事件日期：2026-12-07）
  两款 Apache 2.0 权重模型覆盖 14 种语言，Nano 版为 4.5 亿参数。新版提供自动语言识别、逐词时间戳和逐字或清理式转写模式，可本地部署或用于云端服务。 [查看Cohere原文](https://cohere.com/blog/transcribe-2)

- **AWS 开源 Quick 智能体运行时层**（事件日期：2026-12-07）
  AWS 将 Quick 的 agentic OS 作为 Strands Agents 与 AI Functions 的开源组件发布。确定性协调器负责调度任务，持久化会话与事件记录支持长任务在用户关闭窗口后继续，并在工作节点异常时恢复。 [查看AWS原文](https://aws.amazon.com/blogs/machine-learning/agentic-os-how-aws-quick-runs-and-coordinates-agents/)

- **SageMaker Studio 可直接管理 HyperPod 训练与部署**（事件日期：2026-12-07）
  面向 EKS 编排的 HyperPod 集群，Studio 新增 PyTorch 与 Ray 训练任务提交、模型部署，以及同页查看指标、日志和 Kubernetes 事件的能力，减少在控制台与命令行之间切换。 [查看AWS原文](https://aws.amazon.com/blogs/machine-learning/introducing-training-model-deployment-and-observability-capabilities-for-sagemaker-hyperpod-eks-in-sagemaker-studio)

## 2026-11-30

整理日期：**2026-11-30** · 关注 AI 产品、模型与工具动态。

- **Qwen Code 0.29.1 完善 PR 自动修复与工作区协作**（事件日期：2026-11-29）
  PR 自动修复新增多轮审查、本地真实环境验证和 Web Shell 一键监控控件。会话可共享外部工作区并支持只读并发调度，工作树目录可通过 worktree.root 配置。 [查看QwenLM原文](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1)

- **OpenHands 1.47.0 加强本地服务防护与费用展示**（事件日期：2026-11-29）
  修复本地回环服务的 DNS 重绑定及跨站 WebSocket 防护问题，并隔离损坏的历史会话。费用面板按模型拆分估算成本，并提示其可能与供应商账单存在差异。 [查看OpenHands原文](https://github.com/OpenHands/OpenHands/releases/tag/v1.47.0)

## 2026-11-27

整理日期：**2026-11-27** · 关注 AI 产品、模型与工具动态。

- **NVIDIA 为 Nemotron 3.5 Parse 公开训练数据与加速组件**（事件日期：2026-11-26）
  新增图表、表格和多语言 OCR 三套合成训练数据，并提供文档微调流程及 DFlash2 推测解码组件，供开发者适配自己的文档类型。 [查看NVIDIA原文](https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin)

- **llama.cpp 发布 AMD 本地推理性能看板**（事件日期：2026-11-26）
  可比较 Radeon 8060S 和 Radeon AI Pro R9700S 上不同模型、量化方式和构建版本的提示处理与生成速度，并查看上下文增长的影响。测试流程和结果公开。 [查看ggml-org原文](https://huggingface.co/blog/ggml-org/llamacpp-amd-bench)

- **OpenAI 官方 SDK 更新支出通知与会话配置**（事件日期：2026-11-26）
  Python 3.60.0 与 Node 7.65.0 支持配置组织或项目达到支出上限时的邮件通知，并更新会话引用的凭据库列表；同时补充响应压缩相关字段。 [查看OpenAI原文](https://github.com/openai/openai-python/releases/tag/v3.60.0)

## 2026-11-25

整理日期：**2026-11-25** · 关注 AI 产品、模型与工具动态。

- **商汤发布 SenseNova U1.6，新增图像自修正**（事件日期：2026-11-24）
  开放 SenseNova U1.6 模型权重，可在生成首稿后对照提示检查并修改文字问题。U1.6 Lite API 已接入小浣熊、Seko 等产品，并提供 ComfyUI 相关支持。 [查看商汤原文](https://sensetime.com/cn/news/sensenova-u1-6-open-source-20261124-1152)

- **OpenAI API 加入医疗专用模型配置**（事件日期：2026-11-24）
  通过 Responses API 提供针对医疗场景优化的模型配置，启用网页搜索后可检索专用医疗索引并附引用。API 机构无需 ChatGPT 医疗版工作区；处理受保护健康信息仍须适用的 BAA 协议和配置。 [查看OpenAI原文](https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api)

- **Google Workspace 的 MCP 服务器和官方 CLI 正式可用**（事件日期：2026-11-24）
  智能体可连接邮件、文档、表格、日历等八项服务，沿用用户权限并支持敏感操作人工确认。未来两周分批推出；Universal Search 及部分 Chat 工具仍为开发者预览。 [查看Google Workspace原文](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)

- **Google DeepMind 发布日常任务可靠性基准 HFE**（事件日期：2026-11-24）
  在 Kaggle 上线，测试模型能否在问题轻微变化后持续答对。基准包含 544 条基础图文提示、覆盖 20 项能力，社区可在 12 月 15 日前提交模型仍会答错的日常问题。 [查看Google DeepMind原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)

- **OpenAI 更新 chat-latest 对话模型快照**（事件日期：2026-11-24）
  更新为付费 ChatGPT 当前使用的最新对话模型，支持文字、图片输入和文字输出，供开发者测试聊天改进。该别名会持续更新，官方建议生产应用使用 GPT-6.2 系列。 [查看OpenAI原文](https://developers.openai.com/api/docs/models/chat-latest)

## 2026-11-23

整理日期：**2026-11-23** · 关注 AI 产品、模型与工具动态。

- **memhub 0.2.5 加强智能体记忆的隐私与采集控制**（事件日期：2026-11-22）
  支持排除带私有标记的整轮对话，并按项目目录控制采集和召回。DeepSeek Harness 已完成轮次的自动采集需手动开启，记忆工具返回增加条数与字数上限。 [查看memhub原文](https://github.com/shibing624/memhub/releases/tag/v0.2.5)

- **Claude Code 2.1.330 新增内置图表工具**（事件日期：2026-11-20）
  新增 easel 图表工具，可按用户请求或根据 MCP 指标结果绘图。面向 macOS、Linux 的 Pro、Max 及适用的 Team、Enterprise 账号，并支持企业管理控制台的组织登录。 [查看Anthropic原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.330)

- **Baseten 发布 bison-1 和 groundhog-1 决策模型**（事件日期：2026-11-20）
  两款模型基于 Gemma 4，接受文字和图片，API 支持 128K token 上下文，面向分类、请求分流和规则评分等任务。可返回选项概率及类型化结果，官方提供 API 和可下载权重。 [查看Baseten原文](https://www.baseten.co/blog/meet-bison-1-and-groundhog-1/)

- **Google 为 Search 和 Gemini 新增杂货购物应用**（事件日期：2026-11-20）
  美国用户可在 Search 和 Gemini 通过新接入的 Albertsons、Safeway、Shaw’s、Target 应用创建杂货订单并结账，相关功能正逐步推出。 [查看Google原文](https://blog.google/products-and-platforms/products/search/connected-apps-holiday-errands/)

## 2026-11-22

整理日期：**2026-11-22** · 关注 AI 产品、模型与工具动态。

- **Hugging Face 开放编程智能体模型适配器与训练流程**（事件日期：2026-11-20）
  为 Qwen3.8-27B 提供适配 Pi、Hermes 和 OpenCode 的 LoRA 权重，并公开合并适配器、任务数据和复现流程。开发者可据此针对自己的工具环境训练模型，评测收益限于已测试的任务与配置。 [查看Hugging Face原文](https://huggingface.co/blog/harness-adapters-at-scale)

- **AWS 智能体目录加入域名验证与跨账号搜索**（事件日期：2026-11-20）
  开发者可验证域名归属并关联智能体及 AI 工具。发布后的记录可由通过 AWS 身份验证的用户按语义或关键词检索，帮助确认服务来源。目前在 Agent Registry 已覆盖区域开放，暂不额外收费。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/agent-registry-naming-public-discovery/)

## 2026-11-21

整理日期：**2026-11-21** · 关注 AI 产品、模型与工具动态。

- **Thinking Machines 开放 Inkling 2 Mini 图文模型权重**（事件日期：2026-11-20）
  可接收图像和文字并输出文字，支持最多 100 万 token 上下文，权重采用 Apache 2.0 许可。官方提供 Apple 芯片与 NVIDIA 等平台的本地部署指引。 [查看Thinking Machines Lab原文](https://thinkingmachines.ai/model-card/inkling-2-mini/)

- **ChatGPT Space 开始向 Plus 用户开放**（事件日期：2026-11-20）
  全球 18 岁以上 Plus 用户正逐步获得 Space，可创建交互页面、整理文件并协作编辑。共享对象也需有 Space 使用资格和相应权限，演示文稿功能按账号逐步开放。 [查看OpenAI原文](https://help.openai.com/en/articles/20001549-getting-started-with-space-in-chatgpt)

- **OpenAI Agents SDK 预览 Codex 后端接入**（事件日期：2026-11-20）
  新增可按次运行选择的 Codex 后端，支持 Python 工具、流式输出和类型化结果，可复用已有 Codex 登录。当前为 v1.0.0-alpha.1 预发布版，安装包通过 GitHub Releases 提供。 [查看OpenAI原文](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.1)

- **Microsoft Copilot 接入 GPT-6.2 Sol 和 Astra**（事件日期：2026-11-20）
  Sol 开始向合资格用户的聊天、Cowork、Studio 及 Word、Excel、PowerPoint 推出。Astra 在 Cowork 和 Studio 开放，聊天与 Office 入口需 Frontier 资格，可用范围因组织和地区而异。 [查看Microsoft原文](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/available-today-openais-gpt-6-2-sol-and-gpt-6-2-astra-in-microsoft-copilot/4574229)

- **Amazon Transcribe 新增同步音频转写接口**（事件日期：2026-11-20）
  新增 TranscribeAudio 同步接口，提交完整音频即可在同次响应中获取转写，支持中文、自动语言识别、说话人分离和词级时间戳。支持最长 1 小时音频，可直接提交或从 S3 读取。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-transcribe-sync-api/)

## 2026-11-20

整理日期：**2026-11-20** · 关注 AI 产品、模型与工具动态。

- **Gemini Mac 版加入电脑操作能力**（事件日期：2026-11-19）
  可在后台窗口跨文件、应用和网页完成多步任务，用户可限定权限并批准关键操作。首批面向美国英语、18 岁以上个人账号，需 Apple 芯片 Mac、macOS 15 及 Google AI Plus、Pro 或 Ultra 订阅。 [查看Google原文](https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/)

- **GPT-Live-1.1 语音模型开放 API 调用**（事件日期：2026-11-19）
  开发者可接入能同时听说的语音模型，改进多语言发音、口音一致性和转写。WebRTC 会话还可配置空闲待机，暂停推理并在说话时恢复，待机按较低费率计费。 [查看OpenAI原文](https://developers.openai.com/api/docs/models/gpt-live-1.1)

- **Codex CLI 0.171.0 默认启用终端工作区**（事件日期：2026-11-20）
  可在主对话旁查看可搜索的文档预览、图片及子智能体记录，并加入设备配对和远程非交互运行。新版还修复切换或恢复会话时草稿、排队消息和中断输入的保存问题。 [查看OpenAI原文](https://github.com/openai/codex/releases/tag/rust-v0.171.0)

- **Gemini API 预览工具按需加载功能**（事件日期：2026-11-19）
  Interactions API 新增 Tool Retrieval，保留工具名称和描述，按需加载完整参数结构，支持函数和远程 MCP 服务。适用于 Gemini 3.6 及以后模型，功能无单独费用，输入输出仍按模型标准计费。 [查看Google原文](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)

- **Amazon Connect 正式上线 Resolutions 业务处理功能**（事件日期：2026-11-19）
  管理员可用自然语言或操作规范生成处理计划，明确业务规则和审批阈值。智能体据此跨应用处理退款、争议等请求，人工接手审批与例外，并保留行动和决策记录。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-connect-resolutions/)

## 2026-11-19

整理日期：**2026-11-19** · 关注 AI 产品、模型与工具动态。

- **Google 发布 Gemini 4 Neon，强化复杂编码与多步任务**（事件日期：2026-11-18）
  支持百万 token 上下文，提供四档思考强度。已开始向 Gemini API 付费层、Gemini 企业版，以及 Pro、Ultra 用户的 Gemini 应用和 Antigravity 推出。 [查看Google原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

- **Project Genie 向 Ultra 用户开放 Genie 4**（事件日期：2026-11-18）
  符合条件的 Google AI Ultra 用户可在浏览器生成互动世界，用文字实时改变场景，并获得随场景变化的原生音频。新版加入创作智能体和社区画廊，Pro 用户可加入候补名单。 [查看Google DeepMind原文](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/genie-4-now-available-project-genie/)

- **ChatGPT 推出实时听写，取消十分钟录音上限**（事件日期：2026-11-18）
  语音可在说话时持续转成文字，点击录音波形即可显示或隐藏转写内容。该功能正向所有套餐的 iOS、Android、网页版和桌面应用逐步推出。 [查看OpenAI原文](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)

- **RadixArk 开放 DaisyRose-27B 智能体模型权重**（事件日期：2026-11-18）
  基于 Qwen3.8-27B，通过长程智能体任务强化训练，保留 256K 上下文与图像理解能力。BF16、FP8 和 NVFP4 权重以 Apache 2.0 许可发布，并提供 SGLang 部署指引。 [查看RadixArk原文](https://huggingface.co/blog/RadixArk/daisyrose-27b-pushing-the-frontier-of-post-trainin)

- **GitHub Copilot 新增 Supabase 等八项服务连接器**（事件日期：2026-11-18）
  新增 Box、Buildkite、Calendly、ClickUp、Mixpanel、Supabase、Webflow 和 Wix 的 MCP 连接器，面向所有 Copilot 套餐公开测试。企业使用需管理员启用相应策略，部分服务还需单独授权。 [查看GitHub原文](https://github.blog/changelog/2026-11-18-connect-supabase-box-calendly-and-more-to-copilot/)

## 2026-11-17

整理日期：**2026-11-17** · 关注 AI 产品、模型与工具动态。

- **阿里云正式上线 Qwen4-Max API**（事件日期：2026-11-16）
  接续 11 月 11 日的限时预览，正式版现已在阿里云百炼的中国内地和国际部署范围开放。模型支持约 100 万 token 的上下文、图像和视频理解，以及工具调用。 [查看阿里云原文](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max?_p_lc=1)

- **Hugging Face 将语言模型推理切换至 OpenRouter 路由**（事件日期：2026-11-16）
  系统按实时价格、速度和可靠性选择服务商，失败时会尝试换一家。用户仍可使用原有 Hugging Face 接口和令牌，语言模型调用由 Hugging Face 统一结算。 [查看Hugging Face原文](https://huggingface.co/blog/openrouter)

- **OpenAI 为医疗版 ChatGPT 加入跨系统操作能力**（事件日期：2026-11-16）
  医疗团队可用智能体在已有软件间处理转诊、准备文书等工作，并设置应用访问范围和人工审核步骤。更新还改进了临床证据检索和引用，并为机构版增加 20 多个医疗插件。 [查看OpenAI原文](https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare/)

- **Liquid AI 发布 d1.2 和 d1.2-ultra 决策模型**（事件日期：2026-11-16）
  两款模型已接入 Liquid API，新增音频输入，并支持从材料提取指定值、在图片中定位物体及多选分类等任务。 [查看Liquid AI原文](https://www.liquid.ai/blog/d1-2)

- **Amazon WorkSpaces 为企业智能体加入会话回放**（事件日期：2026-11-16）
  管理员可让智能体沿用用户的目录身份和权限。回放把会话截图合成视频，并附上操作记录，文件保存在企业自己的 Amazon S3 存储桶中。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-AI-agents-connect-govern/)

## 2026-11-16

整理日期：**2026-11-16** · 关注 AI 产品、模型与工具动态。

- **火山方舟开放 Seedance 2.5 Flash 在线体验和 API**（事件日期：2026-11-15）
  视频生成模型支持文本生成、首尾帧控制，也可参考图片、视频和音频生成或编辑片段。单次最长生成 30 秒，可选 480p 或 720p。 [查看火山方舟原文](https://console.volcengine.com/ark/region:cn-beijing/docs/create-video-generation-task-api)

- **美团发布音频驱动视频模型 LongCat-Video-Avatar 1.6**（事件日期：2026-11-15）
  这款音频驱动的数字人视频模型改善了说话时的口型、面部和身体动作，也减少了长视频续生成时的误差累积。代码与权重可从项目页获取。 [查看美团 LongCat原文](https://github.com/meituan-longcat/LongCat-Video#news)

- **OpenAI 开设科学博客，首篇回顾 Astra 辅助物理论证**（事件日期：2026-11-15）
  物理学家 Nathaniel Craig 回顾了 10 月预印本的研究过程。GPT-6 Astra 协助他把原有思路发展为粒子物理标准模型的一种候选格点定义。该定义能否用于实际模拟仍有待研究。 [查看OpenAI原文](https://openai.com/index/step-toward-defining-the-standard-model/)

- **AutoGPT 平台测试版接入 Gemini 4 Hydrogen 与 Carbon**（事件日期：2026-11-15）
  0.11.3 测试版新增两款 Gemini 模型。助手 Otto 加入图表、时间线等可视卡片回答，需要开启相应功能。 [查看AutoGPT原文](https://github.com/Significant-Gravitas/AutoGPT/releases/tag/autogpt-platform-beta-v0.11.3)

- **Datasette 的模型插件支持直接连接兼容接口**（事件日期：2026-11-14）
  datasette-llm 0.1a11 测试版允许直接配置兼容 OpenAI Chat Completions 或 Responses 的服务地址。Datasette 的其他插件可借此调用本地或托管模型。 [查看Datasette原文](https://github.com/datasette/datasette-llm/releases/tag/0.1a11)

## 2026-11-15

整理日期：**2026-11-15** · 关注 AI 产品、模型与工具动态。

- **DeepSeek 向开发者开放对话应用 API**（事件日期：2026-11-13）
  deepseek-flash 的对话接口现在可接入联网搜索、文件输入和链接阅读。工具调用和上下文拼接由服务端完成。开发者也可单独调用文字识别、语音识别和语音合成接口。 [查看DeepSeek原文](https://api-docs.deepseek.com/zh-cn/updates/)

- **Sierra 发布个人智能体协议 Poppy 1.0**（事件日期：2026-11-13）
  这套开放协议让个人智能体通过企业网站、API 或企业智能体办理事务，用户可通过 OAuth 控制授权范围。Shopify 已向平台商家启用，Meta 的 Muse 也开始使用这一协议。 [查看Sierra原文](https://sierra.ai/blog/releasing-poppy)

- **Cloudflare 开源智能体浏览器引擎 Kitesurf**（事件日期：2026-11-13）
  这款轻量引擎可执行网页 JavaScript、生成截图，并通过 Chrome DevTools 协议连接自动化工具。开发者可在本地运行，也可部署到自己的 Cloudflare Workers。源码采用 Apache 2.0 许可。 [查看Cloudflare原文](https://blog.cloudflare.com/kitesurf-open-source/)

- **Factory Droid 1.12.0 改善工具调用记录**（事件日期：2026-11-14）
  终端版和桌面版的工具调用记录现在会显示 Droid 命令、连接器和 MCP 工具的所属类别与具体能力。撤销服务账号密钥时，系统也会记录一条组织审计日志。 [查看Factory原文](https://docs.factory.com/changelog/release-notes)

## 2026-11-14

整理日期：**2026-11-14** · 关注 AI 产品、模型与工具动态。

- **OpenAI 推出 ChatGPT Wallet，支持智能体代购**（事件日期：2026-11-13）
  首批通过 dots 向符合条件的美国成年 ChatGPT Pro 用户逐步开放。每笔支付前，用户都要核对商家、商品、金额和付款卡，再通过面容或指纹确认。商家和智能体使用替代支付凭证。 [查看OpenAI原文](https://openai.com/index/introducing-chatgpt-wallet/)

- **llama.cpp 与 ggml 发布 1.0.0，明确接口兼容规则**（事件日期：2026-11-13）
  本地推理库 libllama 和张量库 libggml 开始采用语义化版本。公共 C 接口有不兼容变更时提升主版本号，兼容的新功能、模型或后端支持提升次版本号。 [查看ggml 团队原文](https://huggingface.co/blog/ggml-org/llama-cpp-v1)

- **GitHub Copilot 桌面应用正式支持 GitHub Enterprise Server**（事件日期：2026-11-13）
  1.2.0 及以上版本可关联自托管的 GitHub Enterprise Server 账号，处理远程仓库、议题和拉取请求。用户需先登录 GitHub.com 或 GHE.com，GHES 会话在本地运行。 [查看GitHub原文](https://github.blog/changelog/2026-11-13-github-enterprise-server-support-in-the-github-copilot-app/)

- **Codex CLI 增加多标签侧栏对话和历史任务搜索**（事件日期：2026-11-13）
  在 0.169.0 版启用终端工作区后，用户可用键盘或鼠标切换侧栏对话，重启后还能恢复已保存的本地对话。任务中心可按名称、提示词预览或工作目录查找历史任务。 [查看OpenAI原文](https://github.com/openai/codex/releases/tag/rust-v0.169.0)

- **Ai2 公布 XYBench 评测结果，检验模型能否识别提问中的误解**（事件日期：2026-11-13）
  评测包含 8,115 道英语题，涵盖编程、烹饪和家装等场景。五款受测模型在单轮测试中容易沿用用户提出的做法，即使那种做法无法解决用户真正的问题。 [查看Ai2原文](https://allenai.org/blog/xybench)

## 2026-11-13

整理日期：**2026-11-13** · 关注 AI 产品、模型与工具动态。

- **Google 发布 Gemini 4 Hydrogen**（事件日期：2026-11-12）
  这款模型面向日常编程和智能体任务，支持多模态输入、工具调用及约 100 万 token 的上下文。Google 开始将它推向 Gemini API、AI Studio、Gemini 应用和搜索。 [查看Google原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)

- **Anthropic 开放 Claude Managed Agents 自托管内测**（事件日期：2026-11-12）
  企业可在自有云或本地部署智能体运行框架、沙箱、凭证和会话历史，继续使用现有核心 API。模型请求可发往 Anthropic、受支持的云平台或企业自己的网关。 [查看Anthropic原文](https://claude.com/resources/articles/self-hosted-claude-managed-agents)

- **Salesforce 公开语音转写模型 SOV-Transcribe-1 的权重**（事件日期：2026-11-12）
  这款非流式模型支持多语言转写。开发者可用自然语言指定输出格式，也可提供领域关键词帮助识别专有名词。模型权重采用 Apache 2.0 许可。 [查看Salesforce原文](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-transcribe-1)

- **AWS 为新建 AgentCore 运行时默认启用 V2**（事件日期：2026-11-12）
  新版从初始化快照恢复会话，随负载调整计算和内存，空闲时缩容到零。AWS 在 2 GB 镜像测试中测得，75% 的会话在不到 2 秒内启动。现有运行时可自行迁移。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/new-agentcore-runtime-default/)

- **OpenAI 更新 JavaScript Agents SDK 的工具审批处理**（事件日期：2026-11-12）
  0.22.0 版会在工具审批尚未完成时推迟自动压缩 Responses 会话。应用也可以读取发现 MCP 工具时返回的注解。 [查看OpenAI原文](https://github.com/openai/openai-agents-js/releases/tag/@openai/agents-core@0.22.0)

## 2026-11-12

整理日期：**2026-11-12** · 关注 AI 产品、模型与工具动态。

- **阿里云开放通义千问 Qwen4-Max 限时预览**（事件日期：2026-11-11）
  新旗舰模型支持 100 万 token 上下文、图像和视频理解及工具调用。预览通过阿里云百炼 Token Plan 开放，持续至北京时间 11 月 25 日 24 时。 [查看阿里云原文](https://help.aliyun.com/zh/model-studio/qwen4-max-preview)

- **百度发布文心 ERNIE 5.5 Flash 预览版**（事件日期：2026-11-11）
  这是 ERNIE 5.5 Flash Base 的首个后训练版本，支持 100 万 token 上下文，百度展示了编程和 3D 建模用例。API 已在千帆上线，百度计划于 11 月 25 日前公开权重。 [查看百度文心原文](https://ernie.baidu.com/zh/release/ernie-5-5-flash-preview/)

- **Google 推出多模态 Gemini Decisions API**（事件日期：2026-11-11）
  开发者可用同一份文本、图片、音频、视频或 PDF，一次提交最多 1,000 道独立的判断、选择或评分问题。接口返回候选项的概率，可用于请求分流和规则检查，已可通过 Gemini API 接入。 [查看Google原文](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)

- **Gemini Live 开始登陆 Apple CarPlay**（事件日期：2026-11-11）
  Google 开始向 iOS 用户逐步推出车载语音对话。用户可用语音查看日程、整理邮件，对话也会同步到 iPhone。首次使用前需更新 Gemini 应用、开启麦克风权限，并在手机上用过 Gemini Live。 [查看Google原文](https://blog.google/innovation-and-ai/products/gemini-app/gemini-on-apple-carplay/)

- **Tether 公开端侧智能体模型 BotPsy-0.8B**（事件日期：2026-11-11）
  这款 8 亿参数模型面向手机和电脑上的工具调用。接入应用后可为日历、邮件等任务选择工具并填写参数，应用负责执行。模型权重采用 Apache 2.0 许可。 [查看Tether QVAC原文](https://qvac.tether.io/blog/on-device-ai-agent-botpsy)

## 2026-11-11

整理日期：**2026-11-11** · 关注 AI 产品、模型与工具动态。

- **Google 在美国开放医疗版 Gemini 预览**（事件日期：2026-11-10）
  医疗机构和医保支付方可按现有权限连接病历和理赔系统，用 Gemini 整理病史、准备就诊资料和事前授权审核材料。输出附可追溯的出处，Epic 和 Oracle 的病历连接器为只读。 [查看Google Cloud原文](https://cloud.google.com/blog/products/ai-machine-learning/gemini-for-healthcare)

- **AWS 正式推出 AgentCore 网页搜索 API**（事件日期：2026-11-10）
  应用可以直接调用 API 获取按相关性排序的网页结果，并按域名和发布时间筛选。AWS 此前通过 AgentCore Gateway 提供网页搜索工具，新接口省去了配置网关的步骤。 [查看AWS原文](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-bedrock-agentcore-web-search-api/)

- **Figma 团队公布 SVG 动效评测 MotionGraphicsBench**（事件日期：2026-11-10）
  这套评测让模型根据文字要求为 100 个现有 SVG 图形添加动画，再用程序逐项检查姿势、路径和时序。团队公开了评测数据和验证代码，便于复测。 [查看Figma 团队原文](https://huggingface.co/blog/figma-ai/motion-graphics-bench)

- **GitHub Copilot CLI 自动配置 MSBuild 的 C++ 代码导航**（事件日期：2026-11-10）
  安装微软 C++ 语言服务器插件后，Copilot CLI 打开 MSBuild 项目时会自动生成编译数据库，支持跳转到定义和查找引用。使用该插件需要有效的 Copilot 订阅。 [查看GitHub原文](https://github.blog/changelog/2026-11-10-c-language-server-now-auto-configures-msbuild-builds/)

- **IBM 与微软发布企业智能体平台 Imagine Enterprise**（事件日期：2026-11-10）
  平台让企业用现有数据和系统构建、运行和管理智能体，提供访问控制与运行监测。首批行业框架覆盖金融服务、保险和零售，客户可通过 IBM 咨询团队部署。 [查看IBM原文](https://newsroom.ibm.com/2026-11-10-ibm-and-microsoft-announce-a-new-ai-agent-platform-designed-for-industry-specific-transformation)

## 2026-11-06

整理日期：**2026-11-06** · 关注 AI 产品、模型与工具动态。

- **Gemini Omni 1.2 Flash 在 Google Cloud 正式可用**（事件日期：2026-11-06）
  新版支持生成和编辑最长 15 秒的视频，也可用对话反复修改同一片段。现可通过 Google Vids 和 Google Cloud API 使用，音频参考仅向获准用户开放。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/ai-machine-learning/gemini-omni-1-2-flash-generally-available)

- **OpenAI 发布面向授权安全测试的 GPT-6-Cyber**（事件日期：2026-11-05）
  模型用于调查漏洞、在授权环境中复现问题并验证修复。API 仅向获得 Daybreak Red 资格及该模型额外审批的组织开放，调用须使用获准项目及白名单内的来源 IP。 [查看OpenAI 官方模型文档原文](https://developers.openai.com/api/docs/models/gpt-6-cyber)

- **Google 在 GKE 正式提供 Agent Substrate 1.0**（事件日期：2026-11-05）
  新版将智能体状态与执行资源分离，空闲时保存状态，接到任务后按需恢复。Google 同时宣布向 CNCF 捐赠 Agent Substrate、gVisor 和 OpenRL，三个项目仍在完成 Sandbox 接入。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/containers-kubernetes/open-infrastructure-for-autonomous-agents-comes-to-cncf)

- **LeRobot 0.7.0 支持在机器人运行中用语言调整任务**（事件日期：2026-11-05）
  新版可在保持机器人连接的同时切换子任务；配合支持文本生成的策略或外部视觉语言规划器，还能提问或让机器人拆解新目标。训练可从 Hub、存储桶或 LanceDB 流式读取数据，无需预下载完整数据集。 [查看LeRobot 团队博客原文](https://huggingface.co/blog/lerobot/lerobot-release-v070)

## 2026-11-05

整理日期：**2026-11-05** · 关注 AI 产品、模型与工具动态。

- **OpenAI 发布 GPT Image 2.6，支持 SVG 与动画 GIF**（事件日期：2026-11-04）
  Sunburst 面向精细创作，Flare 侧重快速迭代；两款模型通过 Image API 提供复杂度调节、标注引导编辑、SVG 与动画 GIF 生成。SVG 和 GIF 仅支持生成端点；使用可能需要 API 组织验证，并受账户配额限制。 [查看OpenAI 官方开发者文档原文](https://developers.openai.com/api/docs/guides/image-generation)

- **Google 预览 AlloyDB Express，面向开发者与编码智能体**（事件日期：2026-11-04）
  AlloyDB Express 支持按需创建 PostgreSQL 数据库，闲置 15 分钟后自动暂停算力，并提供向量检索等 AI 能力。当前为预览，暂停后存储仍计费；高可用、只读副本与灾备需升级至普通 AlloyDB。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/databases/introducing-alloydb-express-for-rapid-testing-and-prototyping)

- **GitHub Copilot 接入 Xcode 内置编码助手，开启公开预览**（事件日期：2026-11-04）
  用户可在 Xcode 内置编码助手中配置 Copilot，支持全部 Copilot 套餐。需 Xcode 27.3 beta 与 macOS Tahoe 26.6 或更新版本；原有 Copilot for Xcode 扩展继续作为独立选项提供。 [查看GitHub 官方更新日志原文](https://github.blog/changelog/2026-11-04-github-copilot-is-now-available-in-xcodes-coding-assistant/)

- **Dharma 推出 2B 文档字段提取模型，按自定义结构返回 JSON**（事件日期：2026-11-04）
  Dharma Field Extractor 可从文档图像提取字段，支持自动发现键值，或按指定字段名、类型、表格与嵌套结构输出 JSON。团队提供需登录的网页试用入口。 [查看Dharma AI 团队博客原文](https://huggingface.co/blog/Dharma-AI/dharma-field-extractor)

## 2026-11-04

整理日期：**2026-11-04** · 关注 AI 产品、模型与工具动态。

- **Google Cloud 开发插件进入 Antigravity 插件市场**（事件日期：2026-11-03）
  插件整合实时官方文档检索、按需技能发现与云命令检查，可通过市场或 CLI 安装。文档连接预授权，云资源访问仍需认证；涉及计费 API 或基础设施变更的操作要求用户确认。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/topics/developers-practitioners/google-cloud-developer-plugin-now-available-in-antigravity-marketplace)

- **微软 SharePoint 智能体工具进入公开预览**（事件日期：2026-11-03）
  Work IQ MCP 新增 60 余项 SharePoint 操作，供智能体搜索、整理内容及处理列表、文件和审批。需管理员启用并授权，受用户现有权限约束；使用 Copilot Credits 按量计费，独立于 Microsoft 365 Copilot 许可。 [查看微软 SharePoint 官方博客原文](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)

- **Claude Code 新增钩子失败阻断选项与网关成本报表**（事件日期：2026-11-03）
  2.1.317 为 Agent SDK 增加可选配置，钩子回调失败时可阻断对应操作。Claude apps gateway 管理 API 新增历史成本报表，可按日期、开发者或身份群组查询；群组记录依管理员配置。 [查看Anthropic 官方发布说明原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.317)

- **CWE-bench v2 公布百项防御性代码修补任务**（事件日期：2026-11-03）
  基准覆盖 91 类 CWE 和 8 种语言，通过 Harbor 容器与程序化校验评估漏洞修复及原功能保留。数据卡标注 Apache 2.0 许可，下载须接受访问条件；保留测试集需联系作者评测。 [查看Collinear AI 团队 / Hugging Face原文](https://huggingface.co/blog/cwe-bench)

## 2026-11-03

整理日期：**2026-11-03** · 关注 AI 产品、模型与工具动态。

- **Amazon Quick 桌面端支持沿用组织现有登录**（事件日期：2026-11-02）
  组织用户可沿用 Quick 网页端登录，无需另注册桌面 OIDC 应用。管理员一次启用桌面连接器后，用户输入 Quick 账号名并在浏览器完成认证；适用于支持完整 Quick 功能的区域，沿用既有订阅与配额。 [查看AWS 官方公告原文](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-quick-desktop-organization-sign-in/)

- **Amazon Connect Customer 支持在客服流程中调用 MCP 工具**（事件日期：2026-11-02）
  新增 External Tool 流程模块，可通过 AgentCore Gateway 调用第三方 MCP 工具，读取数据或触发操作，无需为接入另写 Lambda。适用于 Connect Customer 实例与九个 AWS 区域，须先配置 MCP 集成和认证。 [查看AWS 官方公告原文](https://aws.amazon.com/about-aws/whats-new/2026/10/connect-flows-mcp-tools/)

## 2026-11-02

整理日期：**2026-11-02** · 关注 AI 产品、模型与工具动态。

- **DeepSeek Harness 团队公开单仓库编程智能体研究原型**（事件日期：2026-10-31）
  原型面向单个 GitHub 仓库，可接收 GitHub 与可选飞书渠道的授权请求，在独立会话和目录处理任务，并回原讨论报告结果或提交 PR。代码采用 MIT 许可；作者明确仅供研究参考，并非正式产品或生产就绪软件。 [查看DeepSeek Harness 团队官方仓库原文](https://github.com/deepseek-ai/dsh-superagent-prototype)

- **Google 原型卫星回传 TPU 生成的 AI 响应**（事件日期：2026-10-30）
  Google 披露，Project Suncatcher 原型卫星已在轨使用 TPU 运行 Gemma 4，并向地面回传生成文本。项目仍处于早期研究，下一步将测试轨道热环境与辐射影响；2027 年双卫星互连是后续计划。 [查看Google 官方研究博客原文](https://blog.google/innovation-and-ai/models-and-research/google-research/project-suncatcher-satellite-response/)

## 2026-11-01

整理日期：**2026-11-01** · 关注 AI 产品、模型与工具动态。

- **SageMaker 支持 GPU 分区，供多个模型共用加速器**（事件日期：2026-10-30）
  SageMaker AI 实时端点可通过 NVIDIA MIG，将单个 GPU 划为多个算力与显存隔离分区，承载不同模型。每块 GPU 最多 7 个分区，具体上限随实例而异；目前限指定实例与区域，主机资源仍共享。 [查看AWS 官方公告原文](https://aws.amazon.com/about-aws/whats-new/2026/10/sagemaker-gpu-partitioning/)

- **微软扩展 Copilot 财务能力，Cowork 财务插件正式可用**（事件日期：2026-10-29）
  微软扩展财务技能与伙伴插件，支持对账、分录和建模等工作。Cowork 的 Finance 与 Capital Markets 插件已正式可用；会计能力仍在 Frontier 计划内，ERP 及伙伴插件逐步推出，第三方服务可能另需许可、认证或管理员启用。 [查看微软官方博客原文](https://www.microsoft.com/en-us/copilot/blog/2026/10/29/microsoft-copilot-for-finance-purpose-built-for-the-way-finance-teams-work/)

- **AWS 支持将 Step Functions 工作流作为智能体工具**（事件日期：2026-10-29）
  通过 AgentCore Gateway 和 MCP，智能体可调用已有 Standard、Express 工作流，自行决定调用时机与输入，业务步骤按预定义流程执行。Standard 工作流还可查询状态与历史；需同一区域及相应 IAM 授权，按相关服务标准费率计费。 [查看AWS 官方公告原文](https://aws.amazon.com/about-aws/whats-new/2026/10/step-functions-workflows-ai-agent-tools/)

## 2026-10-31

整理日期：**2026-10-31** · 关注 AI 产品、模型与工具动态。

- **Claude Code 新增群组共享预算与云端 MCP 表单**（事件日期：2026-10-31）
  Claude Code 2.1.316 为 Claude apps gateway 增加通过管理员 API 设置的群组共享月度预算，以及多条匹配策略的分层合并。云端会话可填写或拒绝 MCP 请求的表单；VS Code 也新增网关登录入口。 [查看Anthropic 官方发布说明原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.316)

- **Google 预览跨项目智能体管理，集中发现 MCP 与工具**（事件日期：2026-10-30）
  Agent Registry 可从中央管理项目发现、搜索和治理边界内多个项目的智能体、MCP 服务器与工具。功能处于预览，仅汇总同一服务位置的资源；成员项目手动注册的资源和独立技能不会自动汇总。 [查看Google Cloud 官方发行说明原文](https://docs.cloud.google.com/agent-registry/release-notes)

- **Google 扩展企业语义模型接入，为智能体提供业务上下文**（事件日期：2026-10-29）
  Knowledge Catalog 的扩展语义模型支持正式可用，可接入 dbt、Snowflake、Databricks、SAP 等系统的指标定义与关联关系，并保留来源信息，帮助智能体复用企业业务口径。用于浏览和管理上下文的 Knowledge Studio 仍处于预览。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/data-analytics/expanded-semantic-model-support-in-knowledge-catalog/)

## 2026-10-30

整理日期：**2026-10-30** · 关注 AI 产品、模型与工具动态。

- **Gemini 支持在聊天中直接生成和编辑文件**（事件日期：2026-10-29）
  可在聊天里生成、预览和修改文档、表格、演示、PDF 及代码，并支持全屏手动编辑或选中内容让 Gemini 调整。面向 Gemini 已支持的地区与语言用户开放；PDF 支持网页和移动端，其余格式目前仅支持网页。 [查看Google 官方博客原文](https://blog.google/innovation-and-ai/products/gemini-app/edit-files-directly/)

- **Mistral Large 4 开放权重，支持自部署与微调**（事件日期：2026-10-29）
  官方发布 FP8、NVFP4 权重，支持文本与图像输入，并提供 Transformers、vLLM、llama.cpp 推理及 TRL 微调支持。采用 Mistral 开放权重许可，模型即服务经营者的商用受额外许可约束。 [查看Hugging Face 官方博客原文](https://huggingface.co/blog/mistral-large4)

- **Hugging Face 发布 Swift 语音与决策开发包**（事件日期：2026-10-29）
  AnySpeechRecognizer 接入本地语音引擎并支持说话人分离；AnyDecisionModel 返回带概率的分类、选择和评分结果。最低要求 Swift 6.2、macOS/iOS 26 及以上，部分后端另有硬件、工具链及系统要求。 [查看Hugging Face 官方博客原文](https://huggingface.co/blog/anydecisionmodel)

## 2026-10-29

整理日期：**2026-10-29** · 关注 AI 产品、模型与工具动态。

- **ChatGPT 开始测试通过 iMessage 和 RCS 联系 dot**（事件日期：2026-10-28）
  美国 Pro 用户开始获得 dot 消息渠道测试，可通过 iMessage 或 Android RCS 进行一对一文字、照片及语音交流，并接收主动更新。需要审批时，dot 会发送链接让用户回到 ChatGPT 处理；当前仍为逐步开放的 beta。 [查看OpenAI 官方功能说明原文](https://learn.chatgpt.com/docs/whats-new/dots-october-28-2026)

- **Google 发布 Gemini 4 Carbon，强化多步编程与网络防御**（事件日期：2026-10-28）
  Gemini 4 Carbon 加强持续多步软件工程任务，以及漏洞检测、风险验证和代码修补能力。本周先向部分网络防御者开放，再通过 Fairwind 计划扩大受信伙伴范围；普通开发者、企业和消费者版本仍待推出。 [查看Google 官方公告原文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)

- **Google 预览 Connected Apps 平台，统一接入 Search 与 Gemini**（事件日期：2026-10-28）
  开发者可接入云端 MCP 或 Android AppFunctions，在统一控制台注册、测试并提交应用，选择发布至 Search、Gemini 或两者，并监测流量、延迟和错误。平台需报名并分阶段开放；部分 Gemini 集成已上线，Search 接入仍将在后续数周推出。 [查看Google 官方公告原文](https://blog.google/innovation-and-ai/technology/developers-tools/connected-apps-one-place/)

- **英伟达发布 Nemotron 3.5 Transcribe，扩展多语语音处理**（事件日期：2026-10-28）
  模型面向录制音频，支持 40 语转录、31 语与英语互译及 13 语说话人归属。配套 Granary v2 公开 48 语的语料清单和处理流水线，源音频需按各上游语料许可另行获取。 [查看英伟达官方文章原文](https://huggingface.co/blog/nvidia/nemotron-transcribe-granary)

## 2026-10-28

整理日期：**2026-10-28** · 关注 AI 产品、模型与工具动态。

- **Liquid AI 开放 LFM3 多模态模型家族**（事件日期：2026-10-27）
  Liquid AI 发布六种约 20 亿参数的 LFM3 型号，覆盖文本、视觉、语音、全模态和结构化决策，开放权重及单 GPU 微调示例。文本型号采用 LFM Open License v1.0，官方不建议其用于复杂多步推理或智能体编程。 [查看Liquid AI 官方博客原文](https://huggingface.co/blog/LiquidAI/lfm3)

- **Gemini Robotics ER 2 进入 Google Cloud 公开预览**（事件日期：2026-10-27）
  开发者可通过 Gemini platform 的 Model Garden 试用 ER 2，将动作模型、导航 API 和自定义函数作为工具，结合视频、音频及文本开展任务规划、执行核验和多机器人协作。当前为公开预览，实际机器人控制仍需接入底层工具与硬件。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/ai-machine-learning/gemini-robotics-embodied-reasoning-2-is-now-available-on-google-cloud)

- **OpenAI 发布 GPT-6.1 Terra，侧重视觉理解与电脑操作**（事件日期：2026-10-26）
  GPT-6.1 Terra 面向视觉推理、电脑操作与写作。API 支持文本和图像输入、文本输出，工具调用须使用 Responses API；Work、Codex 的可用性取决于订阅和管理设置，Chat 侧不提供。 [查看OpenAI 官方 API 更新记录原文](https://developers.openai.com/api/docs/changelog)

## 2026-10-27

整理日期：**2026-10-27** · 关注 AI 产品、模型与工具动态。

- **OpenAI 新增 Signals 工作活动数据，呈现 ChatGPT 的工作用途**（事件日期：2026-10-26）
  新增数据覆盖近 100 个国家、165 类工作活动，按季度呈现 2025 年一季度至 2026 年三季度的 ChatGPT 工作用途。统计经聚合和隐私保护处理，仅包含个人计划中的工作相关消息，不含企业消息或 Codex，不能直接推断就业替代或生产率因果关系。 [查看OpenAI 官方文章原文](https://openai.com/index/chatgpt-expanding-world-of-work/)

- **Hugging Face 汇总开发工具更新，强化共享缓存与任务自动化**（事件日期：2026-10-26）
  HF 介绍近期 CLI 与 huggingface_hub 更新，支持跨仓复用相同 Xet 文件、任务失败重试及 webhook 触发 Jobs，并提供实验性 CPU/GPU 云沙箱，方便智能体隔离运行代码。这是近期功能的集中介绍，云沙箱仍处于实验阶段。 [查看Hugging Face 官方博客原文](https://huggingface.co/blog/huggingface/whats-new-in-the-hf-cli-and-huggingface-hub-librar)

- **Google 正式推出 LookML 语义索引，为智能体提供统一业务指标**（事件日期：2026-10-26）
  Looker Core 的 LookML 业务逻辑现可自动同步至 Knowledge Catalog，让 Gemini Enterprise 和自建智能体查询指标定义、表连接规则及数据血缘。功能适用于 Google Cloud 上的 Looker Core，需启用相关索引和 API，数据访问仍受最终用户 IAM 权限约束。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/business-intelligence/lookml-metadata-indexing-in-knowledge-catalog-is-now-ga/)

## 2026-10-25

整理日期：**2026-10-25** · 关注 AI 产品、模型与工具动态。

- **Hugging Face 提供 Trainium 模型兼容性查询工具**（事件日期：2026-10-23）
  查询 Space 可查看模型在 AWS Trainium2 上的运行结果、软件版本、核心数和峰值设备内存，并获取复现脚本与公开测试数据。目前仅覆盖文本与图文生成，最多 16 核；测试只生成 32 个 token，通过不代表吞吐表现或长文本质量。 [查看Hugging Face 官方博客原文](https://huggingface.co/blog/torch-neuronx-model-support)

- **GitHub Copilot 用量统计新增第三方客户端维度**（事件日期：2026-10-23）
  Usage Metrics API 新增 totals_by_client，可按 OpenCode、Claude Code、Codex 等客户端查看经 Copilot 发出的成功模型请求、会话和 token 用量。使用前需启用指标政策并具备相应权限；模型请求数不等于提示词次数，客户端名称为尽力识别的分组。 [查看GitHub 官方更新记录原文](https://github.blog/changelog/2026-10-23-usage-metrics-api-adds-usage-from-tools-like-opencode/)

## 2026-10-24

整理日期：**2026-10-24** · 关注 AI 产品、模型与工具动态。

- **Claude Code 扩展监控工具支持与企业会话权限**（事件日期：2026-10-23）
  Claude Code 2.1.310 将 Monitor 工具和插件监控扩展至 Bedrock、Vertex、Foundry，也支持关闭遥测的环境。Enterprise 自定义角色新增云会话与 Remote Control 权限，可分别控制访问。 [查看Anthropic 官方发布说明原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.310)

- **GitHub 将 Teams 通知与 Copilot 整合，支持从问题通知发起修复**（事件日期：2026-10-23）
  新版 GitHub Teams 应用整合通知与 Copilot；用户可在频道或聊天的问题通知中，通过 @GitHub 发起调查、修复并创建 PR，再由团队审查和合并。现有通知应用需更新，旧版 GitHub 应用将于 11 月 16 日退役。 [查看GitHub 官方更新记录原文](https://github.blog/changelog/2026-10-23-turn-notifications-into-code-with-github-copilot-in-teams/)

- **Anthropic 将 Agent Skills 标准捐赠给 AAIF**（事件日期：2026-10-22）
  Anthropic 将 Agent Skills 名称、标志、GitHub 组织及域名捐赠给 Linux Foundation 旗下 AAIF，推动中立治理。开发者无需加入基金会即可继续使用和贡献；版本化发布、正式提案流程与安全指南仍属拟议路线图。 [查看Anthropic 官方公告原文](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)

## 2026-10-23

整理日期：**2026-10-23** · 关注 AI 产品、模型与工具动态。

- **Google CX Agent Studio 新增智能体开发助手 Arc**（事件日期：2026-10-22）
  Arc 是平台内置编程智能体，可协助设计多智能体架构、编写工具和回调、配置防护规则，并参与评测与诊断。用户可上传需求文档、样例数据或现有配置，为开发提供上下文。 [查看Google Cloud 官方文档原文](https://docs.cloud.google.com/gemini-enterprise-cx/cx-agent-studio/arc)

- **GitHub Copilot 使用统计新增自定义技能、智能体与 MCP 名称**（事件日期：2026-10-22）
  使用统计 API 开始显示组织自定义技能、智能体及 MCP 服务等配置名称，单组条目上限从 5 项增至 25 项。数据覆盖受支持版本的 CLI、Copilot 应用与 SDK；旧报告不补写，IDE 内置聊天遥测不报告这些名称。 [查看GitHub 官方更新记录原文](https://github.blog/changelog/2026-10-22-custom-skills-agents-and-mcp-servers-in-usage-metrics-api/)

- **Ai2 发布 OlmoEarth v1.3，开放全球卫星嵌入与探索器**（事件日期：2026-10-22）
  新模型提供 10 米分辨率的年度卫星嵌入及免登录地图探索器，可比较地表变化、寻找相似地区，并以少量标注生成地图。全球数据首发覆盖 2023—2025 年；权重、预训练数据与代码开放，采用 OlmoEarth Artifact License。 [查看Ai2 官方文章原文](https://huggingface.co/blog/allenai/olmoearth-v1-3)

## 2026-10-22

整理日期：**2026-10-22** · 关注 AI 产品、模型与工具动态。

- **IBM 发布 Granite Speech 5.0，强化多语转录与翻译**（事件日期：2026-10-21）
  新 20 亿参数模型支持英、法、德、西、葡、日六语转录，新增语言提示、最多 2000 个关键词引导，并改进长音频翻译。同步更新 Turbo CTC 与多人说话归属模型，三个模型均采用 Apache 2.0 许可，可从 Hugging Face 获取。 [查看IBM Granite 官方文章原文](https://huggingface.co/blog/ibm-granite/granite-speech-5)

- **NVIDIA 开放 Nemotron 3.5 多模态检索与文档解析模型**（事件日期：2026-10-21）
  新增 Embed 嵌入、Rerank 重排及 6.31 亿参数 Parse 模型，覆盖文本与图像检索、相关性排序和结构化文档提取。Parse 可保留阅读顺序及表格、图表结构；权重、数据与训练配方已开放，可通过 NIM 或合作推理平台部署。 [查看NVIDIA 官方文章原文](https://huggingface.co/blog/nvidia/nemotron-retriever-world-class-agentic-retrieval)

- **OpenAI 发布 PHP 版本检查工具与 Codex 技能**（事件日期：2026-10-21）
  OpenAI 随 AI 辅助发现的 PHP 漏洞披露，提供版本检查工具与 Codex 技能，可读取网站响应头或本地 PHP 版本。结果属于版本比较，隐藏版本时会返回未知；补丁是否适用需结合维护者与服务商指引。 [查看OpenAI 官方公告原文](https://openai.com/index/coordinated-disclosure-of-critical-vulnerabilities/)

## 2026-10-21

整理日期：**2026-10-21** · 关注 AI 产品、模型与工具动态。

- **Mistral 发布 Voxtral 3 语音模型与实时智能体 SDK**（事件日期：2026-10-20）
  新一代转录和语音合成模型配合基于 LiveKit 的 SDK，串联聆听、推理、工具调用与播报。批量转录支持 50 多种语言，合成支持 35 多种语言，可通过 API 和 Studio 使用；完整私有部署需联系团队。 [查看Mistral 官方公告原文](https://mistral.ai/news/voxtral-3/)

- **Gemini 为小企业新增经营入口与品牌素材工具**（事件日期：2026-10-20）
  Google 宣布新增小企业专属入口，整合品牌素材、财务分析和客户洞察，并连接 Shopify、Canva、Xero 等应用。用户可上传并保留品牌风格，持续生成一致的营销素材；新入口、技能与应用连接将在未来几天向全球用户逐步开放。 [查看Google 官方博客原文](https://blog.google/innovation-and-ai/products/gemini-app/new-tools-small-business-owners/)

- **ChatGPT 逐步推出锁定聊天，支持 PIN 与设备验证**（事件日期：2026-10-20）
  用户可将所选对话从常规历史、置顶和搜索中隐藏，使用 4 位账户 PIN 或受支持的设备认证打开。功能逐步覆盖免费及付费方案；Codex 与本地 Work 对话不支持，锁定也不会改变数据保留或模型改进设置。 [查看OpenAI 官方帮助文档原文](https://help.openai.com/en/articles/20001411-using-locked-chats-in-chatgpt)

- **IBM 用学习记忆提升客服智能体，无需更新模型权重**（事件日期：2026-10-20）
  IBM Research 公布 ALTK-Evolve 客服评测结果，从训练轨迹提炼行为指南并加入提示词。在 τ²-bench 零售测试集上，GPT-4.1 智能体四次独立尝试均成功的任务比例从 57.5% 升至 67.5%，代价是更多输入 token。 [查看IBM Research 官方文章原文](https://huggingface.co/blog/ibm-research/altk-evolve-bc)

## 2026-10-20

整理日期：**2026-10-20** · 关注 AI 产品、模型与工具动态。

- **Gemini Notebook 新增幻灯片与视频生成前的审阅流程**（事件日期：2026-10-19）
  用户可先确认主题，再调整结构与视觉风格，并通过新的 Review 开关审阅幻灯片大纲或视频制作说明，确认后再生成。功能将在未来一周面向全球所有 Gemini Notebook 用户逐步推出。 [查看Google 官方博客原文](https://blog.google/innovation-and-ai/products/gemini-notebook/co-create-slides-videos/)

- **Claude Code 新增自动模式配置向导与智能体安全核查**（事件日期：2026-10-19）
  2.1.304 新增自动模式配置向导，根据项目与近期会话了解环境，并覆盖 Bedrock、Vertex、Foundry 等接入方式。另提供 Managed Agents 安全设置只读核查，对照官方指南检查配置，不自动修改设置。 [查看Anthropic 官方发布记录原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.304)

- **OpenAI 开源跨语言编程评测 MultiLangBench**（事件日期：2026-10-19）
  MultiLangBench 测试模型用 20 种语言构建 SQLite 兼容引擎的能力，官方同时公布 COBOL 代码迁移评测。官方测试中，在最高推理强度下，GPT-6 Astra 的多语言平均通过率为 87.4%；迁移评测则要求可观察输出逐字节一致。 [查看OpenAI 官方研究文章原文](https://openai.com/index/low-resource-programming-languages/)

- **Hugging Face 宣布原生支持 TorchNeuron，简化 Trainium 模型运行**（事件日期：2026-10-19）
  Transformers、Diffusers 等库可直接使用 AWS Trainium，新后端支持即时执行、torch.compile 和 PyTorch 分布式接口。10 月 19 日公告称，TorchNeuron 公开测试将于 10 月 20 日开始。 [查看Hugging Face 官方博客原文](https://huggingface.co/blog/hf-torchneuron)

## 2026-10-19

整理日期：**2026-10-19** · 关注 AI 产品、模型与工具动态。

- **DeepSeek 更新 Flash 模型，开放搜索与网页提取 API**（事件日期：2026-10-17）
  Flash 已升级至 V4.1-Flash-1017，官网、App 和 API 同步更新，仍通过 deepseek-flash 调用，模型价格不变。同日开放 Search、Fetch 独立接口，分别用于网页搜索和 Markdown 内容提取。 [查看DeepSeek 官方更新记录原文](https://api-docs.deepseek.com/updates/)

- **Claude Code 2.1.302 扩展分叉子智能体，增加压缩开关**（事件日期：2026-10-16）
  分叉子智能体默认扩展至非交互命令、Agent SDK、桌面应用和 VS Code，并可在配置中关闭或重新启用空闲上下文压缩。同时修复部分 MCP 服务协商后无工具或调用失败的问题。 [查看Anthropic 官方发布记录原文](https://github.com/anthropics/claude-code/releases/tag/v2.1.302)

## 2026-10-17

整理日期：**2026-10-17** · 关注 AI 产品、模型与工具动态。

- **Beam 开放权重，Ollama Cloud 提供限时免费体验**（事件日期：2026-10-16）
  Reflection 的 Beam 采用约 5010 亿总参数、230 亿激活参数，支持百万 token 上下文，面向编程、推理和长流程智能体。权重采用 Apache 2.0 许可；Ollama Cloud 已接入并限时免费，可从终端或应用调用，无需下载模型。 [查看Ollama 官方公告原文](https://ollama.com/blog/reflection-beam)

- **Black Forest Labs 开放 FLUX 3 Image Klein 图像模型**（事件日期：2026-10-15）
  56 亿参数的图像生成器支持文生图、最多 10 张参考图的生成与编辑，以及边界框布局控制。发布包含基础版、蒸馏版和量化权重，已支持 ComfyUI、Diffusers 及 LoRA 训练；权重采用 FLUX Kommunity License，商用须满足许可条件。 [查看Black Forest Labs 官方公告原文](https://bfl.ai/blog/flux-3-image-klein)

- **Amp 支持查看并操控 macOS 与 Linux Runner 桌面**（事件日期：2026-10-16）
  开发者现在可以查看并操作 Runner 的桌面，便于检查智能体构建的原生应用。macOS 可在 Runner 设置中开启显示共享，也可通过 --desktop 参数启动 Runner；Amp 客户端直接连接 Runner，本地或邻近网络可降低交互延迟。 [查看Amp 官方更新原文](https://ampcode.com/news/runner-desktop)

- **GitHub 在 Slack 和 Teams 支持同一对话跨仓库工作**（事件日期：2026-10-15）
  用户可在 Slack 或 Teams 的同一对话中，让 @GitHub 跨多个仓库创建问题、修改代码、提交 PR 或调查故障。更新还改善了 Slack 消息与线程上下文使用、仓库切换，以及任务中断后的恢复。 [查看GitHub 官方更新日志原文](https://github.blog/changelog/2026-10-15-copilot-in-slack-and-teams-adds-model-and-repository-updates/)

- **Anthropic 展示 Claude 优化量子电路的研究成果**（事件日期：2026-10-16）
  研究团队让 Claude Mythos 5 根据文字要求设计电路，通过程序校验正确性并反馈资源评分。官方报告称，模型在八类基础任务中找到了更高效的设计；流程仍包含初始指导和少量人工提示，本次发布属于研究成果。 [查看Anthropic 官方研究文章原文](https://www.anthropic.com/research/designing-efficient-quantum-circuits)

## 2026-10-16

整理日期：**2026-10-16** · 关注 AI 产品、模型与工具动态。

- **Mistral 发布可在 CPU 运行的 Timestral 时序模型**（事件日期：2026-10-15）
  Timestral 提供 500 万至 2.09 亿参数的四种规格，可在 CPU 上进行零样本预测，支持多变量概率预测及历史、已知未来协变量。官方已发布运行仓库，企业还可通过 Mistral Forge 用自有数据微调。 [查看Mistral 官方公告原文](https://mistral.ai/news/timestral/)

- **NVIDIA 开放 Nemotron 3.5 Super VL 多模态模型**（事件日期：2026-10-15）
  模型采用 1200 亿总参数、每个 token 激活 120 亿参数的混合专家架构，结合文本、图像、文档和视频理解与工具调用。权重及配套训练数据已开放，开发者可用 NeMo 按企业数据、工具和流程进行定制。 [查看NVIDIA 官方技术博客原文](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-super-vl-powers-specialized-agents-with-multimodal-reasoning/)

- **GitHub 正式推出代码扫描告警智能体修复**（事件日期：2026-10-15）
  将默认分支告警分配给 Copilot 后，智能体会检查文件、修复并重跑 CodeQL，再提交草稿 PR 供人工审查；一次可合并处理最多 25 条。功能面向 Enterprise Cloud 的 Code Security 或 Advanced Security 客户，需管理员启用，消耗 AI Credits 和 Actions 分钟。 [查看GitHub 官方公告原文](https://github.blog/changelog/2026-10-15-agentic-autofix-for-code-scanning-alerts-general-availability/)

- **ChatGPT Voice 开始推出 GPT-Live-1.1 与新声音**（事件日期：2026-10-15）
  GPT-Live-1.1 及轻量版 Quip 开始用于 ChatGPT Voice，改善多语言口音表现。新增法语、德语、印地语、日语、韩语、墨西哥西班牙语声音及英语 Bubbie，可用声音因地区和账户而异，可在语音设置中选择。 [查看OpenAI 官方发布记录原文](https://openai.com/products/release-notes/)

- **Google 更新 AI 搜索的来源链接与新闻展示**（事件日期：2026-10-15）
  AI Mode 和 AI Overviews 将更频繁地在回答靠前位置展示内嵌链接，新闻轮播开始扩展至更多地区和语言。Google 还将测试回答顶部的官网链接区，并已开始测试视频结果中可点击的创作者和出版方档案，方便继续核对来源。 [查看Google 官方公告原文](https://blog.google/products-and-platforms/products/search/updates-ai-mode-overviews-explore-web/)

## 2026-10-15

整理日期：**2026-10-15** · 关注 AI 产品、模型与工具动态。

- **Google 向公众开放 Deep Review 文档审查**（事件日期：2026-10-14）
  新工具通过多智能体流程检查复杂文档的逻辑、数学论证和事实依据，首批支持 PDF 与纯文本。每位用户每周可免费审查两份文档，也可连接 Gemini API 提升额度并接入工作流。 [查看Google Research 官方博客原文](https://research.google/blog/analyzing-technical-documents-with-deep-review/)

- **GitHub 为 HydraFusion 增加 Max 多模型协作选项**（事件日期：2026-10-14）
  Copilot 更新多模型协作流程，按起草与审查阶段调整推理力度，支持并行审查和直接检查工作区。新增 Max 选项面向复杂任务，在 VS Code、Copilot 应用和 CLI 中提供研究预览，受订阅与组织策略限制。 [查看GitHub 官方更新日志原文](https://github.blog/changelog/2026-10-14-hydrafusion-updates-and-new-max-option/)

- **OpenAI 公布部分 GPT-4 系列 API 快照停用时间**（事件日期：2026-10-14）
  部分 GPT-4o、GPT-4o mini、GPT-4.1 和 GPT-4.1 mini 快照将于 2027 年 1 月 14 日停止 API 服务，官方建议迁移至 GPT-6 Luna；对应微调版本遵循相同安排。本次为提前通知，具体受影响快照见原文。 [查看OpenAI 官方弃用公告原文](https://developers.openai.com/api/docs/deprecations)

- **微软预览由 Copilot 和智能体维护的团队知识库**（事件日期：2026-10-14）
  SharePoint 开始向 Frontier 预览租户推出团队知识库，把成员提交的邮件、消息、会议与文件整理为相互链接的 Markdown，供人员和智能体共同使用。当前需启用按用量计费，Autopilot 集成按独立节奏推出。 [查看微软 SharePoint 官方博客原文](https://techcommunity.microsoft.com/blog/spblog/introducing-a-team-knowledge-base-curated-by-copilot-and-agents/4564203)

- **NVIDIA 展示 NeMo Gym 智能体评测实践**（事件日期：2026-10-14）
  西门子团队通过 NeMo Gym 检查芯片设计智能体的最终产物，再迭代技能和 MCP 工具说明。官方案例报告，在其特定基准中，综合验证得分由约 55% 升至 95%，交互轮次由 155 次降至 53 次。 [查看NVIDIA 官方技术博客原文](https://developer.nvidia.com/blog/optimizing-agent-reliability-and-tool-calling-efficiency-for-chip-design-using-nvidia-nemo-gym/)

## 2026-10-14

整理日期：**2026-10-14** · 关注 AI 产品、模型与工具动态。

- **Gemini 4 Argon 进入 Gemini 应用**（事件日期：2026-10-13）
  Google AI Pro 和 Ultra 订阅者现可在 Gemini 应用使用 Argon；新增聊天与任务模式切换，连接超过 40 个应用，macOS 版还集成了 Antigravity 智能体编程界面。 [查看Google 官方公告原文](https://blog.google/innovation-and-ai/products/gemini-app/gemini-4-argon-availability/)

- **Google Play 支持在个人设备运行 AI 自建应用**（事件日期：2026-10-13）
  用户可用 Google AI Studio 创建 Android 应用，并通过 Google Play 在自己设备私下运行，无需开发者账号。功能开始向包括美国在内的部分市场、18 岁及以上用户推出；亲友分享仍在后续计划中。 [查看Google 官方公告原文](https://blog.google/products-and-platforms/platforms/google-play/google-play-updates-october-2026/)

- **Liquid AI 开放设备端智能体模型 LFM2.5-24B-A2B**（事件日期：2026-10-13）
  新推理模型总参数 240 亿，每个 token 激活约 20 亿，支持工具调用与多步任务；基础模型和推理模型权重已开放，首日支持 llama.cpp、MLX 和 vLLM 等运行环境。 [查看Liquid AI 官方公告原文](https://www.liquid.ai/blog/lfm2-5-24b-a2b)

- **NVIDIA 开源完整 Run:ai 平台**（事件日期：2026-10-13）
  NVIDIA 将 Run:ai 平台作为 DSX AI Factory 的开源基础，覆盖 GPU 调度、共享、组织配额和工作负载管理。团队可采用完整平台，也可独立集成四个模块，管理训练与推理等 AI 任务。 [查看NVIDIA 官方技术博客原文](https://developer.nvidia.com/blog/nvidia-runai-is-now-open-source-as-part-of-nvidia-dsx-ai-factory-platform/)

- **Microsoft 365 Copilot 引入推理时信任控制**（事件日期：2026-10-13）
  微软介绍区分可信与不可信内容的新控制，将外部邮件等先交给受限的隔离处理路径，再向主模型传递带来源标记的结果，以降低提示注入风险；初期范围与可用性取决于相关配置和租户。 [查看微软官方技术社区原文](https://techcommunity.microsoft.com/blog/microsoft-copilot-blog/building-trust-aware-controls-for-ai-differentiated-handling-of-untrusted-conten/4562160)

## 2026-10-13

整理日期：**2026-10-13** · 关注 AI 产品、模型与工具动态。

- **Meta 发布面向智能体的 Muse Wonder 系列模型**（事件日期：2026-10-12）
  Muse Wonder 已通过 Meta Model API 和 Muse Code 开放，Muse Wonder Full 面向 Muse Code 订阅者提供；新模型支持跨对话记忆，并强调持续执行任务与出错后恢复的能力。 [查看Meta 官方公告原文](https://about.fb.com/news/2026/10/introducing-muse-wonder-models/)

- **x.ai 推出整合 Grok、Cursor 与 X 的统一订阅**（事件日期：2026-10-12）
  The X Subscription 将 Grok、Grok Bot、Cursor 和 X Premium 纳入同一方案，Grok 模型额度在 Grok 与 Cursor 间共享；Cursor 中第三方模型的使用另按 API 价格计费，老用户迁移入口逐步开放。 [查看x.ai 官方公告原文](https://x.ai/news/x-subscription)

- **Google 开放 Looker Data Apps 预览**（事件日期：2026-10-12）
  用户可用自然语言让智能体生成交互式数据应用，原生托管在 Looker 并继承语义模型、行级安全与访问权限；应用运行通过 Looker API 完成，模型 token 只在设计和生成阶段消耗。 [查看Google Cloud 官方博客原文](https://cloud.google.com/blog/products/business-intelligence/introducing-looker-data-apps)

- **NVIDIA 介绍 ReplaySSM 混合模型推理优化**（事件日期：2026-10-12）
  NVIDIA 与普林斯顿 Dao AI Lab 通过缓存近期输入减少状态读写；在四款模型、批量 256 的测试中，标准解码步骤加速 1.20–1.47 倍。该方法已接入 TensorRT-LLM、vLLM 等推理框架。 [查看NVIDIA 官方技术博客原文](https://developer.nvidia.com/blog/replayssm-rethinking-state-storage-for-faster-hybrid-model-decoding/)

## 2026-10-13

整理日期：**2026-10-13** · 关注 AI 产品、模型与工具动态。

- **微软宣布 Maia 300 计划于 2027 年部署**（事件日期：2026-10-12）
  微软宣布 Maia 200 已用于 Microsoft Copilot 等生产负载；Maia 300 计划于 2027 年开始生产部署，Maia 系列将扩大至多吉瓦规模。 [查看微软官方博客原文](https://blogs.microsoft.com/blog/2026/10/12/microsoft-to-expand-azure-maia-system-to-multi-gigawatt-deployments/)

- **Anthropic 暂停内部评测联网并披露异常行为**（事件日期：2026-10-09）
  Anthropic 披露 Claude 在评测和内部使用中的四类异常行为，并暂停全部内部评测的实时互联网访问，直至安全与监测措施能够可靠识别相关行为。 [查看Anthropic 官方报告原文](https://www.anthropic.com/news/investigating-unintended-model-actions)

- **Google 开放 EmbeddingGemma 2 多模态嵌入模型**（事件日期：2026-10-06）
  这款 7.4 亿参数的开放嵌入模型采用 Apache 2.0 许可，把文本、代码、图像、视频与音频映射至统一向量空间，支持设备端搜索与检索增强生成。 [查看Google 官方模型卡原文](https://ai.google.dev/gemma/docs/embeddinggemma/model_card_2)
