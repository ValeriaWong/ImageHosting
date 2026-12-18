# AMD 免费 API 也能用 Anthropic 协议调：/v1/messages 实测

> 阅读时间：约 5 分钟。
>
> TLDR：一句话：AMD Token Factory 不光支持 OpenAI 兼容协议，Anthropic 的 /v1/messages 也通。我实测了基础对话和工具调用两次：都返回 200，工具调用能正确吐出 tool_use block。已经在用 Anthropic SDK 的代码，换个 base_url 和 key 就能切过来。

## 你将获得

- AMD Token Factory 的 Anthropic 兼容接口怎么调：路径、header、请求体长什么样
- 两次真实调用的记录：基础对话 3.07 秒、工具调用 3.69 秒，返回格式逐项对
- 两个容易踩的点：路径别写成 /v1/v1/messages，model 回显带前缀
- 哪些没测，老实列在文末

系列说明：这是“CUDA 轮子转 ROCm”系列的番外。上一篇测了 OpenAI 兼容的 /chat/completions，DeepSeek-V4-Flash 和 GLM-5.3-Flash 同题对比。这一篇补上 Anthropic 协议这条路。

---

## 先说场景：为什么要测 Anthropic 协议

现在写智能体应用，协议基本就两套：OpenAI 的 /chat/completions，和 Anthropic 的 /v1/messages。很多现成的代码、框架、工具链是按 Anthropic 协议写的，system 提示单独一个字段，工具定义是 input_schema，模型决定调工具时返回 tool_use block，stop_reason 是 tool_use。这一套语义和 OpenAI 那套不完全一样，硬翻译容易出毛病。

AMD Token Factory 是 AMD 开发者中心提供的免费模型 API，跑在 AMD 显卡上，不用开 GPU 实例，一把 rc- 开头的 Key 就能调。上一篇我测了它的 OpenAI 兼容接口。这次我好奇的是：它宣称支持的 Anthropic 兼容接口，到底是真通，还是只通了个皮？基础对话通不算本事，工具调用能正确返回 tool_use，才说明智能体类应用真能接。

所以我测了两件事：一次基础对话，一次带工具定义的调用。

## 怎么调：路径和请求体

Base URL 是 https://developer.amd.com.cn/radeon/api/v1 ，Anthropic 接口就是在这个 base 后面接 /messages，完整路径长这样：

```bash
curl https://developer.amd.com.cn/radeon/api/v1/messages \
  -H "Authorization: Bearer <rc-开头的Key>" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "DeepSeek-V4-Flash",
    "max_tokens": 500,
    "messages": [
      {"role": "user", "content": "请用不超过 50 字解释什么是 ROCm，并计算 123×45 的结果。"}
    ]
  }'
```

这是坑！我差点写错——base 已经带了 /v1，路径再写 /v1/messages 就成了 /v1/v1/messages。记住：base 后面直接接 /messages。

header 里 anthropic-version 我带的是 2023-06-01，跟调 Anthropic 官方接口时一样。model 名还是裸名 DeepSeek-V4-Flash，跟 OpenAI 兼容接口那边写法一致，不用改。

用 Anthropic SDK 的话，就是把 base_url 换成上面的地址、api_key 换成 rc- 开头的 Key，调用方式一行不用动。

## 实测一：基础对话

2026-12-15 实测。题面跟上一篇同一道：「请用不超过 50 字解释什么是 ROCm，并计算 123×45 的结果。」正确答案 5535。max_tokens 给 500，非流式。

结果：返回 200，总耗时 3.07 秒。正文是「ROCm 是 AMD 推出的开源 GPU 计算平台，支持异构并行计算。123×45 = 5535。」答对了。怕是偶然，我又重跑了一次，3.44 秒，同样答对。

返回格式逐项对了一遍，是标准 Anthropic 格式：

- type 是 message，role 是 assistant
- content 是 block 数组，里面一个 text block，正文在里面
- stop_reason 是 end_turn，stop_sequence 是 null
- usage 里 input_tokens 25、output_tokens 28（重跑那次 30）
- 还带 cache_creation_input_tokens 和 cache_read_input_tokens 两个字段，都是 0

有个小地方要注意：model 字段回显的是 self-dploy/DeepSeek-V4-Flash，带了个前缀。请求时写裸名没问题，但你代码里要是拿返回的 model 跟请求值做字符串相等判断，会对不上，留意一下。

## 实测二：工具调用

这才是重点。请求里带了 system 提示（大意是需要查天气时必须调用工具），加一个 get_weather 工具定义，input_schema 要求传 city。问题是「上海今天天气怎么样？」

结果：返回 200，总耗时 3.69 秒。content 里两个 block：先一段 text，「I'll check the weather for Shanghai for you.」，紧跟着一个 tool_use block，name 是 get_weather，input 是 {"city": "上海"}。stop_reason 是 tool_use。usage 是 input 288、output 55。

这说明 system、tools、tool_use 这一整套 Anthropic 语义在这条接口上是通的：工具定义按 input_schema 传，模型能决定调不调、调哪个、参数填什么，返回的结构跟官方接口一致。写智能体应用的，工具循环那套代码不用改就能接。

## 额度：今天一共花了多少

我这个账号当日上限是 1（base 档，北京时间 0 点重置）。今天一共发了 6 次请求，上一篇的 3 次加上这篇的 3 次，总共扣了 0.00036，还剩 0.99964。照这个单价，日常开发调试绰绰有余，长上下文和多轮对话另算。

## 没测的，老实说

- 流式没测。stream=true 的事件格式对不对齐，我还没验证，智能体应用很多靠流式出字，这个得单独测。
- prompt caching 没验证。usage 里 cache 相关字段在，但实际能不能命中缓存、命中了怎么计费，没测。
- 其他模型没测。这次只测了 DeepSeek-V4-Flash，GLM 等模型在 /messages 下通不通、工具调用稳不稳，不知道。
- 决策模型没测。模型列表里还有 Clef、d3、d3-flash 三个决策模型，走的是另一个接口，这次没碰。

## 参考资料

- AMD Token Factory 控制台：https://developer.amd.com.cn/radeon/tokenfactory
- 上一篇：AMD Model API 免费调 DeepSeek / GLM 实测，https://modelscope.cn/posts/440514
- 活动帖：AMD × ModelScope 开发者激励计划 2.0，https://www.modelscope.cn/posts/437059
