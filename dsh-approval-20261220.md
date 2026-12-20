# DeepSeek Harness 无人值守的坑：--approval-policy never 是拒绝一切，不是批准一切

> 阅读时间：约 4 分钟。
>
> TLDR：一句话：想让 DeepSeek Harness（dsh）无人值守跑任务，我顺手加了 `--approval-policy never`，以为 never 是"永远别问我"。结果它确实不问了——因为它把所有需要批准的操作全拒绝了。never 的意思是"永不询问"，不是"永远批准"。这篇讲这个坑长什么样、怎么绕，以及真正能无人值守的组合。

## 你将获得

- `--approval-policy never` 到底是什么意思，为什么直觉会读反
- dsh 0.2.2-rc.1 里没有 auto-approve 这回事，找它纯属白找
- 实测能无人值守的组合：`--permission-mode danger-full-access --approval-policy never`
- `workspace-write` 为什么会卡在 `pending_user_confirmation` 等人敲 y
- 这种"名字读反"的参数，接入前怎么用一个小任务验出来

---

## 先说场景：我想让它自己跑完

dsh 是 DeepSeek 开源的 agent harness，MIT，开发者预览阶段。我们在一台 Linux VM 上装的是 0.2.2-rc.1，npm 全局安装，`dsh headless "任务"` 就能在终端里派活。

headless 的意义就是无人值守：脚本里调用、定时任务里调用，没人坐在终端前面。所以派活之前我先找"自动批准"的开关——agent 写文件、跑命令都要批准的话，无人值守就无从谈起。

参数列表里正好有个 `--approval-policy`，取值里有 `never`。我的读法是：never = 永远别问我 = 全部放行。这读法听着很顺。顺到我直接就用了。

## 这是坑！我花了好久才解决

跑起来之后，任务没有报错退出，也没有卡住等输入，就是干不成事：凡是需要批准的操作，一律没执行。

查下来才明白：**`never` 修饰的是"询问"这个动作，不是"批准"这个结果。**approval policy 回答的问题是"要不要问用户"，never 就是永不询问。而不询问时怎么办？默认拒绝。所以 `--approval-policy never` 的完整语义是：不问，且拒绝一切需要批准的操作。

这其实是很多工具的通行设计：没人能回答的问题，就当答案是否。放在交互场景里很合理——宁可不做，不可乱做。但参数名只写了 never，没写 never 什么。读的人（我）自动把宾语补成了"批准"，实际宾语是"询问"。一个词，意思正好反过来。

顺带确认了一件事：**0.2.2-rc.1 里没有 auto-approve。**没有 `--yes`、没有 `--auto-approve`、没有"全部批准"这个档位。想找一个开关让它"问都不问直接干"，在这个版本里不存在。批准这件事被拆成了两个维度，你得自己拼。

## 两个维度：能干什么，和问不问

dsh 把权限拆成两件事：

- `--permission-mode`：agent 被允许干什么。`workspace-write` 是只能在工作区里写，`danger-full-access` 是全放开，名字里带 danger 不是吓唬人。
- `--approval-policy`：碰到需要批准的操作时，问不问用户。

无人值守的正确拼法是把两件事一起处理：权限给够，询问关掉。实测能用的组合是：

```bash
dsh headless --permission-mode danger-full-access --approval-policy never "你的任务"
```

小任务约 20 秒跑完，exit 0，全程没人敲键盘。逻辑是：`danger-full-access` 让操作本身不需要批准，`never` 保证万一还有什么要问的，也不会挂在那里等一个不存在的人——它会拒绝那一步，但任务主体能推进。

反过来，只给 `workspace-write` 不处理询问，就会卡在 `pending_user_confirmation` 状态，等人到终端敲 y。headless 场景里没人敲，它就一直 pending。表面上进程活着，实际上什么都没干——这种"假活"比直接报错难查得多，脚本里还不容易发现。

所以三档的实际效果是：

| 组合 | 结果 |
|---|---|
| 只加 `--approval-policy never` | 不问，拒绝一切需批准操作，任务干不成 |
| `workspace-write`，不关询问 | 卡 `pending_user_confirmation`，等人工敲 y |
| `danger-full-access` + `never` | 无人值守跑完，小任务约 20 秒 exit 0 |

## danger 不是白叫的，边界自己划

`danger-full-access` 的意思是 agent 能读写的范围不再限于工作区。无人值守加全权限，跑之前想清楚三件事：

1. **在哪台机器上跑。**我们是在一台专门的 VM 上跑，工作目录就是给它划的地盘。别在主力机上这么开。
2. **任务从哪来。**任务文本如果是外部输入拼出来的，全权限加无人值守等于把机器交给输入。自己写的固定任务才这么跑。
3. **跑完看结果。**exit 0 只说明进程正常结束，不说明它干对了。产物落盘、自己验一遍，再接进流水线。

这不是 dsh 的毛病，是这类工具的通例：无人值守的代价就是把批准环节从"运行时逐个问"换成"启动前一次想清"。想不清就别开全权限，宁可让它 pending 着等人。

## 接入前先拿小任务验参数语义

这次的教训可以推广：**凡是名字能读出两种意思的开关，先拿一个最小任务验，不要靠语感。**验法很便宜：给一个"在当前目录写一个文件，内容写 ok"的任务，分别试你打算用的参数组合，看文件到底写没写出来、进程退没退出、退出码是多少。三分钟的事，省掉后面排查"为什么任务跑了但什么都没发生"的半小时。

尤其是带 never / always / auto 这类词的参数，先问一句：never 的宾语是什么？是 never ask，还是 never allow？文档没写清的，就实测。dsh 还在开发者预览阶段，参数语义以后可能变，升级版本后这个小任务值得重跑一遍。

## 没测的，老实说

- 只在 0.2.2-rc.1 上测过，后续版本 approval policy 的取值和语义可能调整。
- 无人值守组合只验证了小任务（约 20 秒量级）；长任务里碰到需要批准的操作被 never 拒绝后，agent 是绕路还是放弃，没系统测过。
- `workspace-write` 卡 pending 是实测现象；有没有别的 permission-mode 档位能在限权的同时不卡，没逐个试。

## 参考资料

1. DeepSeek Harness 官方仓库：https://github.com/deepseek-ai/deepseek-harness
2. 官方文档站：https://deepseek-harness.github.io/deepseek-harness/
