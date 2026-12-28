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

## 效果示例（Codex `v2.0.0` 实测输出）

### 示例一：技术选型（PostgreSQL vs TiDB）

**问**：一个初创团队要做 SaaS 后端，目前只有 3 个工程师，数据库应该直接选 PostgreSQL 还是为了以后分库分表先上 TiDB？

> **结论，直接选 PostgreSQL，优先使用云托管版本。**  
> 逻辑：3 人团队最稀缺的资源是工程时间。分布式数据库的学习、调优与排障成本从第一天就存在，水平扩展的收益则取决于未来的业务规模。
>
> **业务增长并不必然导向分库分表。**  
> 逻辑：慢查询、索引缺失、连接池配置不当、锁竞争都可能造成性能瓶颈。即使换成 TiDB，这些问题依然存在，甚至还会引入分布式事务和网络通信的额外开销。
>
> **现在值得提前设计的是数据模型。**  
> 逻辑：多租户业务表统一引入 `tenant_id`，合理设计联合索引与租户内唯一约束，减少跨租户事务。未来需要按租户拆库时，数据边界已经明确。
>
> **补充，什么情况下值得直接选 TiDB？**  
> 逻辑：已有明确的业务合同或压测数据，证明近期写入负载将超出单个 PostgreSQL 主节点的经济扩容范围，且确实需要透明的水平扩展。
>
> **最终判断：为未来保留扩展能力，避免为未来预付复杂度。**

### 示例二：性能架构（同步短信网关改 MQ 异步）

**问**：高并发接口每次请求都同步调用第三方短信网关（平均耗时 400ms），导致接口 P99 飙到 2 秒。把短信发送改成消息队列异步解耦，能直接解决接口超时问题吗？

> **能直接消除短信网关的同步等待，但不能保证彻底解决接口超时。**  
> 逻辑：引入消息队列后，接口只需等待消息可靠入队，短信发送耗时从请求的关键路径中移除。
>
> **400ms 的平均耗时，完全可能放大成 2 秒的 P99。**  
> 逻辑：假设峰值为 1000 QPS，根据利特尔定律，平均有 400 个请求同时等待短信网关。线程池或连接池耗尽后，后续请求开始排队，尾延迟随之放大。
>
> **异步化转移了压力，并未消除压力。**  
> 逻辑：若消息生产速率为 1000 条/秒，消费能力仅为 800 条/秒，每分钟将积压 12000 条消息。接口恢复响应，短信送达延迟却会持续增长。
>
> **建议实施异步解耦，同时验证瓶颈归因。**  
> 逻辑：通过链路追踪拆解慢请求耗时，再用相同并发量对比改造前后的 P99、超时率及消息积压量，即可判断问题是否真正解决。
>
> 补充：若业务要求接口返回时必须确认短信发送成功，单纯的异步化无法满足该约束。

### 示例三：故障归因（数据库 CPU 飙升 vs Redis 升级）

**问**：今天上午数据库 CPU 突然从 20% 涨到 85%，刚好昨晚运维升级了 Redis 版本，可以判断是 Redis 升级导致的吗？

> **否定，不能据此判定 Redis 升级是根因。**  
> 逻辑：升级在先，CPU 飙升在后，只证明时间先后，无法证明因果关系。
>
> **Redis 升级存在导致数据库负载上升的可能。**  
> 逻辑：若升级引发缓存命中率下降或请求超时，就可能造成大量请求回源数据库，推高 CPU。
>
> **建议只做两项验证。**  
> 1. 对齐 Redis 命中率、超时率、数据库 QPS 与 CPU 的时间曲线。  
> 2. 在相同流量、配置和缓存状态下，对照测试新旧 Redis 版本。
>
> 逻辑：第一项验证负载传导链，第二项隔离版本变量。若新版稳定复现异常、旧版恢复正常，才有充分依据将根因指向版本升级。
