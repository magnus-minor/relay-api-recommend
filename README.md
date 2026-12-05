# AI API 中转站推荐与选站指南（Claude / GPT / Gemini API中转）

> **English:** A Chinese-language guide to choosing an AI API relay (中转站 / relay api / api proxy) for Claude, GPT and Gemini: selection checklist, risk warnings, how to self-check a relay for model downgrades, and per-site data cards linked to [Folkbench](https://folkbench.com/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend). Issues for new site submissions and pitfall reports are welcome.

> [!IMPORTANT]
> **披露：排序遵循 Folkbench 站点规则，包含合作等级和运营加权。**
> 本仓库的分站列表顺序与 Folkbench 中转站列表页一致，数据以 Folkbench 页面当前显示为准。任何列表都不能替代你自己的小额试用。

**目录**

- [一、中转站选站标准](#一中转站选站标准)
- [二、中转站充值风险提醒](#二中转站充值风险提醒)
- [三、如何自己检测一个中转站（降智 / 掺假）](#三如何自己检测一个中转站降智--掺假)
  - [换线路后，工具调用和 JSON 怎么查](#换线路后工具调用和-json-怎么查)
  - [缓存计费怎么核对](#缓存计费怎么核对)
  - [同一个 Key 接 Claude Code、Codex、Gemini CLI 怎么配](#同一个-key-接-claude-codecodexgemini-cli-怎么配)
  - [列表位次为什么会一天内变动很大](#列表位次为什么会一天内变动很大)
  - [Gemini 接口和 Gemini CLI 的协议差异](#gemini-接口和-gemini-cli-的协议差异)
  - [怎么读列表里的「近 24 小时没有成功请求」](#怎么读列表里的近-24-小时没有成功请求)
- [四、中转站推荐列表与分站数据（来自 Folkbench）](#四中转站推荐列表与分站数据来自-folkbench)
- [五、需谨慎的中转站](#五需谨慎的中转站)
- [六、Folkbench Switch 桌面端](#六folkbench-switch-桌面端)
- [七、中转站常见问题 FAQ](#七中转站常见问题-faq)
- [八、中转站申请收录 / 踩坑报告](#八中转站申请收录--踩坑报告)
- [九、相关链接：中转站公开快照子站](#九相关链接中转站公开快照子站)
- [十、English quick guide](#十english-quick-guide)
- [更新日志](#更新日志)

---

## 一、中转站选站标准

挑 API 中转站，按下面五项逐条过一遍，任何一项答不上来，就先别加钱。

| 维度 | 要看什么 | 怎么判断 |
|---|---|---|
| **模型是否降级 / 掺假** | 你付 Opus / GPT 旗舰的钱，拿到的是不是同一个模型 | 用固定题目和模型指纹探针对照官方回答；只看「能回话」不够，要看推理深度、长上下文和工具调用是否一致 |
| **可用率** | 一段时间内请求成功的比例 | 伪 200（返回 200 但内容为空或报错）、流式中途断开、格式错误都应算失败；样本量太小的「100%」参考价值很低 |
| **价格倍率** | 站点报价相对官方价的折扣（如 0.15×） | 同一模型、同一币种下比较输入、输出、缓存读写单价；注意「1 倍汇率」与「真实美元计费」的差别；倍率低不等于可靠 |
| **退款政策** | 余额能否退、怎么退、要多久 | 页面写明「支持 / 有条件 / 需联系客服 / 未提供」的差别很大；没写清楚的，按不可退处理 |
| **小额试用** | 起充门槛和注册赠送额度 | 先用最低档或赠送额度跑一遍你自己的真实任务，确认扣费与日志一致后再加量 |

补充几条经验：

- **先定模型和客户端，再挑站。** Claude Code、Codex CLI、Cursor、Cline 对协议（Anthropic Messages / OpenAI Chat / Responses API）和流式细节要求不同，同一个站在不同客户端上表现可能完全不一样。
- **看分组，不只看站名。** 很多站一个模型挂多个分组（「满血」「特惠」「cheap」等），价格和质量按分组区分，评测记录也要对应到分组。
- **主用 + 备用。** 长期业务至少准备两家，配置好随时可切换。
- **看主体和联系方式。** 有无企业主体、能否开票、客服响应时间，决定了出问题时有没有人可找。

## 二、中转站充值风险提醒

> [!WARNING]
> **不要大额充值。** 中转站行业门槛低、生命周期短，跑路、降智、限流、改价都很常见。按「一周用量」充值，用完再充。

- **留意跑路信号：** 突然大幅打折、限时充值返利、客服失联、提现 / 退款通道关闭、官网域名频繁更换、群公告频繁「维护」。
- **1 折、0.05× 这类价格要多问一句：** 上游从哪来？可能来自共享账号、盗刷卡或逆向接口，随时可能被封。Folkbench 博客收录过一篇用户投稿讲这个问题：[大模型中转站的灰产问题](https://folkbench.com/blog/llm-api-relay-gray-industry-user-submission?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。
- **数据安全：** 你的 prompt 和代码会经过中转站服务器。涉及公司代码、客户数据时，优先选有企业主体、写明数据处理方式的站点，或者干脆走官方。
- **不要把 Key 贴到群里或 issue 里。** 报告问题时请打码。
- **「可用率 99%」看窗口和样本量。** 参考：[别再被 99% 可用率骗了：稳定性测试指南](https://folkbench.com/blog/ai-api-relay-stability-guide?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。

## 三、如何自己检测一个中转站（降智 / 掺假）

不想完全依赖任何榜单，可以自己按下面顺序测一遍：

1. **连通性和协议：** 用你实际的客户端（不是网页聊天）发起流式请求、工具调用和一次失败重试，看是否完整返回。
2. **模型身份：** 用固定题库对照官方回答，关注推理题、长上下文定位题、代码修改题；同一题多次采样看一致率。
3. **计费核对：** 跑完一个小任务后，对照控制台日志里的输入 / 输出 / 缓存 token 数和扣费，确认与报价一致。
4. **稳定性：** 在你真正使用的时段持续请求一段时间，记录成功率、首字延迟和 p95 延迟。

可以参考的 Folkbench 页面：

| 页面 | 内容 |
|---|---|
| [评测方法与证据](https://folkbench.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 事实类型、测量窗口、稳定性公式（Wilson 区间、延迟变异系数）和发布规则 |
| [实时检测：用你自己的 Key 检测接口](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 输入中转站地址和 Key，在线跑一次检测 |
| [降智检测方法说明](https://folkbench.com/blog/how-folkbench-detects-model-degradation?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 时事探针与模型指纹探针如何对照官方基线 |
| [开源 Folkbench Pelican Database](https://folkbench.com/blog/folkbench-pelican-database?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 开源模型真实性检测用鹈鹕图库（507 款模型，对齐 models.dev） |
| [模型真的「降智」了吗？](https://folkbench.com/blog/did-the-model-get-dumber?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 从一张翻车截图到一次对照实验 |
| [API 中转站可靠性检查](https://folkbench.com/blog/api-relay-reliability-checks?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 可靠性检查清单 |
| [写代码场景下的评测指南](https://folkbench.com/blog/ai-api-relay-software-engineering-evaluation-guide?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 编程场景怎么测 |
| [为什么 Benchmark 的结果正在失真](https://folkbench.com/blog/why-benchmark-results-are-distorting?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) · [Why Benchmark Results Are Distorting](https://folkbench.com/en/blog/why-benchmark-results-are-distorting?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 2026-12-01 新文（中英） |
| [中转站哪个好？按使用场景选型](https://folkbench.com/zhongzhuanzhan-na-ge-hao?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 日常对话 / 编码 / 持续业务三类场景 |
| [Claude 中转站测评](https://folkbench.com/claude-zhongzhuanzhan-ceping?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) · [GPT / Codex 中转站测评](https://folkbench.com/gpt-codex-zhongzhuanzhan-ceping?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 按模型看价格与可用率 |
| [可用率榜](https://folkbench.com/rankings?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) · [稳定性榜](https://folkbench.com/rankings/stability?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) · [会话成本榜](https://folkbench.com/rankings/cost?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) · [数据安全榜](https://folkbench.com/rankings/data-security?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 各类榜单 |

### 换线路后，工具调用和 JSON 怎么查

聊天能回，不等于编码客户端里的工具调用和结构化输出也能用。换中转站、换分组或换客户端之后，常见情况是：请求已经返回 200，但工具没有按协议回来、JSON 对不上约定结构，或当前客户端要求的协议没有走对。

建议用你实际在用的客户端测，不要只在网页聊天里试一遍：

1. **先确认协议。** Claude Code 使用 Anthropic Messages，Codex CLI 使用 OpenAI Responses，很多应用默认是 OpenAI Chat Completions。同一家中转站对这三种协议的支持可能不一样，换线路后先在原客户端发一次带工具的请求。
2. **把结果分开看。** 连得上、回复完整、工具调用按协议返回、JSON 按约定结构返回，要分开检查，不要把「能回话」当成全部通过。
3. **用自己的 Key 在检测页勾选对应项目。** Folkbench 的[实时检测页](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)可以在一次调用里检查连通性、回复是否完整、工具调用和 JSON 结构，也可以手动选择 OpenAI Chat Completions、OpenAI Responses 或 Anthropic Messages。报告只给自己看，不计入榜单，密钥不会留在报告里。
4. **对照原线路或官方接口。** 同一条工具调用或同一段结构化输出，分别打到原线路和新线路，看工具是否被调用、参数是否完整、JSON 是否能解析。只看某一侧的一次成功或失败，不够判断。

相关说明还可以看：[API 中转站可靠性检查](https://folkbench.com/blog/api-relay-reliability-checks?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)、[写代码场景下的评测指南](https://folkbench.com/blog/ai-api-relay-software-engineering-evaluation-guide?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。

### 缓存计费怎么核对

Claude Code、Codex 这类编程客户端每一轮都会重发大段相同的系统提示、文件内容和历史对话，缓存能不能命中、命中后怎么计价，往往比输入单价更影响实际花费。注意：上面列表里的「API 倍率」和测评页表格只是普通输入 / 输出报价，不能拿来推算缓存价（Folkbench [Claude 中转站测评](https://folkbench.com/claude-zhongzhuanzhan-ceping?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 的常见问题里也写明了这一点）。

1. **四个单价分开问。** 普通输入、输出、缓存命中（读取）、缓存写入，按你要用的分组逐项确认；站点没写的项按「未提供」处理，不要用倍率去推。
2. **看命中率，不只看折扣。** Folkbench 各站详情页的「缓存」一栏会列出缓存折扣、缓存命中单价、最近几轮热请求的实测命中次数，以及同行平均命中率。折扣写得再高，实测命中次数为 0 时，这个折扣对你的账单没有意义。
3. **用自己的客户端测一次命中。** 在几分钟内连续发两次前缀完全相同的长请求（例如同一份不含敏感内容的长文档 + 不同的短问题），看第二次是否出现缓存读取 token。Anthropic Messages 一般要在请求里标 `cache_control` 才会走缓存；OpenAI 协议多为自动前缀缓存，且有最小长度要求。具体以官方文档和站点说明为准。
4. **对照 usage 字段和扣费。** Anthropic Messages 看 `usage.cache_creation_input_tokens`（写入）和 `usage.cache_read_input_tokens`（读取）；OpenAI Chat Completions 看 `usage.prompt_tokens_details.cached_tokens`，Responses API 看 `usage.input_tokens_details.cached_tokens`。再按「缓存读取 token × 命中价 + 缓存写入 token × 写入价 + 未命中输入 × 输入价 + 输出 × 输出价」算一遍，和控制台扣费对不上，或返回里根本没有缓存字段，先问站点再加量。
5. **用自己的命中率估算成本。** Folkbench [会话成本榜](https://folkbench.com/rankings/cost?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 按每次编程会话 200 万输入、4 万输出 token 计算，不计缓存；各站详情页的「缓存加权的会话成本」可以拖动命中率重新计算（页面默认 80%，并注明编程 Agent 常见 70%–90%）。把第 3 步测出的命中率代进去，比直接看默认值更贴近你的账单。换线路或换分组后，重新测一次，不要沿用旧线路的命中率。

### 同一个 Key 接 Claude Code、Codex、Gemini CLI 怎么配

不少中转站一个 Key 同时提供 Anthropic Messages、OpenAI（Chat Completions / Responses）和 Gemini 接口，按请求路径区分。配错路径是「能聊天但工具调用失败」「401 / 404」最常见的原因，换站前先对一遍：

1. **先看站点文档里的协议与路径表。** 记下每个模型族走哪个协议、Base URL 要不要带 `/v1`。有些站 Claude 模型只走 Anthropic 接口、GPT 模型只走 OpenAI 接口，用错协议会直接报模型不存在。
2. **Claude Code：** 设置 `ANTHROPIC_BASE_URL` 为站点给的 Anthropic 地址（通常不带 `/v1`，客户端会自己拼 `/v1/messages`），Key 放在 `ANTHROPIC_AUTH_TOKEN` 或 `ANTHROPIC_API_KEY`。启动后跑一次会读写文件的小任务，确认工具调用能走通。
3. **Codex CLI：** 在 `~/.codex/config.toml` 里加一个自定义 `model_providers`，`base_url` 填站点的 OpenAI 地址（通常带 `/v1`），并按站点说明设置 `wire_api`；站点只支持 Responses 时填 `"responses"`。Key 用 `env_key` 指向的环境变量传入，不要写进配置文件。
4. **Gemini CLI：** 只在站点明确提供 Gemini 原生接口时使用，按站点文档设置 Base URL 与 Key；只提供 OpenAI 兼容接口的站点，Gemini CLI 一般接不上。
5. **多地域域名分开测。** 同一站点的全球 / 亚洲 / 北美等接入域名，延迟和可用率可能不同，按你实际所在网络各测一次再固定。
6. **换完跑一遍上面的工具调用和 JSON 检查**，再按「缓存计费怎么核对」看一次 usage 字段，三项都过了再加量。

不想手动改配置，可以用 [六、Folkbench Switch 桌面端](#六folkbench-switch-桌面端) 一键切换；手动配置时，以站点文档和各客户端官方文档为准。

### 列表位次为什么会一天内变动很大

Folkbench 列表页的近 24 小时窗口会滚动。某个站点从「暂无成功请求记录」变成有可用率，或延迟、覆盖模型数发生变化，位次就会跟着列表页一起变。本仓库只保存抓取当时的快照，最新顺序以 [中转站列表页](https://folkbench.com/stations?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 为准。排序遵循 Folkbench 站点规则，包含合作等级和运营加权，不是只按可用率从高到低排。



### Gemini 接口和 Gemini CLI 的协议差异

不少中转站同时提供 OpenAI 兼容接口和 Gemini 原生接口，两者不能混用。接 Gemini 模型前，先分清站点给的是哪一种：

1. **路径和鉴权不同。** Gemini 原生接口走 `generateContent` / `streamGenerateContent`，鉴权常见是 `x-goog-api-key` 或查询参数 `key=`。OpenAI 兼容接口走 `/v1/chat/completions` 或 Responses，鉴权是 `Authorization: Bearer`。把 Gemini CLI 指到只支持 OpenAI 兼容的 Base URL，通常会 404 或提示模型不存在。
2. **模型名不一定能互认。** 官方 Gemini 模型 ID 和站点在 OpenAI 兼容接口里起的别名可能不同。先对照站点文档里的模型表，不要把 Claude / GPT 的模型名填进 Gemini 路径。
3. **请求体字段不同。** 原生接口用 `contents` / `parts`，工具调用和思考内容的位置也和 Chat Completions 不一样；只把 OpenAI 格式的 `messages` 原样 POST 到 Gemini 路径，一般不会得到可用结果。
4. **Gemini CLI 只接原生接口。** 站点若只提供 OpenAI 兼容的 Gemini 模型，用 Gemini CLI 通常接不上，可改用支持该兼容接口的客户端，或等站点提供原生路径后再配。配好后用一次带工具调用的小任务检查，不要只看能否聊天。
5. **换线路后重新对一遍。** Base URL、Key 头、模型 ID 和工具调用都要按新站点文档再核对；上一站能用的配置，换站后经常不能直接复用。

以站点当前文档和 Gemini 官方接口说明为准。

### 怎么读列表里的「近 24 小时没有成功请求」

列表页会把暂时还没有近 24 小时成功请求记录的已入驻站，放在已有可用率的站点后面，这一栏常写成「近 24 小时没有成功请求」。它和「仅收录」不是一回事。

- **仅收录**：按页面说明只录入公开价格，列表上不给出可用率和延迟，表中会直接标「仅收录」。
- **已入驻但还没有近 24 小时成功请求**：站点已经入驻，只是当前 24 小时窗口里还没有统计到成功请求。可用率或首字延迟可能是「—」，少数情况下可用率是 0.0%。这次快照里，Helstare 可用率 81.3%、首字延迟 6.32 s，排在第 24；飞梁API 可用率 20.8%，排在第 26；open7x 可用率 0.0%、暂无首字延迟，排在第 27。

这次快照共 126 家：有近 24 小时可用率的 27 家，已入驻但还没有近 24 小时成功请求记录的 35 家，仅收录 64 家。窗口大约每 15 分钟滚动，过了这个窗口，后面这些已入驻站也可能出现可用率并进入前面的位次。本仓库只保存抓取当时的快照，充值前请点进详情页看当下数据，不要把快照里的「—」理解成站点已经下线。



## 四、中转站推荐列表与分站数据（来自 Folkbench）

数据来源：[Folkbench 中转站列表](https://folkbench.com/stations?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，抓取于 **2026-12-05 10:45（北京时间）**。页面当前列出 127 家：已入驻 63 家、仅收录 64 家。已入驻站给出近 24 小时可用率、首字延迟和倍率；仅收录站在表中标注「仅收录」，按页面说明只录入公开价格，不给出可用率和延迟。可用率与延迟为近 24 小时窗口，页面每 15 分钟更新，下表只是当天的快照，最新数据请点进各站详情页。排序遵循 Folkbench 站点规则，包含合作等级和运营加权。名单与顺序与列表页一致。

| # | 中转站 | 覆盖模型 | 近 24h 平均可用率 | 首字延迟中位数 | API 倍率 | 数据安全等级 |
|---|---|---|---|---|---|---|
| 1 | [Modelflare](https://folkbench.com/services/modelflare?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 44 | 98.1% | 1.31 s | 0.25× | 4 级 |
| 2 | [CheapAI](https://folkbench.com/services/cheapai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 50 | 95.8% | 6.15 s | 0.066× | 3 级 |
| 3 | [Zashmodel](https://folkbench.com/services/zashmodel?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 36 | 79.9% | 11.64 s | 0.045× | 3 级 |
| 4 | [智流 FluxLane](https://folkbench.com/services/fluxlane?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 47 | 96.7% | 5.38 s | 0.12× | 2 级 |
| 5 | [aicode](https://folkbench.com/services/aicode?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 2 | 100.0% | 3.56 s | 0.052× | 0 级 |
| 6 | [FuelApi](https://folkbench.com/services/fuelapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 14 | 100.0% | 2.21 s | 0.13× | 0 级 |
| 7 | [Grooroute](https://folkbench.com/services/grooroute?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 18 | 100.0% | 3.90 s | 0.30× | 0 级 |
| 8 | [哈吉米 API](https://folkbench.com/services/hajimi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 32 | 100.0% | 5.53 s | 0.10× | 0 级 |
| 9 | [Tokex](https://folkbench.com/services/tokex?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 9 | 100.0% | 3.77 s | — | 0 级 |
| 10 | [ZNB.ai](https://folkbench.com/services/znb-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 28 | 100.0% | 2.17 s | 0.074× | 0 级 |
| 11 | [Sidrune AI](https://folkbench.com/services/sidrune-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 49 | 99.6% | 1.88 s | 0.18× | 0 级 |
| 12 | [WoofAPI](https://folkbench.com/services/woof-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 38 | 98.9% | 4.07 s | 0.067× | 0 级 |
| 13 | [API 快连](https://folkbench.com/services/apikl-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 47 | 98.6% | 1.99 s | 0.15× | 0 级 |
| 14 | [破晓](https://folkbench.com/services/poxiao?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 27 | 98.3% | 7.94 s | 0.034× | 0 级 |
| 15 | [Apiporter](https://folkbench.com/services/apiporter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 10 | 97.9% | 2.46 s | 0.25× | 0 级 |
| 16 | [Fantasy](https://folkbench.com/services/fantasy?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 8 | 97.9% | 4.38 s | 0.29× | 0 级 |
| 17 | [Helstare](https://folkbench.com/services/helstare?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 43 | 97.9% | 8.15 s | 0.88× | 0 级 |
| 18 | [A6api](https://folkbench.com/services/a6api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 72 | 95.8% | 4.60 s | 0.099× | 0 级 |
| 19 | [CheapRouter](https://folkbench.com/services/cheaprouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 29 | 95.2% | 9.55 s | 0.078× | 0 级 |
| 20 | [MiloRouter](https://folkbench.com/services/milorouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 19 | 93.8% | 15.62 s | 0.050× | 0 级 |
| 21 | [sky小站](https://folkbench.com/services/sky?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 4 | 93.8% | 2.23 s | 0.010× | 0 级 |
| 22 | [序点算力](https://folkbench.com/services/xudiansuanli?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 28 | 93.8% | 3.53 s | 0.045× | 0 级 |
| 23 | [IKunCode](https://folkbench.com/services/ikuncode?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 36 | 93.6% | 11.35 s | 0.15× | 0 级 |
| 24 | [无限星河AI（Infistar）](https://folkbench.com/services/infistar?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 62 | 89.6% | 4.57 s | 0.45× | 0 级 |
| 25 | [灵渠AI网关](https://folkbench.com/services/lingqu?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 26 | 84.6% | 1.39 s | 0.20× | 0 级 |
| 26 | [Cloudbridge](https://folkbench.com/services/cloudbridge?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 11 | 39.6% | 3.23 s | 0.23× | 0 级 |
| 27 | [open7x](https://folkbench.com/services/open7x?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 4 | 4.2% | 1.38 s | 0.30× | 0 级 |
| 28 | [飞梁API](https://folkbench.com/services/tokenlynk?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 36 | 0.0% | — | 0.058× | 0 级 |
| 29 | [久连 9Link](https://folkbench.com/services/9link?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 6 | — | — | 0.089× | 0 级 |
| 30 | [aicentos](https://folkbench.com/services/aicentos?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 41 | — | — | 0.13× | 0 级 |
| 31 | [AIGROW](https://folkbench.com/services/aigrow?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 3 | — | — | 0.50× | 0 级 |
| 32 | [api.foo](https://folkbench.com/services/api-foo?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 38 | — | — | 0.12× | 0 级 |
| 33 | [超稳API / Stable API](https://folkbench.com/services/apiniuma?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 63 | — | — | 0.18× | 0 级 |
| 34 | [aruhub API](https://folkbench.com/services/aruhub?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 38 | — | — | 0.19× | 0 级 |
| 35 | [Buytoken](https://folkbench.com/services/buytoken?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 25 | — | — | 0.14× | 0 级 |
| 36 | [CDNAI](https://folkbench.com/services/cdnai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 54 | — | — | 0.71× | 0 级 |
| 37 | [传奇AI工厂](https://folkbench.com/services/chuanqi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 23 | — | — | 0.037× | 0 级 |
| 38 | [COFFEE API](https://folkbench.com/services/coffee-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 17 | — | — | 0.18× | 0 级 |
| 39 | [DaiApi（D-AI）](https://folkbench.com/services/daiapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 31 | — | — | 2.39× | 0 级 |
| 40 | [DeepSider API](https://folkbench.com/services/deepsiderapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 50 | — | — | 0.49× | 0 级 |
| 41 | [FlyRouter](https://folkbench.com/services/flyrouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 33 | — | — | 0.26× | 0 级 |
| 42 | [Get-E API](https://folkbench.com/services/get-e-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 4 | — | — | 0.067× | 0 级 |
| 43 | [GetVibe](https://folkbench.com/services/getvibe?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 34 | — | — | 0.26× | 0 级 |
| 44 | [GQuick AI](https://folkbench.com/services/gquick-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 11 | — | — | 0.11× | 0 级 |
| 45 | [HardysAPI](https://folkbench.com/services/hardysapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 72 | — | — | 0.24× | 0 级 |
| 46 | [无限API](https://folkbench.com/services/infai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 54 | — | — | 0.79× | 0 级 |
| 47 | [金石API](https://folkbench.com/services/jinshi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 30 | — | — | 0.15× | 0 级 |
| 48 | [LinkAGI](https://folkbench.com/services/linkagi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 23 | — | — | 0.20× | 0 级 |
| 49 | [LinsuAI](https://folkbench.com/services/linsuai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 35 | — | — | 0.15× | 0 级 |
| 50 | [简渡API](https://folkbench.com/services/merchant-cd814303-0b7?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | — | — | — | — | 0 级 |
| 51 | [ModelPod](https://folkbench.com/services/modelpod?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 27 | — | — | 0.26× | 0 级 |
| 52 | [钠 API](https://folkbench.com/services/naapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 35 | — | — | 16.02× | 0 级 |
| 53 | [NexoToken](https://folkbench.com/services/nexotoken?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 43 | — | — | 0.21× | 0 级 |
| 54 | [千流 API](https://folkbench.com/services/plusapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 6 | — | — | 0.39× | 0 级 |
| 55 | [兽浮云中转站](https://folkbench.com/services/shoufuyun?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 2 | — | — | — | 0 级 |
| 56 | [SU8 Codes](https://folkbench.com/services/su8-codes?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | — | — | — | — | 0 级 |
| 57 | [TokenMilo](https://folkbench.com/services/tokenmilo?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 15 | — | — | 0.22× | 0 级 |
| 58 | [万钥 Wanyra API](https://folkbench.com/services/wanyra?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 8 | — | — | 0.44× | 0 级 |
| 59 | [悟空API](https://folkbench.com/services/wukong?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 36 | — | — | 0.11× | 0 级 |
| 60 | [XINGYI API](https://folkbench.com/services/xingyi-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | — | — | — | — | 0 级 |
| 61 | [xxapi](https://folkbench.com/services/xxapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 17 | — | — | 0.24× | 0 级 |
| 62 | [yukinahub](https://folkbench.com/services/yukinahub?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 34 | — | — | 0.038× | 0 级 |
| 63 | [云兔 (YuntuToken)](https://folkbench.com/services/yuntuflow?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 13 | — | — | 0.15× | 0 级 |
| 64 | [147AI](https://folkbench.com/services/147ai-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 65 | [4SAPI](https://folkbench.com/services/4sapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 66 | [GGAPI](https://folkbench.com/services/521cgg-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 67 | [元初AI](https://folkbench.com/services/ai-yuanc-icu?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 68 | [iKunAPI](https://folkbench.com/services/aikun-uk?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 69 | [Moniker](https://folkbench.com/services/aimoniker-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 70 | [智惠API](https://folkbench.com/services/api2cn-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 71 | [Nexora](https://folkbench.com/services/asia-6901-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 72 | [北洛API](https://folkbench.com/services/beiluoxi-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 73 | [ccgo](https://folkbench.com/services/ccgoai-club?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 74 | [词易](https://folkbench.com/services/chiyicn-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 75 | [CodeKey](https://folkbench.com/services/codekey-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 76 | [柯南api](https://folkbench.com/services/conanrelay-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 77 | [CrazyRouter](https://folkbench.com/services/crazyrouter-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 78 | [DragToken](https://folkbench.com/services/dragtokens-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 79 | [GGUUAI](https://folkbench.com/services/gguuai-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 80 | [天才程序员](https://folkbench.com/services/gptapis-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 81 | [河图](https://folkbench.com/services/hetune-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 82 | [HHAPI](https://folkbench.com/services/hhapi-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 83 | [银河算力实验室](https://folkbench.com/services/inai-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 84 | [吉吉不降智AI](https://folkbench.com/services/jiji-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 85 | [JiuJiu API](https://folkbench.com/services/jiujiuapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 86 | [老张API](https://folkbench.com/services/laozhang-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 87 | [灵算](https://folkbench.com/services/lingsuan-si?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 88 | [灵途](https://folkbench.com/services/lingtuapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 89 | [灵珑AI](https://folkbench.com/services/linlongs-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 90 | [Logits Token](https://folkbench.com/services/logitstoken-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 91 | [Mirgo](https://folkbench.com/services/mirgo-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 92 | [ModCon](https://folkbench.com/services/modcon-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 93 | [Moe Api](https://folkbench.com/services/moeapi-cloud?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 94 | [MuMuMix](https://folkbench.com/services/mumumix-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 95 | [迈威AI](https://folkbench.com/services/mxwell-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 96 | [MX-AI](https://folkbench.com/services/mxzzz-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 97 | [猫云API](https://folkbench.com/services/nekocloud-vip?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 98 | [探索AI](https://folkbench.com/services/nexfaro-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 99 | [niccom](https://folkbench.com/services/niccom-com-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 100 | [noonoo](https://folkbench.com/services/noonoo-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 101 | [onepay](https://folkbench.com/services/onepayapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 102 | [橙子AI](https://folkbench.com/services/orange30-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 103 | [PackyCode](https://folkbench.com/services/packyapi-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 104 | [relaycore](https://folkbench.com/services/relaycore-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 105 | [SevnX](https://folkbench.com/services/sevnx-lol?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 106 | [SpiderMan-API](https://folkbench.com/services/spiderman-api-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 107 | [StarAiLink](https://folkbench.com/services/starlinkaisite-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 108 | [速蹬](https://folkbench.com/services/sudeng-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 109 | [sudocode.us](https://folkbench.com/services/sudocode-us?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 110 | [SvenX](https://folkbench.com/services/svenx-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 111 | [syhoho API](https://folkbench.com/services/syhoho-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 112 | [Token 88](https://folkbench.com/services/t8api-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 113 | [tongbatokens](https://folkbench.com/services/tbtk-asia?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 114 | [TokenForAgent](https://folkbench.com/services/tkfora-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 115 | [词元玩家](https://folkbench.com/services/tokenplayer-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 116 | [Toknex](https://folkbench.com/services/toknex-me?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 117 | [ToolCode](https://folkbench.com/services/toolcode-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 118 | [天枢云阙中转站](https://folkbench.com/services/tsyqapi-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 119 | [UUAPI](https://folkbench.com/services/uuapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 120 | [V3 API](https://folkbench.com/services/v3-cm?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 121 | [VelaMost](https://folkbench.com/services/velamost-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 122 | [悟空API](https://folkbench.com/services/wkapi-pro?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 123 | [xcode.best](https://folkbench.com/services/xcode-best?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 124 | [远桥云 API](https://folkbench.com/services/yuanqiaoyun-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 125 | [云梦](https://folkbench.com/services/yunmeng-sale?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 126 | [云雾API](https://folkbench.com/services/yunwu-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |
| 127 | [云舟AI](https://folkbench.com/services/yunzhouapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) | 仅收录 | — | — | — | — |

### 分站资料卡

> 以下字段摘自各站在 Folkbench 详情页上展示的「服务信息」，多为站长提交或页面观察，标注「未核实 / 未提供」的项请自行向站点确认。没有列出的字段表示页面暂未展示。

#### 1. Modelflare

- Folkbench 详情页：<https://folkbench.com/services/modelflare?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 44，近 24 小时平均可用率 98.1%，首字延迟中位数 1.31 s，API 倍率 0.25×，数据安全 4 级
- 服务信息：充值门槛：5 USD；注册赠送：US$0.25；客服响应：随时；支付方式：支付宝、微信支付、银行卡、USDT、PayPal；国内发票：支持；退款：支持
- 页面列出的优点：持续运营，主体明确：已运营半年以上，由美国有限责任公司 Havenbyte LLC 运营。
- 页面列出的不足：特惠分组有充值门槛：GPT、Claude 特惠分组分别需要单笔充值 US$20、US$50 才能解锁。

#### 2. CheapAI

- Folkbench 详情页：<https://folkbench.com/services/cheapai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 50，近 24 小时平均可用率 95.8%，首字延迟中位数 6.15 s，API 倍率 0.066×，数据安全 3 级
- 服务信息：充值门槛：20 USD；注册赠送：无；客服响应：工作日 4 小时内；支付方式：支付宝、微信支付、银行卡、其他；国内发票：支持；退款：有条件
- 页面列出的优点：价格极低，主打源头中转：官方宣传 0.08 倍费率、1 倍汇率，定位“GPT 源头中转，不限并发”。
- 页面列出的不足：长上下文场景的可靠性需要加强

#### 3. Zashmodel

- Folkbench 详情页：<https://folkbench.com/services/zashmodel?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 36，近 24 小时平均可用率 79.9%，首字延迟中位数 11.64 s，API 倍率 0.045×，数据安全 3 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：微信支付、银行卡、PayPal、其他；国内发票：未核实；退款：未核实

#### 4. 智流 FluxLane

- Folkbench 详情页：<https://folkbench.com/services/fluxlane?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 47，近 24 小时平均可用率 96.7%，首字延迟中位数 5.38 s，API 倍率 0.12×，数据安全 2 级
- 服务信息：充值门槛：10 CNY；注册赠送：注册赠送2美元；客服响应：工作日30分钟内；支付方式：支付宝、微信支付；国内发票：支持；退款：支持

#### 5. aicode

- Folkbench 详情页：<https://folkbench.com/services/aicode?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 2，近 24 小时平均可用率 100.0%，首字延迟中位数 3.56 s，API 倍率 0.052×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：微信支付、支付宝；国内发票：未核实；退款：未核实

#### 6. FuelApi

- Folkbench 详情页：<https://folkbench.com/services/fuelapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 14，近 24 小时平均可用率 100.0%，首字延迟中位数 2.21 s，API 倍率 0.13×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：未提供；客服响应：基本1小时内；支付方式：支付宝、USDT；国内发票：有条件；退款：需联系客服

#### 7. Grooroute

- Folkbench 详情页：<https://folkbench.com/services/grooroute?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 18，近 24 小时平均可用率 100.0%，首字延迟中位数 3.90 s，API 倍率 0.30×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付、银行卡、USDT；国内发票：未核实；退款：未核实

#### 8. 哈吉米 API

- Folkbench 详情页：<https://folkbench.com/services/hajimi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 32，近 24 小时平均可用率 100.0%，首字延迟中位数 5.53 s，API 倍率 0.10×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝；国内发票：未核实；退款：未核实

#### 9. Tokex

- Folkbench 详情页：<https://folkbench.com/services/tokex?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 9，近 24 小时平均可用率 100.0%，首字延迟中位数 3.77 s，API 倍率 —，数据安全 0 级
- 服务信息：充值门槛：$5；注册赠送：$0.01；客服响应：工作日24h内；支付方式：银行卡、微信支付、支付宝、其他；国内发票：未核实；退款：需联系客服

#### 10. ZNB.ai

- Folkbench 详情页：<https://folkbench.com/services/znb-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 28，近 24 小时平均可用率 100.0%，首字延迟中位数 2.17 s，API 倍率 0.074×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：未提供；国内发票：未提供；退款：未提供

#### 11. Sidrune AI

- Folkbench 详情页：<https://folkbench.com/services/sidrune-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 49，近 24 小时平均可用率 99.6%，首字延迟中位数 1.88 s，API 倍率 0.18×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0；客服响应：未提供；支付方式：支付宝、微信支付、USDT；国内发票：支持；退款：支持

#### 12. WoofAPI

- Folkbench 详情页：<https://folkbench.com/services/woof-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 38，近 24 小时平均可用率 98.9%，首字延迟中位数 4.07 s，API 倍率 0.067×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：¥1；客服响应：工作日1小时内；支付方式：支付宝、USDT；国内发票：支持；退款：支持

#### 13. API 快连

- Folkbench 详情页：<https://folkbench.com/services/apikl-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 47，近 24 小时平均可用率 98.6%，首字延迟中位数 1.99 s，API 倍率 0.15×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付、银行卡、USDT；国内发票：未核实；退款：有条件

#### 14. 破晓

- Folkbench 详情页：<https://folkbench.com/services/poxiao?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 27，近 24 小时平均可用率 98.3%，首字延迟中位数 7.94 s，API 倍率 0.034×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：支持；退款：支持

#### 15. Apiporter

- Folkbench 详情页：<https://folkbench.com/services/apiporter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 10，近 24 小时平均可用率 97.9%，首字延迟中位数 2.46 s，API 倍率 0.25×，数据安全 0 级
- 服务信息：充值门槛：¥5；注册赠送：¥0.4；客服响应：工作日内1小时；支付方式：支付宝、其他；国内发票：支持；退款：需联系客服
- 页面列出的优点：起充较低，并且支持任意金额可开票
- 页面列出的不足：增强claude模型的稳定性，减少443出现

#### 16. Fantasy

- Folkbench 详情页：<https://folkbench.com/services/fantasy?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 8，近 24 小时平均可用率 97.9%，首字延迟中位数 4.38 s，API 倍率 0.29×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0；客服响应：工作日；支付方式：其他；国内发票：不支持；退款：需联系客服

#### 17. Helstare

- Folkbench 详情页：<https://folkbench.com/services/helstare?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 43，近 24 小时平均可用率 97.9%，首字延迟中位数 8.15 s，API 倍率 0.88×，数据安全 0 级
- 服务信息：充值门槛：¥1.00；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付、银行卡；国内发票：未核实；退款：未核实

#### 18. A6api

- Folkbench 详情页：<https://folkbench.com/services/a6api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 72，近 24 小时平均可用率 95.8%，首字延迟中位数 4.60 s，API 倍率 0.099×，数据安全 0 级
- 服务信息：充值门槛：¥13.4；注册赠送：¥0.7；客服响应：无；支付方式：支付宝、微信支付、银行卡、USDT、其他；国内发票：支持；退款：需联系客服

#### 19. CheapRouter

- Folkbench 详情页：<https://folkbench.com/services/cheaprouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 29，近 24 小时平均可用率 95.2%，首字延迟中位数 9.55 s，API 倍率 0.078×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：工作日4小时内；支付方式：支付宝、微信支付、银行卡、USDT、其他；国内发票：支持；退款：有条件

#### 20. MiloRouter

- Folkbench 详情页：<https://folkbench.com/services/milorouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 19，近 24 小时平均可用率 93.8%，首字延迟中位数 15.62 s，API 倍率 0.050×，数据安全 0 级
- 服务信息：充值门槛：¥6.75；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 21. sky小站

- Folkbench 详情页：<https://folkbench.com/services/sky?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 4，近 24 小时平均可用率 93.8%，首字延迟中位数 2.23 s，API 倍率 0.010×，数据安全 0 级
- 服务信息：充值门槛：¥0.5；注册赠送：¥0；客服响应：未提供；支付方式：支付宝；国内发票：不适用；退款：需联系客服

#### 22. 序点算力

- Folkbench 详情页：<https://folkbench.com/services/xudiansuanli?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 28，近 24 小时平均可用率 93.8%，首字延迟中位数 3.53 s，API 倍率 0.045×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：无；支付方式：微信支付；国内发票：支持；退款：不支持

#### 23. IKunCode

- Folkbench 详情页：<https://folkbench.com/services/ikuncode?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 36，近 24 小时平均可用率 93.6%，首字延迟中位数 11.35 s，API 倍率 0.15×，数据安全 0 级
- 服务信息：充值门槛：5 CNY；注册赠送：0；客服响应：开票请提前联系客服；支付方式：支付宝、微信支付；国内发票：支持；退款：支持
- 页面列出的优点：有完善的售后群，客服响应快
- 页面列出的不足：扩展更多的定价分组

#### 24. 无限星河AI（Infistar）

- Folkbench 详情页：<https://folkbench.com/services/infistar?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 62，近 24 小时平均可用率 89.6%，首字延迟中位数 4.57 s，API 倍率 0.45×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 25. 灵渠AI网关

- Folkbench 详情页：<https://folkbench.com/services/lingqu?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 26，近 24 小时平均可用率 84.6%，首字延迟中位数 1.39 s，API 倍率 0.20×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：$3；客服响应：工作日洛杉矶时间；支付方式：支付宝、USDT；国内发票：未核实；退款：支持

#### 26. Cloudbridge

- Folkbench 详情页：<https://folkbench.com/services/cloudbridge?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 11，近 24 小时平均可用率 39.6%，首字延迟中位数 3.23 s，API 倍率 0.23×，数据安全 0 级
- 服务信息：充值门槛：1 USD；注册赠送：0.2美元；客服响应：工作日1小时内；支付方式：支付宝、微信支付、银行卡、PayPal、其他；国内发票：不支持；退款：需联系客服
- 页面列出的优点：在智谱、DeepSeek 等国产模型上具备价格优势
- 页面列出的不足：提高模型可用率和响应速度

#### 27. open7x

- Folkbench 详情页：<https://folkbench.com/services/open7x?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 4，近 24 小时平均可用率 4.2%，首字延迟中位数 1.38 s，API 倍率 0.30×，数据安全 0 级
- 服务信息：充值门槛：$10；注册赠送：未提供；客服响应：未提供；支付方式：支付宝；国内发票：不支持；退款：支持

#### 28. 飞梁API

- Folkbench 详情页：<https://folkbench.com/services/tokenlynk?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 36，近 24 小时平均可用率 0.0%，首字延迟中位数 —，API 倍率 0.058×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：¥1；客服响应：8:00-23:30；支付方式：支付宝、微信支付；国内发票：不支持；退款：有条件

#### 29. 久连 9Link

- Folkbench 详情页：<https://folkbench.com/services/9link?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 6，近 24 小时暂无成功请求记录，API 倍率 0.089×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：微信支付、支付宝；国内发票：支持；退款：支持

#### 30. aicentos

- Folkbench 详情页：<https://folkbench.com/services/aicentos?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 41，近 24 小时暂无成功请求记录，API 倍率 0.13×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：¥1；客服响应：未提供；支付方式：支付宝、微信支付、其他；国内发票：支持；退款：支持

#### 31. AIGROW

- Folkbench 详情页：<https://folkbench.com/services/aigrow?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 3，近 24 小时暂无成功请求记录，API 倍率 0.50×，数据安全 0 级
- 服务信息：充值门槛：$10；注册赠送：未提供；客服响应：未提供；支付方式：银行卡、USDT；国内发票：不支持；退款：有条件

#### 32. api.foo

- Folkbench 详情页：<https://folkbench.com/services/api-foo?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 38，近 24 小时暂无成功请求记录，API 倍率 0.12×，数据安全 0 级
- 服务信息：充值门槛：¥5；注册赠送：¥0；客服响应：未提供；支付方式：支付宝、微信支付、银行卡、USDT；国内发票：不支持；退款：需联系客服

#### 33. 超稳API / Stable API

- Folkbench 详情页：<https://folkbench.com/services/apiniuma?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 63，近 24 小时暂无成功请求记录，API 倍率 0.18×，数据安全 0 级
- 服务信息：充值门槛：$1；注册赠送：未提供；客服响应：新加坡时间周一至周五 10:00-17:30（以官网公示客服时间为准）；支付方式：支付宝、微信支付、其他；国内发票：未核实；退款：未核实

#### 34. aruhub API

- Folkbench 详情页：<https://folkbench.com/services/aruhub?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 38，近 24 小时暂无成功请求记录，API 倍率 0.19×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：其他；国内发票：未核实；退款：未核实

#### 35. Buytoken

- Folkbench 详情页：<https://folkbench.com/services/buytoken?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 25，近 24 小时暂无成功请求记录，API 倍率 0.14×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：无；支付方式：支付宝、微信支付、银行卡；国内发票：支持；退款：支持

#### 36. CDNAI

- Folkbench 详情页：<https://folkbench.com/services/cdnai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 54，近 24 小时暂无成功请求记录，API 倍率 0.71×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：有条件；退款：未核实

#### 37. 传奇AI工厂

- Folkbench 详情页：<https://folkbench.com/services/chuanqi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 23，近 24 小时暂无成功请求记录，API 倍率 0.037×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：¥0；客服响应：每天8小时；支付方式：微信支付、支付宝、USDT；国内发票：支持；退款：支持

#### 38. COFFEE API

- Folkbench 详情页：<https://folkbench.com/services/coffee-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 17，近 24 小时暂无成功请求记录，API 倍率 0.18×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：微信支付、支付宝；国内发票：未核实；退款：未核实

#### 39. DaiApi（D-AI）

- Folkbench 详情页：<https://folkbench.com/services/daiapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 31，近 24 小时暂无成功请求记录，API 倍率 2.39×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：¥0.1；客服响应：工作日 24 小时内；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 40. DeepSider API

- Folkbench 详情页：<https://folkbench.com/services/deepsiderapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 50，近 24 小时暂无成功请求记录，API 倍率 0.49×，数据安全 0 级
- 服务信息：充值门槛：¥5；注册赠送：未提供；客服响应：工作日5小时内；支付方式：银行卡、支付宝、其他；国内发票：未核实；退款：未核实

#### 41. FlyRouter

- Folkbench 详情页：<https://folkbench.com/services/flyrouter?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 33，近 24 小时暂无成功请求记录，API 倍率 0.26×，数据安全 0 级
- 服务信息：充值门槛：$1；注册赠送：$1；客服响应：半小时内；支付方式：银行卡、微信支付、支付宝；国内发票：有条件；退款：有条件

#### 42. Get-E API

- Folkbench 详情页：<https://folkbench.com/services/get-e-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 4，近 24 小时暂无成功请求记录，API 倍率 0.067×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0.2；客服响应：未提供；支付方式：支付宝；国内发票：不支持；退款：需联系客服

#### 43. GetVibe

- Folkbench 详情页：<https://folkbench.com/services/getvibe?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 34，近 24 小时暂无成功请求记录，API 倍率 0.26×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：银行卡、USDT；国内发票：未核实；退款：未核实

#### 44. GQuick AI

- Folkbench 详情页：<https://folkbench.com/services/gquick-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 11，近 24 小时暂无成功请求记录，API 倍率 0.11×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0；客服响应：1小时内；支付方式：微信支付、支付宝、其他；国内发票：未核实；退款：未核实

#### 45. HardysAPI

- Folkbench 详情页：<https://folkbench.com/services/hardysapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 72，近 24 小时暂无成功请求记录，API 倍率 0.24×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0.1；客服响应：8小时内；支付方式：微信支付、支付宝、USDT、其他；国内发票：不适用；退款：不支持

#### 46. 无限API

- Folkbench 详情页：<https://folkbench.com/services/infai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 54，近 24 小时暂无成功请求记录，API 倍率 0.79×，数据安全 0 级
- 服务信息：充值门槛：$1；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付、USDT、银行卡、其他；国内发票：有条件；退款：支持

#### 47. 金石API

- Folkbench 详情页：<https://folkbench.com/services/jinshi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 30，近 24 小时暂无成功请求记录，API 倍率 0.15×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：有条件；退款：未核实

#### 48. LinkAGI

- Folkbench 详情页：<https://folkbench.com/services/linkagi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 23，近 24 小时暂无成功请求记录，API 倍率 0.20×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：¥0；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 49. LinsuAI

- Folkbench 详情页：<https://folkbench.com/services/linsuai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 35，近 24 小时暂无成功请求记录，API 倍率 0.15×，数据安全 0 级
- 服务信息：充值门槛：¥5；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：支持；退款：支持

#### 50. 简渡API

- Folkbench 详情页：<https://folkbench.com/services/merchant-cd814303-0b7?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 —，近 24 小时暂无成功请求记录，API 倍率 —，数据安全 0 级

#### 51. ModelPod

- Folkbench 详情页：<https://folkbench.com/services/modelpod?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 27，近 24 小时暂无成功请求记录，API 倍率 0.26×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：¥0；客服响应：未提供；支付方式：支付宝、微信支付、银行卡；国内发票：有条件；退款：未核实

#### 52. 钠 API

- Folkbench 详情页：<https://folkbench.com/services/naapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 35，近 24 小时暂无成功请求记录，API 倍率 16.02×，数据安全 0 级
- 服务信息：充值门槛：¥2；注册赠送：¥0；客服响应：工作日上班时间2小时内 晚上睡觉可能不在；支付方式：微信支付、支付宝、USDT；国内发票：有条件；退款：支持

#### 53. NexoToken

- Folkbench 详情页：<https://folkbench.com/services/nexotoken?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 43，近 24 小时暂无成功请求记录，API 倍率 0.21×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：支持；退款：需联系客服

#### 54. 千流 API

- Folkbench 详情页：<https://folkbench.com/services/plusapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 6，近 24 小时暂无成功请求记录，API 倍率 0.39×，数据安全 0 级
- 服务信息：充值门槛：$1；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 55. 兽浮云中转站

- Folkbench 详情页：<https://folkbench.com/services/shoufuyun?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 2，近 24 小时暂无成功请求记录，API 倍率 —，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：全天；支付方式：微信支付、支付宝；国内发票：不适用；退款：支持

#### 56. SU8 Codes

- Folkbench 详情页：<https://folkbench.com/services/su8-codes?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 —，近 24 小时暂无成功请求记录，API 倍率 —，数据安全 0 级

#### 57. TokenMilo

- Folkbench 详情页：<https://folkbench.com/services/tokenmilo?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 15，近 24 小时暂无成功请求记录，API 倍率 0.22×，数据安全 0 级
- 服务信息：充值门槛：¥50；注册赠送：未提供；客服响应：北京时间 9:00–22:00 在线；支付方式：微信支付；国内发票：不支持；退款：有条件

#### 58. 万钥 Wanyra API

- Folkbench 详情页：<https://folkbench.com/services/wanyra?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 8，近 24 小时暂无成功请求记录，API 倍率 0.44×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付、PayPal；国内发票：未核实；退款：未核实

#### 59. 悟空API

- Folkbench 详情页：<https://folkbench.com/services/wukong?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 36，近 24 小时暂无成功请求记录，API 倍率 0.11×，数据安全 0 级
- 服务信息：充值门槛：¥1；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：支持；退款：支持

#### 60. XINGYI API

- Folkbench 详情页：<https://folkbench.com/services/xingyi-api?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 —，近 24 小时暂无成功请求记录，API 倍率 —，数据安全 0 级

#### 61. xxapi

- Folkbench 详情页：<https://folkbench.com/services/xxapi?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 17，近 24 小时暂无成功请求记录，API 倍率 0.24×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：未核实；退款：未核实

#### 62. yukinahub

- Folkbench 详情页：<https://folkbench.com/services/yukinahub?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 34，近 24 小时暂无成功请求记录，API 倍率 0.038×，数据安全 0 级
- 服务信息：充值门槛：¥10；注册赠送：未提供；客服响应：无；支付方式：支付宝、微信支付、USDT；国内发票：未核实；退款：未核实

#### 63. 云兔 (YuntuToken)

- Folkbench 详情页：<https://folkbench.com/services/yuntuflow?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页数据：覆盖模型 13，近 24 小时暂无成功请求记录，API 倍率 0.15×，数据安全 0 级
- 服务信息：充值门槛：未提供；注册赠送：未提供；客服响应：未提供；支付方式：支付宝、微信支付；国内发票：支持；退款：不支持

#### 64. 147AI

- Folkbench 详情页：<https://folkbench.com/services/147ai-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 65. 4SAPI

- Folkbench 详情页：<https://folkbench.com/services/4sapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 66. GGAPI

- Folkbench 详情页：<https://folkbench.com/services/521cgg-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 67. 元初AI

- Folkbench 详情页：<https://folkbench.com/services/ai-yuanc-icu?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 68. iKunAPI

- Folkbench 详情页：<https://folkbench.com/services/aikun-uk?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 69. Moniker

- Folkbench 详情页：<https://folkbench.com/services/aimoniker-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 70. 智惠API

- Folkbench 详情页：<https://folkbench.com/services/api2cn-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 71. Nexora

- Folkbench 详情页：<https://folkbench.com/services/asia-6901-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 72. 北洛API

- Folkbench 详情页：<https://folkbench.com/services/beiluoxi-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 73. ccgo

- Folkbench 详情页：<https://folkbench.com/services/ccgoai-club?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 74. 词易

- Folkbench 详情页：<https://folkbench.com/services/chiyicn-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 75. CodeKey

- Folkbench 详情页：<https://folkbench.com/services/codekey-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 76. 柯南api

- Folkbench 详情页：<https://folkbench.com/services/conanrelay-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 77. CrazyRouter

- Folkbench 详情页：<https://folkbench.com/services/crazyrouter-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 78. DragToken

- Folkbench 详情页：<https://folkbench.com/services/dragtokens-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 79. GGUUAI

- Folkbench 详情页：<https://folkbench.com/services/gguuai-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 80. 天才程序员

- Folkbench 详情页：<https://folkbench.com/services/gptapis-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 81. 河图

- Folkbench 详情页：<https://folkbench.com/services/hetune-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 82. HHAPI

- Folkbench 详情页：<https://folkbench.com/services/hhapi-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 83. 银河算力实验室

- Folkbench 详情页：<https://folkbench.com/services/inai-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 84. 吉吉不降智AI

- Folkbench 详情页：<https://folkbench.com/services/jiji-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 85. JiuJiu API

- Folkbench 详情页：<https://folkbench.com/services/jiujiuapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 86. 老张API

- Folkbench 详情页：<https://folkbench.com/services/laozhang-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 87. 灵算

- Folkbench 详情页：<https://folkbench.com/services/lingsuan-si?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 88. 灵途

- Folkbench 详情页：<https://folkbench.com/services/lingtuapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 89. 灵珑AI

- Folkbench 详情页：<https://folkbench.com/services/linlongs-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 90. Logits Token

- Folkbench 详情页：<https://folkbench.com/services/logitstoken-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 91. Mirgo

- Folkbench 详情页：<https://folkbench.com/services/mirgo-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 92. ModCon

- Folkbench 详情页：<https://folkbench.com/services/modcon-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 93. Moe Api

- Folkbench 详情页：<https://folkbench.com/services/moeapi-cloud?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 94. MuMuMix

- Folkbench 详情页：<https://folkbench.com/services/mumumix-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 95. 迈威AI

- Folkbench 详情页：<https://folkbench.com/services/mxwell-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 96. MX-AI

- Folkbench 详情页：<https://folkbench.com/services/mxzzz-xyz?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 97. 猫云API

- Folkbench 详情页：<https://folkbench.com/services/nekocloud-vip?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 98. 探索AI

- Folkbench 详情页：<https://folkbench.com/services/nexfaro-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 99. niccom

- Folkbench 详情页：<https://folkbench.com/services/niccom-com-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 100. noonoo

- Folkbench 详情页：<https://folkbench.com/services/noonoo-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 101. onepay

- Folkbench 详情页：<https://folkbench.com/services/onepayapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 102. 橙子AI

- Folkbench 详情页：<https://folkbench.com/services/orange30-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 103. PackyCode

- Folkbench 详情页：<https://folkbench.com/services/packyapi-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 104. relaycore

- Folkbench 详情页：<https://folkbench.com/services/relaycore-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 105. SevnX

- Folkbench 详情页：<https://folkbench.com/services/sevnx-lol?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 106. SpiderMan-API

- Folkbench 详情页：<https://folkbench.com/services/spiderman-api-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 107. StarAiLink

- Folkbench 详情页：<https://folkbench.com/services/starlinkaisite-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 108. 速蹬

- Folkbench 详情页：<https://folkbench.com/services/sudeng-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 109. sudocode.us

- Folkbench 详情页：<https://folkbench.com/services/sudocode-us?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 110. SvenX

- Folkbench 详情页：<https://folkbench.com/services/svenx-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 111. syhoho API

- Folkbench 详情页：<https://folkbench.com/services/syhoho-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 112. Token 88

- Folkbench 详情页：<https://folkbench.com/services/t8api-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 113. tongbatokens

- Folkbench 详情页：<https://folkbench.com/services/tbtk-asia?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 114. TokenForAgent

- Folkbench 详情页：<https://folkbench.com/services/tkfora-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 115. 词元玩家

- Folkbench 详情页：<https://folkbench.com/services/tokenplayer-cn?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 116. Toknex

- Folkbench 详情页：<https://folkbench.com/services/toknex-me?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 117. ToolCode

- Folkbench 详情页：<https://folkbench.com/services/toolcode-cc?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 118. 天枢云阙中转站

- Folkbench 详情页：<https://folkbench.com/services/tsyqapi-top?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 119. UUAPI

- Folkbench 详情页：<https://folkbench.com/services/uuapi-net?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 120. V3 API

- Folkbench 详情页：<https://folkbench.com/services/v3-cm?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 121. VelaMost

- Folkbench 详情页：<https://folkbench.com/services/velamost-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 122. 悟空API

- Folkbench 详情页：<https://folkbench.com/services/wkapi-pro?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 123. xcode.best

- Folkbench 详情页：<https://folkbench.com/services/xcode-best?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 124. 远桥云 API

- Folkbench 详情页：<https://folkbench.com/services/yuanqiaoyun-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 125. 云梦

- Folkbench 详情页：<https://folkbench.com/services/yunmeng-sale?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 126. 云雾API

- Folkbench 详情页：<https://folkbench.com/services/yunwu-ai?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

#### 127. 云舟AI

- Folkbench 详情页：<https://folkbench.com/services/yunzhouapi-com?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- 列表页标注为「仅收录」：页面说明仅收录站只录入公开价格，列表上不给出近 24 小时可用率和首字延迟。API 倍率与数据安全以详情页为准。
- 服务信息：充值门槛：未核实；注册赠送：未核实；支付方式：未核实；国内发票：未核实；退款：未核实

### 按模型的 Claude / GPT Codex 测评快照

数据来源：Folkbench [Claude 中转站测评](https://folkbench.com/claude-zhongzhuanzhan-ceping?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 与 [GPT / Codex 中转站测评](https://folkbench.com/gpt-codex-zhongzhuanzhan-ceping?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，抓取于 **2026-12-04（北京时间）**，每周更新一次。价格为每百万 token 的输入 / 输出报价；可用率和样本数来自页面标注的采样时段，「—」表示该分组在采样时段内没有已发布记录。

> [!NOTE]
> 排序遵循 Folkbench 站点规则，包含合作等级和运营加权。每个模型最多摘录 5 条，完整列表与最新数据以测评页为准。想测自己手上的 Key，可用 [实时检测页](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。

**Claude Opus 5.5**（Claude，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | claude-first-topup | 98.10% | ¥2.66 | ¥13.28 | 158 |
| Zashmodel | claude-prime | 83.33% | ¥1.12 | ¥5.60 | 48 |
| 智流 FluxLane | Claude-Max｜满血旗舰 | 93.75% | ¥4.80 | ¥24.00 | 48 |
| Tokex | Claude Max | 92.86% | ¥7.62 | ¥38.08 | 28 |
| CheapAI | claude-kiro-特惠 | 100.00% | ¥0.80 | ¥4.00 | 48 |

**Claude Opus 5**（Claude，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | claude-first-topup | 97.60% | ¥3.32 | ¥16.60 | 167 |
| Zashmodel | claude-prime | 85.42% | ¥1.40 | ¥7.00 | 48 |
| 智流 FluxLane | Claude-Max｜满血旗舰 | 97.92% | ¥6.00 | ¥30.00 | 48 |
| CheapAI | claude-kiro-跌破底价 | — | ¥0.60 | ¥3.00 | — |
| ZNB.ai | znb-kiro-稳定 | — | ¥2.00 | ¥10.00 | — |

**Claude Sonnet 5.5**（Claude，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | claude-first-topup | 97.06% | ¥1.33 | ¥6.64 | 136 |
| Zashmodel | claude-spark | — | ¥0.04 | ¥0.20 | — |
| 智流 FluxLane | Claude-Max｜满血性能 | — | ¥1.60 | ¥8.00 | — |
| CheapAI | claude-kiro-跌破底价 | — | ¥0.24 | ¥1.20 | — |
| ZNB.ai | znb-claude-特惠 | — | ¥0.30 | ¥1.50 | — |

**GPT-6.2 Sol**（GPT / Codex，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | openai-first-topup | 98.38% | ¥0.20 | ¥1.00 | 185 |
| 智流 FluxLane | GPT-PLUS｜优选线路 | — | ¥0.20 | ¥1.00 | — |
| aicode | 018 OpenAI 不降智 | 100.00% | ¥0.18 | ¥1.80 | 48 |
| FuelApi | GPT-Pro正价 | 100.00% | — | — | 48 |
| WoofAPI | GPT-全模型不降智 | 97.92% | ¥0.28 | ¥1.40 | 48 |

**GPT-6.2 Astra**（GPT / Codex，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | openai-first-topup | 98.94% | ¥0.80 | ¥3.98 | 189 |
| 智流 FluxLane | GPT-PLUS｜优选线路 | — | ¥0.80 | ¥4.00 | — |
| Tokex | Codex Pro | 100.00% | — | — | 14 |
| CheapAI | gpt-跌破底价 | — | ¥0.48 | ¥2.40 | — |
| ZNB.ai | znb-gpt-特惠 | — | ¥0.56 | ¥2.80 | — |

**GPT-6.1 Terra**（GPT / Codex，数据发布于 2026年12月4日）

| 中转站 | 分组 | 可用率 | 输入 | 输出 | 样本数 |
|---|---|---|---|---|---|
| Modelflare | openai-enterprise | 97.01% | ¥3.32 | ¥16.60 | 167 |
| 智流 FluxLane | GPT-MAX｜满血专线 | — | ¥0.19 | ¥0.95 | — |
| CheapAI | gpt-跌破底价 | 89.58% | ¥0.06 | ¥0.30 | 48 |
| ZNB.ai | znb-gpt-特惠 | — | ¥0.07 | ¥0.35 | — |
| ModelPod | default | — | ¥1.01 | ¥5.03 | — |

## 五、需谨慎的中转站

截至 2026-11-17，Folkbench 没有公开「不推荐 / 需谨慎」名单，所以这里**暂不点名任何站点**。我们会按下面的标准收集线索，核实后再写进来：

- 已确认的跑路、长期无法登录或无法提现 / 退款；
- 有可复现证据的模型替换或降级（同一题目、同一分组、带时间戳）；
- 计费与日志明显不符，且站点拒绝说明；
- 泄露用户 Key 或数据的安全事件。

遇到这类问题，请用 [踩坑报告](../../issues/new?template=pitfall-report.yml) 提交，附上时间、模型、分组和打码后的截图。对某个站点的数据有异议，也可以走 Folkbench 的 [纠错与申诉](https://folkbench.com/corrections?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。

## 六、Folkbench Switch 桌面端

[Folkbench Switch](https://folkbench.com/switch?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 是一个 AI 编程工具配置与切换的桌面应用，用来在多个中转站 / Key 之间切换 Claude Code、Codex 等工具的配置，方便做「主用 + 备用」。

- 当前版本：**0.1.0-beta.12**（预发布版，2026-11-27 发布）
- beta.12 更新要点：预设线路改为从 Folkbench 读取，简易模式、添加向导和专业模式的预设随站点列表更新，不必为此升级客户端；离线时沿用 7 天内的上一份清单。beta.11 已从预设线路中撤下 IKunCode。
- 下载：<https://github.com/Folkbench/folkbench/releases>
- 源码与反馈：<https://github.com/Folkbench/folkbench>

## 七、中转站常见问题 FAQ

**Q：哪家中转站最好？**
没有对所有模型和场景都最好的一家。先确定模型、客户端和预算，再看对应模型的记录，最后用小额试用验证。

**Q：这个列表的顺序是怎么来的？**
与 Folkbench 中转站列表页一致。排序遵循 Folkbench 站点规则，包含合作等级和运营加权。

**Q：为什么很多站点的可用率是「—」？**
表示近 24 小时 Folkbench 没有记录到该站的成功请求，或者还没有接入采样。没有记录不代表不可用，也不代表可用，需要你自己测。仅收录站在列表上本来就不给出可用率和延迟，这类站点会显示为「仅收录」。

**Q：已入驻和仅收录有什么区别？**
Folkbench 中转站列表页把站点分成已入驻和仅收录。已入驻站会给出近 24 小时可用率、首字延迟和倍率；仅收录站只录入公开价格，列表上不给出可用率和延迟。本仓库按该页的名单和顺序同步，不在这里单独改分类。如果站点目前是仅收录、希望进入已入驻，需要先在 [Folkbench 站长入驻](https://folkbench.com/vendor-join?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 提交资料。

**Q：价格倍率越低越好吗？**
不是。倍率低可能意味着上游来源不稳定或分组质量不同。请结合可用率、退款政策和自己的测试结果判断。

**Q：可以只看注册赠送额度来测吗？**
可以先用赠送额度测连通性，但请务必再用一个真实任务核对扣费和模型表现。

**Q：我是站长，怎么被收录？**
提交 [申请收录 issue](../../issues/new?template=site-submission.yml)，或者直接去 [Folkbench 站长入驻](https://folkbench.com/vendor-join?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。本仓库的分站数据跟随 Folkbench 页面更新。

**Q：我在这个仓库提了收录申请，为什么列表里还没有？**
本仓库的分站名单和顺序与 Folkbench 中转站列表页保持一致，不会因为只在这里提 issue 就单独加站。需要先完成 [Folkbench 站长入驻](https://folkbench.com/vendor-join?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，站点出现在公开列表之后，下一次数据刷新才会写入本仓库。

**Q：发现数据错了怎么办？**
提 issue，或走 Folkbench [纠错与申诉](https://folkbench.com/corrections?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)。

**Q：中转站充值后能退款吗？**
各站规则不同。先看上面分站资料卡里的「退款」字段（来自站长提交或页面展示，标注「未核实 / 未提供」时请向该站确认）。如果站点没有写明退款规则，先把余额按不能退处理。具体以该站最新说明和客服答复为准。

**Q：可以用自己的 Key 在 Folkbench 上检测吗？**
可以。打开 [实时检测页](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，用自己的 Key 检测；报告仅自己可见，密钥不保留。

**Q：数据安全等级（0 级 / 2 级 / 3 级）怎么看？**
等级来自 Folkbench [数据安全榜](https://folkbench.com/rankings/data-security?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，榜单同时列出每家的「是否存在企业主体、国内支付、境外支付、发票、客服、退款」六项。2026-12-05 抓取时，Modelflare 为 4 级、CheapAI 为 3 级、Zashmodel 为 3 级、智流 FluxLane 为 2 级，这四家企业主体一栏为「是」；当前分站快照其余 59 家已入驻站为 0 级。数据安全榜共列出 65 家，其中 61 家为 0 级且企业主体一栏为「否」。等级越低，页面上能核对的主体与售后信息越少，充值前建议照这六项向站点逐条确认，尤其是主体和退款。按 [评测方法](https://folkbench.com/methodology?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend)，有效核验的安全等级会计入派生分（每级加 2.5 分）。

**Q：分模型测评快照和上面的总列表是同一张榜吗？**
不是。总列表来自 Folkbench 中转站列表页，按该页当时的名单和顺序整表同步。分模型测评快照来自 Claude / GPT Codex 测评页，按源数据未过滤的前 5 条写入，对应的是某个模型、某个分组在标注采样时段里的记录。同一站点可能在总列表很靠前，但没有进入某个模型的前 5；也可能出现在某个模型的摘录里，但总列表位次靠后。两边都遵循 Folkbench 站点规则，包含合作等级和运营加权。完整名单与最新数据以各源页面为准。

**Q：这个仓库和 Folkbench 主仓库里的每日公开快照有什么区别？**
这是两份不同的公开材料。本仓库按 Folkbench 中转站列表页同步选站指南和分站资料卡，并按周摘录测评页上的分模型快照。GitHub 主仓库 [Folkbench/folkbench](https://github.com/Folkbench/folkbench) 是网站与 Folkbench Switch 的代码仓库，里面会每日提交一份公开快照。两边的名单、顺序和数字都以 folkbench.com 当时的页面为准，排序都遵循 Folkbench 站点规则，包含合作等级和运营加权。浏览官网无需注册，最新数据请直接看 [中转站列表页](https://folkbench.com/stations?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend) 和各模型测评页。

## 八、中转站申请收录 / 踩坑报告

- 站长申请收录：[新建「申请收录」issue](../../issues/new?template=site-submission.yml)
- 用户踩坑 / 问题反馈：[新建「问题反馈 / 踩坑报告」issue](../../issues/new?template=pitfall-report.yml)
- 想改进本指南：见 [CONTRIBUTING.md](CONTRIBUTING.md)

## 九、相关链接：中转站公开快照子站

下面 6 个站点都由 Folkbench 公开快照每天生成，角度不同，可按需要查看。排序按站点规则，含合作档位与运营加权。

- [AI API 中转站公开快照（中转站排行）](https://folkbench.github.io/relay-rank/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=relay-rank)：按模型查看各中转站的公开快照记录与站点档案。
- [中转站探针公开快照周报](https://folkbench.github.io/integrity-weekly/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=integrity-weekly)：每周汇总已公开的模型身份探针结果。
- [AI 中转站模型对比](https://ai-relay-bench.github.io/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=ai-relay-bench)：同一模型在各中转站的可用率、稳定性与公开价格对比。
- [AI API 公开价格快照](https://aiapi-rank.github.io/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=aiapi-rank)：按模型汇总中转站公开标价，并按厂商列出相关站点。
- [AI 中转站公开目录](https://ai-zhongzhuan.github.io/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=ai-zhongzhuan)：中转站目录、站点档案、支付与发票资料和新手指南。
- [模型身份探针公开快照](https://ai-model-check.github.io/?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend&utm_content=ai-model-check)：按模型和站点查看身份探针一致率与指纹观察；单次结果不能证明模型被替换。

## 十、English quick guide

A short English summary for readers searching for an **AI API relay**, **relay api** or **Claude / GPT API proxy** list.

**What a relay (中转站) is:** a third-party endpoint that resells access to Claude, GPT, Gemini and other models, usually at a fraction of the official price, behind an OpenAI-compatible or Anthropic-compatible API.

**Checklist before you top up**

1. **Model identity** – run the same fixed prompts against the relay and the official API; check reasoning depth, long-context recall and tool calls, not just "it replies".
2. **Availability** – count fake 200s (empty or error bodies), broken streams and malformed responses as failures; a "100%" on a tiny sample means little.
3. **Price multiplier** – compare input, output and cache read/write prices for the same model and currency; a low multiplier is not the same as reliable.
4. **Refunds** – if the refund policy is not written down, treat the balance as non-refundable.
5. **Small trial first** – use the minimum top-up or the sign-up credit on your real task, then check the token counts and charges in the console log.

**Client notes:** Claude Code needs the Anthropic Messages protocol; Codex CLI uses the OpenAI Responses API; Gemini CLI has its own protocol. The same relay can behave differently across clients, so test with the client you actually use. After you switch relays, also check tool calls and structured JSON separately from a plain chat reply; a HTTP 200 does not mean the protocol returned tools or JSON as agreed. You can run those checks with your own key on the [API quality page](https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend).

**Useful Folkbench pages**

- Relay list with 24h availability, first-token latency and price multiplier: <https://folkbench.com/stations?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- Check a relay with your own key (results visible only to you, key not stored): <https://folkbench.com/evaluations/api-quality?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- Model downgrade monitor: <https://folkbench.com/arena?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- Rankings: <https://folkbench.com/rankings?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>
- Folkbench Switch, a desktop app to switch Claude Code / Codex / Gemini CLI between relays: <https://folkbench.com/switch?utm_source=github&utm_medium=readme&utm_campaign=relay-recommend>

Ordering on Folkbench and in this repo follows Folkbench site rules, including partnership tiers and operational weighting.

## 更新日志

- **2026-12-05 10:45**：按 Folkbench 中转站列表页刷新分站数据快照（126→127 家，已入驻 62→63，仅收录仍为 64 家；新增灵渠AI网关，覆盖模型 26，近 24h 可用率 84.6%、首字延迟 1.39 s，倍率 0.20×，数据安全 0 级，进入第 25）。aicode 99.0%→100.0%，首字延迟 5.88 s→3.56 s，从第 12 升到第 5；FuelApi 首字延迟 4.36 s→2.21 s，从第 7 升到第 6；Grooroute 97.9%→100.0%，从第 15 升到第 7；Tokex 96.4%→100.0%，倍率 0.28×→—，从第 20 升到第 9；ZNB.ai 97.9%→100.0%，覆盖模型 27→28，从第 17 升到第 10；Sidrune AI 97.9%→99.6%，从第 18 升到第 11；WoofAPI 97.9%→98.9%，覆盖模型 34→38，从第 16 升到第 12；API 快连 首字延迟 2.40 s→1.99 s，从第 14 升到第 13；Apiporter 93.8%→97.9%，从第 22 升到第 15；Helstare 81.3%→97.9%，从第 24 升到第 17；A6api 79.2%→95.8%，从第 25 升到第 18。破晓 99.3%→98.3%，从第 11 降到第 14；Fantasy 100.0%→97.9%，覆盖模型 5→8，从第 6 降到第 16；CheapRouter 99.0%→95.2%，从第 13 降到第 19；MiloRouter 97.2%→93.8%，从第 19 降到第 20；sky小站 100.0%→93.8%，从第 9 降到第 21；序点算力 100.0%→93.8%，从第 10 降到第 22；无限星河AI（Infistar）95.7%→89.6%，从第 21 降到第 24；Cloudbridge 100.0%→39.6%，从第 5 降到第 26；飞梁API 20.8%→0.0%，从第 26 降到第 28。哈吉米 API 可用率仍为 100.0%，仍第 8，首字延迟 6.65 s→5.53 s；IKunCode 91.7%→93.6%，仍第 23，首字延迟 20.34 s→11.35 s；open7x 0.0%→4.2%，出现 1.38 s 首字延迟，仍第 27。Modelflare 可用率 97.9%→98.1%，覆盖模型 43→44，仍第 1；CheapAI 95.5%→95.8%，倍率 0.051×→0.066×，覆盖模型 49→50，仍第 2；Zashmodel 89.0%→79.9%，仍第 3；智流 FluxLane 97.0%→96.7%，覆盖模型 46→47，仍第 4。按模型的 Claude / GPT Codex 测评快照仍使用 2026-12-04 的周更新，本次未改。新增 FAQ「这个仓库和 Folkbench 主仓库里的每日公开快照有什么区别」。FAQ 数据安全等级按数据安全榜 2026-12-05 更新（榜单 64→65 家，0 级且企业主体为「否」60→61 家；Modelflare 4 级、CheapAI 3 级、Zashmodel 3 级、智流 FluxLane 2 级，企业主体仍为「是」）。内容仓库 issue #8–#11（QCode.cc、楠科 Nanke API、huanvel、TryAllAPI）仍未出现在 Folkbench 列表中。
- **2026-12-04 10:51**：按 Folkbench 中转站列表页刷新分站数据快照（121→126 家，已入驻 57→62，仅收录仍为 64 家；新增 Fantasy，覆盖模型 5，近 24h 可用率 100.0%、首字延迟 4.51 s，倍率 0.28×，数据安全 0 级，进入第 6；新增 MiloRouter，覆盖模型 19，可用率 97.2%、首字延迟 21.06 s，倍率 0.050×，数据安全 0 级，进入第 19；新增传奇AI工厂，覆盖模型 25，倍率 0.037×，数据安全 0 级；新增 Get-E API，覆盖模型 4，倍率 0.067×，数据安全 0 级；新增无限API，覆盖模型 53，倍率 0.79×，数据安全 0 级；后三家均暂无近 24h 成功请求记录）。Cloudbridge 95.5%→100.0%，从第 16 升到第 5；哈吉米 API 95.3%→100.0%，从第 18 升到第 8；sky小站 97.7%→100.0%，倍率 0.063×→0.010×，从第 11 升到第 9；序点算力 95.5%→100.0%，从第 17 升到第 10；破晓 91.7%→99.3%，从第 20 升到第 11；aicode 84.1%→99.0%，首字延迟 11.26 s→5.88 s，从第 22 升到第 12；Helstare 30.2%→81.3%，从第 23 到第 24。A6api 100.0%→79.2%，从第 5 降到第 25；CheapRouter 100.0%→99.0%，从第 6 降到第 13；Tokex 100.0%→96.4%，覆盖模型 4→9，从第 8 降到第 20；ZNB.ai 100.0%→97.9%，从第 9 降到第 17；无限星河AI（Infistar）97.7%→95.7%，从第 10 降到第 21；open7x 20.0%→0.0%，暂无首字延迟，从第 24 降到第 27。Modelflare 可用率仍为 97.9%，倍率 0.31×→0.25×，仍第 1；CheapAI 96.5%→95.5%，仍第 2；Zashmodel 92.2%→89.0%，首字延迟 7.05 s→12.30 s，仍第 3；智流 FluxLane 99.5%→97.0%，覆盖模型 48→46，仍第 4。按模型的 Claude / GPT Codex 测评快照按 2026-12-04 发布数据更新（Claude Opus 5.5、Opus 5、Sonnet 5.5；GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra；按源数据未过滤前 5 条写入；GPT-6.1 Terra 中 ModelPod 进入源顺序第 5）。新增 FAQ「分模型测评快照和上面的总列表是同一张榜吗」。FAQ 数据安全等级按数据安全榜 2026-12-04 更新（榜单 64 家，0 级且企业主体为「否」60 家）。内容仓库 issue #8–#11（QCode.cc、楠科 Nanke API、huanvel、TryAllAPI）仍未出现在 Folkbench 列表中。
- **2026-12-03 10:43**：按 Folkbench 中转站列表页刷新分站数据快照（仍为 121 家，无新增或下线；已入驻 57、仅收录 64，家数未变）。A6api 95.7%→100.0%，覆盖模型 71→72，倍率 0.098×→0.087×，从第 17 升到第 5；CheapRouter 99.0%→100.0%，从第 11 升到第 6；ZNB.ai 97.9%→100.0%，覆盖模型 28→29，从第 14 升到第 9；sky小站 95.7%→97.7%，从第 19 升到第 11；API 快连 93.6%→97.7%，从第 20 升到第 12；Grooroute 78.3%→97.7%，覆盖模型 17→18，从第 22 升到第 13；序点算力 40.4%→95.5%，从第 24 升到第 17；哈吉米 API 76.6%→95.3%，首字延迟 14.91 s→7.11 s，倍率 0.082×→0.10×，从第 23 升到第 18；CheapAI 91.8%→96.5%，首字延迟 10.77 s→7.76 s，从第 3 升到第 2；Helstare 4.3%→30.2%，从第 25 升到第 23。open7x 97.9%→20.0%，从第 12 降到第 24；飞梁API 95.7%→11.6%，覆盖模型 32→36，倍率 0.085×→0.074×，从第 18 降到第 25；aicode 97.8%→84.1%，从第 15 降到第 22；破晓 99.0%→91.7%，首字延迟 3.57 s→11.39 s，从第 10 降到第 20；Apiporter 100.0%→95.5%，覆盖模型 8→10，从第 5 降到第 15；Cloudbridge 100.0%→95.5%，从第 6 降到第 16；Zashmodel 97.9%→92.2%，首字延迟 3.72 s→7.05 s，从第 2 降到第 3；Sidrune AI 96.7%→92.6%，从第 16 降到第 19；无限星河AI（Infistar）100.0%→97.7%，从第 8 降到第 10。FuelApi 可用率仍为 100.0%、仍第 7，首字延迟 11.60 s→4.71 s，倍率 0.089×→0.13×；Tokex 可用率仍为 100.0%，首字延迟 2.15 s→2.70 s，从第 9 到第 8；IKunCode 85.1%→90.9%，首字延迟 5.46 s→16.77 s，仍第 21；智流 FluxLane 98.3%→99.5%，倍率 0.13×→0.12×，仍第 4；Modelflare 98.1%→97.9%，仍第 1；WoofAPI 97.9%→96.5%，倍率 0.098×→0.067×，从第 13 到第 14。按模型的 Claude / GPT Codex 测评快照按 2026-12-03 发布数据更新（Claude Opus 5.5、Opus 5、Sonnet 5.5；GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra；按源数据未过滤前 5 条写入）。「自测方法」链接表加入 Folkbench 2026-12-01 新文《为什么 Benchmark 的结果正在失真》中英文链接。FAQ 数据安全等级数字未变（榜单仍为 59 家，0 级 55 家）。

- **2026-12-02 10:51**：按 Folkbench 中转站列表页刷新分站数据快照（116→121 家，已入驻 52→57，仅收录仍为 64 家；新增 Tokex，覆盖模型 4，近 24h 可用率 100.0%、首字延迟 2.15 s，倍率 0.36×，数据安全 0 级，进入第 9；新增 sky小站，覆盖模型 4，可用率 95.7%、首字延迟 2.16 s，倍率 0.063×，数据安全 0 级，进入第 19；新增 DaiApi（D-AI），覆盖模型 10，倍率 0.52×，数据安全 0 级；新增 DeepSider API，覆盖模型 49，倍率 0.49×，数据安全 0 级；新增千流 API，覆盖模型 3，倍率 0.74×，数据安全 0 级；后三家均暂无近 24h 成功请求记录）。Apiporter 93.0%→100.0%，从第 18 升到第 5；Cloudbridge 97.7%→100.0%，从第 13 升到第 6；FuelApi 97.9%→100.0%，从第 10 升到第 7；CheapRouter 90.1%→99.0%，从第 19 升到第 11；飞梁API 89.6%→95.7%，倍率 0.074×→0.085×，从第 20 升到第 18；IKunCode 72.9%→85.1%，从第 22 升到第 21；Helstare 0.0%→4.3%，出现 2.38 s 首字延迟，从第 23 到第 25。哈吉米 API 100.0%→76.6%，首字延迟 4.91 s→14.91 s，从第 6 降到第 23；序点算力 97.9%→40.4%，从第 11 降到第 24；A6api 100.0%→95.7%，从第 5 降到第 17；Sidrune AI 99.2%→96.7%，从第 8 降到第 16。CheapAI 95.8%→91.8%；智流 FluxLane 98.6%→98.3%，倍率 0.15×→0.13×；Zashmodel 98.2%→97.9%，首字延迟 4.10 s→3.72 s；Modelflare 可用率仍为 98.1%。按模型的 Claude / GPT Codex 测评快照：2026-12-02 抓取时源页面显示「暂无可展示的已发布测评数据」，未写入分模型摘录表。博客无新文章，「自测方法」链接表未改。FAQ 数据安全等级按数据安全榜 2026-12-02 更新（榜单 54→59 家，0 级 50→55 家）。

- **2026-12-01 11:10**：按 Folkbench 中转站列表页刷新分站数据快照（114→116 家，已入驻 50→52，仅收录仍为 64 家；新增 CDNAI，覆盖模型 57，倍率 0.71×，数据安全 0 级；新增云兔 (YuntuToken)，覆盖模型 13，倍率 0.15×，数据安全 0 级；两家均暂无近 24h 成功请求记录）。A6api 出现近 24h 可用率 100.0%、首字延迟 10.10 s，覆盖模型 66→72，倍率 0.12×→0.098×，从第 24 升到第 5；破晓 96.9%→99.0%，从第 15 升到第 9；序点算力 89.6%→97.9%、首字延迟 6.06 s→2.67 s，从第 18 升到第 11；Cloudbridge 90.9%→97.7%，从第 17 升到第 13；IKunCode 27.7%→72.9%，从第 21 升到第 22。哈吉米 API 首字延迟 26.15 s→4.91 s。FuelApi 100.0%→97.9%，从第 5 降到第 10；open7x 100.0%→97.2%，从第 8 降到第 14；ZNB.ai 100.0%→95.8%，从第 9 降到第 16；API 快连 98.6%→94.4%，从第 12 降到第 17；CheapRouter 96.9%→90.1%，从第 14 降到第 19；Grooroute 95.5%→79.2%，从第 16 降到第 21。Zashmodel 100.0%→98.2%，首字延迟 2.74 s→4.10 s；CheapAI 98.3%→95.8%；智流 FluxLane 99.5%→98.6%，覆盖模型 46→48，倍率 0.13×→0.15×；Modelflare 可用率 98.0%→98.1%。按模型的 Claude / GPT Codex 测评快照按 2026-12-01 发布数据更新（GPT 侧源数据模型换为 GPT-6.2 Sol、GPT-6.2 Astra、GPT-6.1 Terra；Claude Opus 5 中 Sidrune AI 进入源顺序第 5；GPT-6.2 Sol 中 aicode 进入源顺序第 2；GPT-6.2 Astra 与 GPT-6.1 Terra 中破晓进入源顺序前 5）。新增「怎么读列表里的「近 24 小时没有成功请求」」。FAQ 数据安全等级按数据安全榜 2026-12-01 更新（榜单 52→54 家，0 级 48→50 家）。

- **2026-11-30 10:49**：按 Folkbench 中转站列表页刷新分站数据快照（113→114 家，已入驻 49→50，仅收录仍为 64 家；新增 xxapi，覆盖模型 20，暂无近 24h 成功请求记录，倍率 0.31×，数据安全 0 级）。Zashmodel 近 24h 可用率 99.7%→100.0%；智流 FluxLane 98.4%→99.5%，首字延迟 4.07 s→6.68 s，倍率 0.12×→0.13×；FuelApi 倍率 0.089×→0.074×，从第 7 升到第 5；哈吉米 API 出现近 24h 可用率 100.0%、首字延迟 26.15 s，从第 34 升到第 6；ZNB.ai 从第 12 升到第 9；Sidrune AI 99.2%→99.6%，升到第 10；Grooroute 83.3%→95.5%，倍率 0.20×→0.30×，从第 19 升到第 16。Apiporter 可用率 100.0%→86.4%，从第 5 降到第 19；Cloudbridge 100.0%→90.9%，从第 6 降到第 17；序点算力 100.0%→89.6%，从第 11 降到第 18；WoofAPI 100.0%→97.9%，覆盖模型 40→36，倍率 0.13×→0.067×，从第 10 降到第 13；IKunCode 可用率 2.1%→27.7%，位次第 20→21。Modelflare 可用率 98.1%→98.0%，倍率 0.30×→0.31×。按模型的 Claude / GPT Codex 测评快照按 2026-11-30 发布数据更新（GPT 侧源数据模型换为 GPT 6 Astra、GPT-6.2 Sol、GPT 5.6 Terra；Claude Opus 5 中 CheapRouter 进入源顺序第 5）。新增「Gemini 接口和 Gemini CLI 的协议差异」；Folkbench Switch 更新到 0.1.0-beta.12。FAQ 数据安全等级按数据安全榜 2026-11-30 更新（榜单 49→52 家，0 级 45→48 家）。

- **2026-11-29 10:55**：按 Folkbench 中转站列表页刷新分站数据快照（47→113 家）。列表页现把已入驻和仅收录放在同一张表里，本仓库按源顺序同步：已入驻 49 家，仅收录 64 家。已入驻新增 哈吉米 API、钠 API；多家 slug 从临时 merchant id 改为公开短名（如 Zashmodel、飞梁API / tokenlynk）。FuelApi 近 24h 可用率 100.0%，从第 41 升到第 7；Apiporter、Cloudbridge 升到第 5、第 6（均为 100.0%）；序点算力升到第 11（100.0%）；IKunCode 可用率 79.2%→2.1%，从第 18 降到第 20；Helstare 可用率 0.0%，暂无首字延迟。#7 北洛API 已出现在列表第 58 位，标注为仅收录。新增 FAQ「已入驻和仅收录有什么区别」。按模型的 Claude / GPT Codex 测评快照按 2026-11-29 发布数据更新。

- **2026-11-28 10:45**：按 Folkbench 中转站列表页刷新分站数据快照（44→47 家，新增 LinsuAI、FuelApi、万钥 Wanyra API）；Zashmodel 近 24h 可用率 91.7%→93.5%、首字延迟 5.03 s→3.06 s，从第 3 升到第 2；CheapAI 95.1%→92.4%，从第 2 降到第 3；无限星河AI（Infistar）由暂无近 24h 记录变为 100.0%、首字延迟 3.23 s，从第 27 升到第 6；WoofAPI 由暂无记录变为 100.0%、3.89 s，从第 44 升到第 8；API 快连出现 96.5% / 1.71 s，从第 17 升到第 14；飞梁API 出现 95.8% / 4.42 s，从第 23 升到第 15；IKunCode 96.0%→79.2%，从第 9 降到第 18；Grooroute 87.8%→72.9%，从第 13 降到第 19；智流 FluxLane 覆盖模型 43→47，倍率 0.12×→0.15×，延迟 3.58 s→7.72 s。按模型的 Claude / GPT Codex 测评快照按 2026-11-28 发布数据更新（源页面当日模型列表不再包含 Claude Haiku 5.5，新增 Claude Sonnet 5.5；Claude Opus 5.5 中 Zashmodel、Sidrune AI 进入源顺序前 5；GPT-6.2 Sol 中 WoofAPI 进入源顺序第 3）。新增「列表位次为什么会一天内变动很大」；数据安全等级按数据安全榜 2026-11-28 更新。
- **2026-11-27 11:05**：按 Folkbench 中转站列表页刷新分站数据快照（42→44 家，新增 open7x、LinkAGI）；CheapAI 近 24h 可用率 94.4%→95.1%、首字延迟 16.37 s→10.59 s，从第 3 升到第 2；Zashmodel 96.3%→91.7%，从第 2 降到第 3；智流 FluxLane 92.4%→97.2%，倍率 0.18×→0.12×，覆盖模型 42→43；aicode 97.9%→100.0%，从第 7 升到第 5；open7x 以 100.0%、首字延迟 2.00 s 进入第 6；Sidrune AI 97.2%→99.3%，升到第 7；IKunCode 94.6%→96.0%，从第 11 升到第 9；CheapRouter 100.0%→95.8%，从第 5 降到第 10；Grooroute 100.0%→87.8%，倍率 0.30×→0.20×，覆盖模型 20→15，从第 6 降到第 13；Modelflare 倍率 0.29×→0.31×，可用率 98.0%→97.9%。按模型的 Claude / GPT Codex 测评快照按 2026-11-27 发布数据更新（Claude Opus 5.5 中 open7x 进入源顺序第 2，Claude Haiku 5.5 由 3 条增至 4 条）。FAQ 新增「在仓库提了收录申请，为什么列表里还没有」；数据安全等级按数据安全榜 2026-11-27 更新。
- **2026-11-26 11:55**：按 Folkbench 中转站列表页刷新分站数据快照（38→42 家，新增 Grooroute、Helstare、无限星河AI（Infistar）、api.foo）；Zashmodel 近 24h 可用率 94.6%→96.3%，从第 3 升到第 2；CheapAI 97.9%→94.4%、首字延迟 4.14 s→16.37 s，从第 2 降到第 3；智流 FluxLane 98.6%→92.4%，倍率 0.12×→0.18×；Grooroute 以 100.0% 进入第 6；IKunCode 99.2%→94.6%，从第 6 降到第 11；ZNB.ai 91.1%→95.8%，从第 11 升到第 10。按模型的 Claude / GPT Codex 测评快照按 2026-11-26 发布数据更新（Claude Opus 5.5 中 智流 FluxLane 与 IKunCode 在源顺序中对调）。新增「同一个 Key 接 Claude Code、Codex、Gemini CLI 怎么配」。FAQ 数据安全等级按数据安全榜 2026-11-26 更新。回复 #8（QCode.cc，引导先在 Folkbench 站长入驻）。
- **2026-11-25 10:49**：按 Folkbench 中转站列表页刷新分站数据快照（36→38 家，新增 API 快连、GetVibe）；Zashmodel 数据安全升到 3 级，位次从第 8 升到第 3；CheapRouter 近 24h 可用率 95.8%→100.0%，从第 9 升到第 5；Sidrune AI 可用率 86.8%→97.9%，升到第 9；Cloudbridge 52.1%→93.8%，升到第 10；Apiporter 54.2%→87.5%；ZNB.ai 可用率 100.0%→91.1%，从第 6 降到第 11；CheapAI 100.0%→97.9%；aicode 从第 4 降到第 7，破晓从第 5 降到第 8。Modelflare 倍率 0.25×→0.29×，覆盖模型 41→43。按模型的 Claude / GPT Codex 测评快照按 2026-11-25 发布数据更新（GPT-6.1 Terra 与 GPT-6.2 Sol 在源顺序中对调）。「自测方法」补入 11 月 22 日文章「开源 Folkbench Pelican Database」。FAQ 数据安全等级按数据安全榜 2026-11-25 更新（Zashmodel 升至 3 级，0 级站点 34 家）。
- **2026-11-24 10:42**：按 Folkbench 中转站列表页刷新分站数据快照（34→36 家，新增 悟空API、NexoToken）；CheapAI 有了近 24h 可用率 100.0%，位次从第 12 升到第 2；aicode 可用率 98.9%→100.0%，从第 8 升到第 4；ZNB.ai 从第 3 降到第 6；Sidrune AI 可用率 99.3%→86.8%，从第 4 落到第 10；CheapRouter 99.0%→95.8%（第 9）；Apiporter 91.7%→54.2%，Cloudbridge 89.6%→52.1%。按模型的 Claude / GPT Codex 测评快照按 2026-11-24 发布数据更新（Claude Fable 5.1 换为 Claude Haiku 5.5，GPT 6.1 Sol 换为 GPT-6.1 Terra）。新增「缓存计费怎么核对」；相关链接与收录 issue 模板的排序说明与顶部披露统一。
- **2026-11-23 12:45**：更新排序说明措辞。
- **2026-11-23 12:28**：按 Folkbench 中转站列表页刷新分站数据快照（33→34 家，新增 Modelflare）；CheapRouter 近 24h 可用率 100.0%→99.0%，位次从第 2 到第 7，ZNB.ai 升到第 3；破晓首字延迟 3.65 s→4.39 s，IKunCode 4.64 s→4.95 s，aicode 可用率 98.8%→98.9%；Zashmodel 可用率 98.7%→98.8%；Apiporter 可用率 97.9%→91.7%，Cloudbridge 可用率 95.8%→89.6%。按模型的 Claude / GPT Codex 测评快照同步源数据前 5 条。
- **2026-11-23 10:55**：按 Folkbench 中转站列表页刷新分站数据快照（32→33 家，新增 WoofAPI）；CheapRouter 出现近 24h 可用率 100.0%，位次从第 17 升到第 2，ZNB.ai 升到第 3；FluxLane 仍为第 1，近 24h 可用率 100.0%→98.6%；Apiporter 降到第 9（可用率 97.9%，延迟 2.62 s→5.67 s），Cloudbridge 降到第 10（可用率 95.8%，延迟 2.77 s→5.84 s）；ModelPod、COFFEE API 暂无近 24h 成功请求记录，分别从第 5、第 9 落到第 17、第 30。多家覆盖模型数、延迟和倍率有更新。新增「换线路后，工具调用和 JSON 怎么查」。FAQ 数据安全等级按数据安全榜 2026-11-23 更新（0 级站点 32→33 家）。

- **2026-11-22 10:50**：按 Folkbench 中转站列表页刷新分站数据快照（30→32 家，新增 COFFEE API、AIGROW）；前 10 家近 24h 可用率均为 100.0%，Cloudbridge 升到第 3、Zashmodel 升到第 7，aicode 可用率 96.9%、位次降到第 11；Apiporter、Cloudbridge、ModelPod、HardysAPI、aruhub API 等倍率有变化，多家覆盖模型数和延迟更新。FAQ 新增「数据安全等级怎么看」（按数据安全榜 2026-11-22 数据）。
- **2026-11-21 10:48**：按 Folkbench 中转站列表页刷新分站数据快照（29→30 家，新增 TokenMilo，即 #2 申请收录的站点）；Apiporter、ModelPod、aicode、破晓有了近 24h 可用率，位次随列表页调整；FluxLane、IKunCode、Sidrune AI、ZNB.ai、Zashmodel、Cloudbridge 的可用率和延迟更新，多家覆盖模型数和倍率有变化。新增「按模型的 Claude / GPT Codex 测评快照」（Claude Opus 5.5、Fable 5.1、Opus 5，GPT 6.1 Sol、6.2 Sol、6.2 Astra），每周更新。
- **2026-11-20 10:51**：按 Folkbench 中转站列表页刷新分站数据快照（26→29 家，新增 aicode、HardysAPI、破晓；ZNB.ai 有了近 24h 可用率 100.0%，位次升到第 3；FluxLane 可用率、延迟、倍率与数据安全等级更新，Sidrune AI、IKunCode、Zashmodel、Cloudbridge 的可用率和延迟有更新，多家覆盖模型数和倍率有变化）；FAQ 补充退款说明和自测入口；Folkbench Switch 更新到 0.1.0-beta.10。
- **2026-11-19 10:43**：按 Folkbench 中转站列表页刷新分站数据快照（25→26 家，新增 GQuick AI；Sidrune AI 有了近 24h 可用率 93.1%，位次升到第 3；FluxLane、IKunCode、Cloudbridge、Zashmodel 的可用率、延迟和倍率更新，多家覆盖模型数和倍率有变化）；新增「十、English quick guide」英文选站摘要；Folkbench Switch 更新到 0.1.0-beta.9 并补充更新要点；回复 #2（TokenMilo，引导先在 Folkbench 站长入驻）。

- **2026-11-18 10:43**：按 Folkbench 中转站列表页刷新分站数据快照（仍为 25 家，无增删）：智流 FluxLane、IKunCode、Cloudbridge、Zashmodel 的可用率和首字延迟更新，aicentos 覆盖模型 30→33，aruhub API 倍率 0.13×→0.20×；回复 #1（FlyRouter 已在列表中）。博客无新文章，「自测方法」链接表未改。
- **2026-11-17 23:30**：新增「相关链接」一节，列出 6 个中转站公开快照子站。
- **2026-11-17 22:45**：按 Folkbench 中转站列表页刷新分站数据快照（25 家，新增 ModelPod；Zashmodel 位次、可用率和延迟有更新）。
- **2026-11-17**：仓库创建。加入选站标准、风险提醒、自测方法、Folkbench 分站数据快照（24 家）、需谨慎收录标准、Folkbench Switch 0.1.0-beta.8 说明和 FAQ。

---

如果这份指南帮你避了坑，点个 ⭐ Star，方便下次找到，也让更多人看到。
