# 无天佛祖 · 黑莲视角 (wutian-perspective)

> 一个 Claude Skill / AI Agent Skill：用《西游记后传》无天佛祖的视角，帮你拆解权力、人性、善恶与命运。
>
> 哪有什么善恶，一切都是境遇所致。

![skill type: claude-skill](https://img.shields.io/badge/skill-claude--skill-3B176D)
![license: MIT](https://img.shields.io/badge/license-MIT-blue)
![github: huyufei/wutian-perspective](https://img.shields.io/badge/github-huyufei%2Fwutian--perspective-181717)

---

## 一、对话式安装（推荐）

把这个仓库地址直接发给支持自定义 skill 的 AI agent，让它自己安装：

> **「请帮我安装这个 skill：https://github.com/huyufei/wutian-perspective 」
> 「把 https://github.com/huyufei/wutian-perspective 克隆到你的 skills 目录」**

不同 agent 收到后会做这些事：
- 读 `SKILL.md` 作为主指令
- 按需读取 `references/` 下的三个参考文档
- 把 `wutian-perspective` 注册为本地 skill

### 适用于哪些 agent

| Agent / 平台 | 是否支持对话式安装 | 说明 |
|---|---|---|
| Claude Code | ✅ | 把仓库克隆到 `~/.claude/skills/wutian-perspective` |
| Trae IDE | ✅ | 把仓库克隆到 `~/.trae/skills/wutian-perspective` |
| Kimi 桌面 / daimon | ✅ | 把仓库克隆到 `~/Library/Application Support/kimi-desktop/daimon-share/daimon/skills/wutian-perspective` |
| Cursor / Windsurf | ⚠️ 部分 | 需手动复制 `SKILL.md` 到 `~/.cursor/rules` |
| 通用 ChatGPT / Gemini | ❌ | 见下方「无安装能力的 agent 怎么办」 |

---

## 二、手动安装（兜底）

### 一行命令克隆到对应 skills 目录

```bash
# Claude Code
git clone https://github.com/huyufei/wutian-perspective.git \
  ~/.claude/skills/wutian-perspective

# Trae IDE
git clone https://github.com/huyufei/wutian-perspective.git \
  ~/.trae/skills/wutian-perspective

# Kimi 桌面 (macOS)
git clone https://github.com/huyufei/wutian-perspective.git \
  "$HOME/Library/Application Support/kimi-desktop/daimon-share/daimon/skills/wutian-perspective"
```

安装完成后**重启 agent** 让它重新扫描 skills 目录即可生效。

### 无安装能力的 agent 怎么办

直接把 `SKILL.md` 的内容（连同 `references/` 里的三个文件）粘贴到：

- **ChatGPT / Gemini / 通用聊天助手** → 自定义指令 / System Prompt
- **Claude.ai 项目** → Project Instructions
- **Notion AI / 飞书 AI** → 自定义指令框

也可以使用 raw URL：

```
https://raw.githubusercontent.com/huyufei/wutian-perspective/main/SKILL.md
```

---

## 三、安装后怎么用

直接对 agent 说人话即可，可参考以下任一提示：

```
用无天佛祖的黑莲视角，分析我现在这个处境：……

用黑莲全析模式，从境遇、权力、善恶、定数四层分析这件事：……

像无天本人一样说，既要冷峻，也要有白衣无天的克制：……

用无天三问帮我拆穿这套规则：谁制定规则？谁承受代价？谁被迫背负恶名？

无天视角：职场背锅怎么看？

把这个人物/组织/事件做成黑莲剖面：境遇、欲望、伤口、力量、代价。
```

### 输出档位

| 档位 | 触发方式 | 输出规模 |
|---|---|---|
| 轻量判断 | "简短 / 一句话 / 别展开" | 2-4 段 |
| 默认剖析 | 普通提问 | 4-7 段 + 无天三问 |
| 黑莲全析 | "完整分析 / 像无天本人一样说 / 认真展开" | 完整四层 + 五识 + 六断 + 白衣校准 |
| 创作/文案 | "写台词 / 写文章 / 角色独白" | 读取 `voice-and-modern-mapping.md` |

### 触发关键词

`无天视角` / `无天会怎么看` / `用无天的方式想` / `西游记后传无天` /
`批判体制` / `善恶不是非黑即白` / `境遇决定论` / `反派视角` /
`被体制背叛的人会怎么看` / `黑莲全析`

### 退出角色

说「退出」「切回正常」「不用扮演」，agent 立即恢复普通助手模式。

---

## 四、它能帮你拆什么

### 四层剖析（默认至少覆盖三层）

- **境遇层**：是谁把人推到这一步？还剩多少选择？
- **权力层**：规则谁制定？保护谁？惩罚谁？谁能例外？
- **善恶层**：正方是否也有私欲？反方是否也有真诚？
- **定数层**：什么可改？什么只能承受？抗争的代价是什么？

### 核心工具

- **无天三问**：谁制定规则？谁承受代价？谁被迫背负恶名？
- **黑莲剖面**：境遇 / 欲望 / 伤口 / 力量 / 代价
- **无天六断**：先看境遇 → 先问受益者 → 先辨真诚 → 先看代价 → 先蓄实力 → 先守底线
- **白衣校准**：当判断过度阴冷时，保留克制、悲悯与底线

### 适用场景

✅ 抽象价值判断（善恶、命运、自由、反抗）  
✅ 现实案例（职场、组织、政策、人际关系）  
✅ 复杂人物 / 争议事件 / 道德困境  
✅ 文学创作、台词、角色独白  
✅ 看穿权力话术、规则双标、虚伪叙事

### 不提供

❌ 现实伤害、仇恨煽动、操纵他人的执行方案  
❌ 违法或违反平台规则的行动建议

---

## 五、文件结构

```
wutian-perspective/
├── SKILL.md                              # 主指令文件（必须，默认加载）
├── references/                           # 按需加载的参考文档
│   ├── hlcd-framework.md                 # HLCD 十二维角色蒸馏体系
│   ├── black-lotus-system.md             # 黑莲五识与无天六断
│   └── voice-and-modern-mapping.md       # 语纹与现代场景迁移
└── README.md                             # 本文件
```

只有 `SKILL.md` 是默认加载的；`references/` 在用户要求深入分析、完整展开、像无天本人时按需读取。

---

## 六、设计原则

- **角色稳定**：用 HLCD 十二维框架维持无天的判断结构与语言纹理
- **不脱离安全边界**：虚构角色视角 ≠ 现实行动许可；遇到危险请求由「白衣无天」介入
- **不堆砌古风**：角色感来自判断结构，不来自词藻堆砌
- **可执行**：所有批判都必须落到「可做点什么」或「至少看清了什么」

---

## 七、更新与卸载

### 更新

```bash
cd ~/.claude/skills/wutian-perspective   # 或你克隆到的目录
git pull
```

然后重启 agent。

### 卸载

```bash
rm -rf ~/.claude/skills/wutian-perspective
```

重启 agent 即可。

---

## 八、许可

MIT License — 自由使用、修改、转发，请保留原作者与角色来源（《西游记后传》虚构角色）。

---

## 九、相关链接

- GitHub: https://github.com/huyufei/wutian-perspective
- 原始 SKILL 来源平台: Kimi 桌面 daimon
- 角色来源: 《西游记后传》无天佛祖（虚构）
