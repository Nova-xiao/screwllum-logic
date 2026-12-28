# 螺丝咕姆逻辑（screwllum-logic）`v2.0.0`

<p align="center">
  <img src="./assets/mark.svg" alt="螺丝咕姆逻辑图标" width="96" />
</p>

一个受「螺丝咕姆」启发的跨平台 Agent Skill & Codex 插件：要求模型在输出每条关键结论、归因或建议后，紧跟一句 **`逻辑：……`**（英文 `Logic:`）给出可核验的依据，区分事实与假设，并在证据不足时给出最小验证步骤。

兼容 **Codex（插件市场 & Skill）**、**Antigravity** 和 **Claude Code**。

## 仓库结构

```text
.
├── .codex-plugin/
│   └── plugin.json                     # Codex 插件清单（v2.0.0）
├── assets/
│   └── mark.svg                        # 插件图标
├── skills/
│   └── screwllum-logic/
│       ├── SKILL.md                    # 技能正文（Codex 插件入口）
│       └── agents/
│           └── openai.yaml             # Codex UI 元数据与默认提示词
├── SKILL.md                            # 根目录同步副本（便于直接 clone 为单技能）
└── README.md
```

## 核心机制

- **紧凑演绎链**：默认以 3–5 组「论断 + 逻辑」线性推进，采用高密度对话体，拒绝多级报告大纲、装饰图示与凑字数表格。
- **一论断，一逻辑**：每条判断紧跟 1–2 句 `逻辑：……`，直接给出事实、算式、机制或约束，禁止同义反复与空泛形容词。
- **杜绝防御性废话**：禁止前提复读（写过「假设/估算」不再补「以上仅为估算，实际需压测」）与免责垫话，仅在核心命题缺证据时使用「存疑/否定」，边界条件用单句 `补充：` 点明翻转条件。

## 安装方式

### 1. Codex 插件（本地个人市场）

将本仓库克隆到 `~/.codex/plugins/screwllum`：

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.codex/plugins/screwllum
```

并在 `~/.agents/plugins/marketplace.json` 中注册该插件（`path: "./.codex/plugins/screwllum"`），即可在 Codex 中通过 `$screwllum:screwllum-logic` 调用。

### 2. Codex CLI（单 Skill 方式）

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.agents/skills/screwllum-logic
```

手动调用：`$screwllum-logic`

### 3. Antigravity

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.gemini/config/skills/screwllum-logic
```

### 4. Claude Code

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.claude/skills/screwllum-logic
```

手动调用：`/screwllum-logic`

## 效果示例

> 用户问：「加缓存后，单次测试从每秒 800 个请求升到 1,000 个。可以认定缓存带来了 25% 提升吗？」
>
> 肯定，这两次测量的吞吐量相差 25%。  
> 逻辑：以原值为基准，(1,000 − 800) ÷ 800 = 25%。
>
> 存疑，目前还无法把这 25% 全部归因于缓存。  
> 逻辑：每种配置只有一次测量，且未说明并发数和请求分布是否相同，这些因素也会影响吞吐量。
>
> 建议固定并发数和请求序列，在相同预热条件下交替开关缓存，重复测量吞吐量和命中率。  
> 逻辑：若开启缓存后的增幅持续超过同一配置下的波动，且确有缓存命中，缓存改善吞吐量的解释就有了更强的支持。
