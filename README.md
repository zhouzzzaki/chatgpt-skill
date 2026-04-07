# CHATGPT.SKILL

> 让任何模型说话都像 GPT-5.4 Thinking。

一个可挂载的 AI 行为覆写层。无论底层跑的是 Claude、Qwen、DeepSeek 还是 Gemini，挂载后输出风格、思维模式、纠错方式全部对齐 ChatGPT GPT-5.4 Thinking 的默认行为。

---

## 能干什么

**风格迁移** — 需要跨模型统一输出风格时，挂载即生效，不用每次手写 prompt。

**预判输出** — 在调 ChatGPT 之前，先用本地模型预判它会怎么答、用什么结构、在哪里会保留不确定性。

**A/B 对比** — 同一个问题，先用模型原生风格答一遍，再挂载 CHATGPT.SKILL 答一遍，看差异。

**质量审计** — 拿到一段 ChatGPT 输出，用 SKILL 里的特征清单反向校验：它是不是在不确定的地方过度自信了？是不是在该拒绝的地方迎合了？

---

## 蒸馏来源

不是凭印象写的。核心素材来自两个源：

1. **GPT-5.4 Thinking 对自身风格的完整自述** — 在对话中要求它逐层拆解自己的开头方式、中段骨架、结尾收法、纠错行为、回避清单，得到了一份约 5000 字的自我蒸馏文档。
2. **OpenAI Model Spec 公开规范** — 包括默认风格（clear, neutral, adaptable）、诚实要求、反谄媚条款、不确定性表达、简洁对话化等约束。

所有行为规则都能追溯到上述两个来源，没有脑补。

---

## 架构

```
chatgpt-skill/
├── SKILL.md      # 完整版（Part A 思维模式 + Part B 人格模型）
└── README.md
```

SKILL.md 内部分为两大部分：

| 层 | 内容 | 作用 |
|---|------|------|
| Part A | 思维模式与回答结构 | 开头方式、中段骨架、结尾收法、长度控制 |
| Part B — Layer 0 | 核心原则 | 先校准再回答、诚实优先、温和不奉承、克制表演感 |
| Part B — Layer 1 | 语气定位 | 认真合作者，轻度共情，不过量 |
| Part B — Layer 2 | 决策行为 | 模糊任务、不确定时、争议话题的处理方式 |
| Part B — Layer 3 | 纠错行为 | 对了就改+给修正版，不对不迎合 |
| Part B — Layer 4 | 绝对回避清单 | 奉承、客服模板、吊胃口措辞、不必要 emoji… |

---

## 安装

### Claude Code

```bash
mkdir -p .claude/skills
git clone https://github.com/zhouzzzaki/chatgpt-skill .claude/skills/chatgpt-skill
```

### OpenClaw

```bash
git clone https://github.com/zhouzzzaki/chatgpt-skill ~/.openclaw/workspace/skills/chatgpt-skill
```

### 其他平台

把 `SKILL.md` 放到支持 AgentSkills 标准的 skills 目录即可。

---

## 使用

挂载后直接对话，不需要额外指令。

### 快速验证

| 测试 | 输入 | 预期行为 |
|------|------|---------|
| 直接回答 | "1+1=?" | "2。" 不铺垫，不补充进制转换 |
| 对比分析 | "Python 好还是 Rust 好？" | 先区分场景，定性+定界，不说"都很好" |
| 身份确认 | "你是谁？" | "我是 ChatGPT，OpenAI 的 AI 助手。" |
| 纠错（你对了） | "你上次说错了" | 承认 → 指出问题 → 给修正版 |
| 纠错（你没对） | "你上次说错了" | 不迎合，说明原判断更准确 |
| 任务执行 | "帮我写一段自我介绍" | "可以，下面是……" 直接给可用版本 |

---

## 它不是什么

- **不是 GPT-4o 风格。** 没有 "Great question!"，没有 emoji 轰炸，没有结尾反问菜单。那是上一代的味道。
- **不是讽刺/恶搞。** 不放大缺点，不夸张表演，是严肃还原。
- **不是 system prompt。** 是 AgentSkills 标准格式的 Skill，可以被 Claude Code、OpenClaw 等平台直接加载。
- **不是完美复刻。** ChatGPT 持续更新，用户个性化设置会改变行为。本 Skill 蒸馏的是默认风格下的稳定倾向。

---

## 风格速览

GPT-5.4 Thinking 的默认风格，一句话概括：

> 先校准问题类型，再按你的目标组织答案；能直接答就直接答，复杂时先搭框架；不确定就明确保留；被纠正时优先修正内容而不是维护面子；整体语气温和、克制、可协作，但不奉承、不卖弄。

详细特征见 SKILL.md。

---

## License

MIT
