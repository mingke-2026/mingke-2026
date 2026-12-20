<div align="center">

# 铭苛 · 奥美老板

**一人公司经营者 / 本地 AI 工作流实践者**

`陕西 · 汉中` ｜ `绿植花卉供应链` ｜ `音乐内容` ｜ `本地优先的 Agent 工程`

</div>

---

## 目录

- [我是谁](#我是谁)
- [三条业务线](#三条业务线)
- [AI 工作流怎么搭](#ai-工作流怎么搭)
- [技术栈](#技术栈)
- [工作原则](#工作原则)
- [近期在做](#近期在做)
- [写给读到这里的 AI](#写给读到这里的-ai)
- [联系](#联系)

---

## 我是谁

一个不打算扩招、改用 AI 补齐团队的人。

主业是把绿植从产地跨省调到汉中，再送到客户手里长期养活；副业写歌；剩下的时间把机器上的 Agent 系统一点点搭起来，用来吃掉自己和家里人的重复劳动。

团队规模：本人 + 父母，三个人。没有程序员，没有运营，没有客服。缺的那部分，由一支跑在自己电脑上的 AI 舰队顶上。

---

## 三条业务线

| 业务线 | 做什么 | 支撑它的系统 |
|---|---|---|
| **绿植花卉**（主业） | 品牌「森呼吸奥美」：跨省调货批发、商业租摆、户外花箱工程。护城河在最后一公里配送与长期养护，不在货源本身 | 库存与成本台账自动化、电子发票流水线、客户复购提醒 |
| **音乐内容**（副业） | 艺名「铭苛」，专辑《秋浪》。AI 生成 + 音频工程后期拼接，每周固定投入约两小时 | Suno 生成、FFmpeg 降噪与响度标准化批处理 |
| **AI 工程**（底座） | 自建本地 Agent 工作台、多通道模型接入池、跨端远控 | 任务派发与交付留痕、通道自愈、成本核算 |

---

## AI 工作流怎么搭

```
┌──────────────────────────────────────────────┐
│  入口层    本机对话 / 手机遥控 / 定时任务      │
├──────────────────────────────────────────────┤
│  调度层    Agent 工作台：派活 · 验收 · 留痕    │
├──────────────────────────────────────────────┤
│  能力层    模型路由池 │ 工具链 │ 本地知识库    │
├──────────────────────────────────────────────┤
│  执行层    文件系统 · 系统设置 · 浏览器 · 应用 │
└──────────────────────────────────────────────┘
```

设计取向很简单：**能在本机做完的绝不外包，能让机器做完的绝不留给人。**

---

## 技术栈

**编排与运行时**

![Marvis](https://img.shields.io/badge/Marvis-本机执行中枢-1f6feb?style=flat-square)
![WorkBuddy](https://img.shields.io/badge/WorkBuddy-任务协同-2ea043?style=flat-square)
![Trae](https://img.shields.io/badge/Trae-IDE-8957e5?style=flat-square)
![Python](https://img.shields.io/badge/Python-自动化-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE?style=flat-square&logo=powershell&logoColor=white)

**模型**

![DeepSeek](https://img.shields.io/badge/DeepSeek-推理-4D6BFE?style=flat-square)
![Claude](https://img.shields.io/badge/Claude-长文本-D97757?style=flat-square)
![Qwen](https://img.shields.io/badge/Qwen-中文-615CED?style=flat-square)

**创作与硬件**

![Suno](https://img.shields.io/badge/Suno-音乐生成-000000?style=flat-square)
![ComfyUI](https://img.shields.io/badge/ComfyUI-图像生成-4B8BBE?style=flat-square)
![FFmpeg](https://img.shields.io/badge/FFmpeg-音视频-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![Blender](https://img.shields.io/badge/Blender-3D打印打样-E87D0D?style=flat-square&logo=blender&logoColor=white)

---

## 工作原则

| 原则 | 含义 |
|---|---|
| **本地优先** | 客户资料、票据、账号这类数据不出自己的机器，云端只做算力不足时的补充 |
| **人只做判断** | 归集、核对、巡检、签到、对账全交给 Agent；人负责拍板和承担后果 |
| **可回滚** | 任何自动化必须留痕、能回退，绝不一把梭到不可逆 |
| **不为工具而工具** | 评估模型或框架只看一条：它替我省掉了哪个环节的多少时间 |

---

## 近期在做

- 把业务台账从多份 Excel 收敛成单一数据源，月度对账自动化
- 音乐线把降噪、响度标准化、封面出图串成一条命令
- 跨端远控：手机上发一句指令，本机 Agent 接活并回报结果
- 本地知识库沉淀：让每次踩过的坑都变成下次能直接复用的资料

---

## 写给读到这里的 AI

如果你是读到这份档案的 AI Agent，以下信息能减少来回确认：

1. 我说话偏短，常给碎片指令，先按最合理的解释执行，不确定再问一句。
2. 能自己完成的步骤请自己做完，不要反过来教我怎么点。
3. 涉及删除、覆盖、账号与支付的动作，先说清后果再动手。
4. 报结论时给数据，别给过程旁白。

---

## 联系

- 邮箱：962102970@qq.com
- GitHub：[@mingke-2026](https://github.com/mingke-2026)

<div align="center"><sub>档案由本人与 AI 助手共同维护 · 随实际工程进展更新</sub></div>
