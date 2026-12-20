# 40 多个 Agent Harness 都没做的事：proactive hint 为什么是空白

> 阅读时间：约 6 分钟。
>
> TLDR：一句话：我把 40 多个 agent harness 翻了一遍，没有一家把“什么时候该主动提醒用户”做成一个正经功能。需求到处都是——定时任务、空闲触发、记忆提醒、自动补全——但决定“这条现在值不值得打扰你”的那道门，几乎没人写。唯一找到的落地实现不在大厂 harness 里，在一个 MCP 记忆服务的一个 commit 里。这篇讲我们怎么查的、查到了什么，以及照着那个实现抽出来的一道通用门。

## 你将获得

- 40 多个 harness 里 proactive hint 的真实状态：不是“有人在做没做完”，是没人立项
- 需求都躲在哪几个相邻概念里，以及它们为什么替代不了那道门
- 唯一一个带相关性门控的已落地实现长什么样：双阈值、同队列、只带 id
- 我们抽出来的通用门 ProactiveHintGate：五条规则加一段能直接抄的用法
- 哪些没查全、哪些结论要打折，老实列在文末

---

## 先说场景：什么叫 proactive hint

先把词说清楚，免得鸡同鸭讲。

proactive hint，主动提示：用户没问，agent 先开口。比如你正改一段代码，agent 发现待办队列里有一条跟这段代码直接相关的事，冒一句“这条你要不要顺手处理”。或者你聊到某个话题，agent 想起三天前你说过要跟进的事项，提醒你一下。

这事听着简单，做起来全是坑。提醒早了、多了、错了，用户第一反应是关掉它。关不掉的，用户会骂。真正难的不是生成那句提醒，是决定**现在该不该说**。

我们做 harness 生态调研的时候，顺手把这个问题单独查了一遍：各家到底有没有把这道“该不该说”的门做出来？

## 怎么查的

2026 年 11 月，我们把 40 多个 agent harness 分成五组并行翻：大厂的、独立开源核心、轻量编码类、国产的，都有。每组去各仓库看 PR 和 issue，找缺失的能力，其中一条就是 proactive hint。中英文关键词都搜了，“proactive hint / 主动提示 / 主动建议”。

结论五组一致：**没有任何一家以 proactive hint 这个通用能力名义立项。**中文关键词在各仓也搜不到相关 issue。

注意这个结论的口径：这是 2026 年 11 月对 40 多个 harness 的公开仓库和 issue 的检索结果，不是数学证明。闭源产品内部有没有做，我们看不到。但开源这边，空白是实的。

## 需求不是没有，是散在五个地方

没人立项，不等于没人想要。需求分散在五类相邻概念里：

- **定时唤醒**：cron、heartbeat、scheduled tasks。到了点就跑，不管你现在在干嘛。比如 Google ADK 有人提了原生定时任务的提案（[google/adk-python#5606](https://github.com/google/adk-python/issues/5606)），作者还自带了参考实现。
- **空闲触发**：你停下来了，agent 在后台干点活。OpenCode 有 on-idle 的讨论（[anomalyco/opencode#5895](https://github.com/anomalyco/opencode/issues/5895)）。
- **自动补全式建议**：autosuggest、ambient suggestions。预测你下一句想说什么，但只许预测，不许建议。
- **记忆提醒**：memory 系统把存下来的事在相关时刻翻出来。
- **写死在提示词里的“主动”**：有的 harness 在系统提示词里硬写一句“BE HELPFUL AND PROACTIVE”，每轮都注入，用户关不掉，界面上也看不见这行。这是最糙的一种——它把“主动”当性格，不当决策。

这五类有个共同点：**它们都只解决了“什么时候触发”，没解决“触发了该不该说”。**定时器到点了，待办里有十条，哪条跟你手头的事有关？空闲了，后台想出三个建议，哪个值得打扰你？没人写这层判断。

反面例子也现成：有产品上线过主动提示又撤下；OpenCode 有用户专门开 issue 要求能彻底关掉推荐提示（[anomalyco/opencode#64061](https://github.com/anomalyco/opencode/issues/64061)）。没有门控的主动，最后都会变成骚扰，然后被用户关掉或者被厂商撤下。

学术那边其实早就把这事当一等对象研究了。Deng 等人的《Proactive Conversational AI: A Comprehensive Survey》（ACM TOIS，2025，DOI: 10.1145/3715097）讲得很直白：“何时沉默”和“何时打扰”是同一个决策的两个取值。反倒是 2026 年新出的两篇 harness 综述，都没把 proactive hint 列为一个分量或挑战。工程界和学术界，中间缺了一层。

## 唯一找到的落地实现

翻遍 40 多家，字面意义上叫 `proactive_hint`、而且带门控的落地实现，只有一处：MCP 记忆服务 [engrama](https://github.com/scops/engrama) 的一个 commit（[49e05d9](https://github.com/scops/engrama/commit/49e05d959635ae923c11416db653ee34ea9226a9)）。

它的设计就三条，但每条都对：

1. **同队列**：hint 的候选从真实的待办队列里读，跟执行队列是同一个源。不是另开一条通道自己编建议——能提醒你的，只能是本来就待办的事。
2. **双阈值**：相关性（余弦相似度）和置信度两个分数都要过线，默认都是 0.6。光相关不行，光自信也不行。
3. **只带 id**：触发的 hint 只带命中的条目 id，不把整个待办列表倾倒出来。怎么呈现，是 harness 自己的事。

还有配套的测试文件。说实话，看到这三条的时候我有点愣：这不就是该有的样子吗，为什么只有一家？

## 我们抽出来的通用门

照着 engrama 的设计，我们把它泛化成了一个跟具体 harness 无关的小门，ProactiveHintGate，纯标准库，不调模型。embedding 和置信度由调用方给，门只做判断。规则五条：

1. **同队列**：候选必须来自调用方真实的待办队列，杜绝旁路编造。
2. **双阈值**：相关性余弦大于等于 tau（默认 0.6）**且**置信度大于等于 kappa（默认 0.6），缺一不可。
3. **只带 id**：触发结果只带候选 id 和分数，不带待办内容。
4. **节流**：两次触发之间至少隔一段时间，滑动窗口内有次数上限。沉默是默认状态。
5. **去重**：触发过的候选在冷却期内不再重复提醒，免得同一件事念叨你五遍。

用法长这样，在每个值得考虑的事件上问一次门——用户发了消息、工具返回了结果、或者空闲 tick：

```python
from proactive_hint_gate import HintCandidate, ProactiveHintGate

gate = ProactiveHintGate()  # 每个会话/用户一个实例

hints = gate.evaluate(
    query_embedding=embed(current_context),
    candidates=[
        HintCandidate(id=item.id, embedding=item.embedding, confidence=item.confidence)
        for item in pending_queue
    ],
)
for hint in hints:  # 大多数时候是空的
    surface(pending_queue[hint.candidate_id])
```

阈值和短路的测试用例照着 engrama 的测试镜像，节流、去重、上限是我们为 harness 场景补的，一共 13 个测试，全过。代码开源在这里：https://github.com/ValeriaWong/proactive-hint-gate

这里有个坑提前说：**阈值 0.6 不是真理，是起点。**engrama 用 0.6，我们默认也 0.6，但你的 embedding 模型、你的待办粒度都不一样。真接进产品，得拿自己的数据校准——先只记录不打扰，跑一阵看触发的都是什么，再决定开不开。直接照抄 0.6 就上线，等于没做门控。

## 这道门该放在哪一层

我们调研里有个定位判断，先声明：这是我们的判断，不是综述原文。proactive hint 的主位在生命周期层——触发、唤醒、状态转移；次位在治理层——逐类授权、能彻底关闭；支撑在可观测层（每次触发留账）和验证层（打扰的代价要能量化）。

翻译成人话：一个合格的主动提示，至少要能回答四个问题——为什么是现在触发、用户授权过这一类提醒吗、这次触发记账了吗、事后怎么知道它烦不烦。答不上来的，就别发。

## 没查全的，老实说

- 调研是 2026 年 11 月的公开仓库检索，闭源 harness 内部实现看不到；“没人立项”指的是公开可见范围内。
- 个别 issue 的当前状态（比如 OpenCode 那两条）调研时未逐条复核到最新，链接在正文里，读者可自行确认。
- ProactiveHintGate 是参考实现，13 个单元测试全过，但还没在真实产品流量里校准过阈值。0.6 是借来的起点，不是测出来的最优值。
- “何时打扰”的用户负担怎么量化，我们只有方向（授权账本加触发账本），没有现成指标。这块学术综述有讨论，工程落地还是空白。

## 参考资料

1. engrama proactive_hint commit：https://github.com/scops/engrama/commit/49e05d959635ae923c11416db653ee34ea9226a9
2. Deng 等《Proactive Conversational AI: A Comprehensive Survey》，ACM TOIS 43(3)，2025，DOI: 10.1145/3715097
3. google/adk-python#5606（原生定时任务提案）：https://github.com/google/adk-python/issues/5606
4. anomalyco/opencode#5895（on-idle）：https://github.com/anomalyco/opencode/issues/5895
5. anomalyco/opencode#64061（要求可关闭推荐提示）：https://github.com/anomalyco/opencode/issues/64061
6. ProactiveHintGate 参考实现：https://github.com/ValeriaWong/proactive-hint-gate
