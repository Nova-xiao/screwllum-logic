# screwllum-logic

一个受「螺丝咕姆」启发的 Agent Skill：要求模型在输出每一条结论、判断或建议后，必须紧跟一句 **`逻辑：……`** 暴露其底层推导过程，并禁止同义反复与空泛形容词，从而倒逼模型整理思路、减少拍脑袋式回答。

兼容 **Antigravity**、**Claude Code** 和 **OpenAI Codex CLI**。

## 核心机制

- **一结论，一逻辑**：凡涉及判断、归因、方案推荐、架构设计或决策权衡，每条论断后紧跟 `逻辑：……`。
- **反伪逻辑护栏**：禁止“因为更好/更优雅”等空泛说辞或同义反复，必须给出事实前提、因果链条或代价对比。
- **先证伪，再立论**：推导无法闭环时禁止圆谎，主动降级为 `存疑：` 并指出缺失前提。
- **实用边界**：代码内部与简单寒暄不强行套用，避免干扰代码执行与信息密度。

## 安装方式

### Antigravity

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.gemini/config/skills/screwllum-logic
```

### Claude Code

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.claude/skills/screwllum-logic
```

手动调用：`/screwllum-logic`

### OpenAI Codex CLI

```bash
git clone https://github.com/Nova-xiao/screwllum-logic.git ~/.agents/skills/screwllum-logic
```

手动调用：`$screwllum-logic`

### 多工具共享同一份配置（推荐）

先克隆到任意一个目录（例如 `~/.gemini/config/skills/screwllum-logic`），再用软链接同步给其余工具：

```bash
mkdir -p ~/.claude/skills ~/.agents/skills
ln -s ~/.gemini/config/skills/screwllum-logic ~/.claude/skills/screwllum-logic
ln -s ~/.gemini/config/skills/screwllum-logic ~/.agents/skills/screwllum-logic
```

## 效果示例

> 肯定，建议将此处的递归实现重构为显式栈的迭代实现。  
> **逻辑：** 当前输入树的深度不受控且存在退化为链表的可能；在默认调用栈深度有限的运行环境中，递归深度与节点数呈线性增长，会直接触发栈溢出，而将状态迁移至堆内存的显式栈可将空间上限从受限的调用栈转移至可用堆内存。
>
> **推论：** 请先确认输入数据的最大深度约束；若无硬性上限，则按迭代方案修改。
