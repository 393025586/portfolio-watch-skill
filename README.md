# Portfolio Watch Skill

一个可复用的 Portfolio Watch Playbook 生成器（Alva Skill）。用户一句话（"盯下我的
NVDA、TSLA、AAPL，有大事提醒我"）生成一个个性化的、持续运行的监控 Playbook：
偏好评测 → 宏观-行业-公司三层仪表盘（按仓位加权）→ 有准入与排序规则的
Telegram Alert（Web 端同步留痕）。

**线上 Demo**（由本 Skill 生成，界面 + Alert 全链路已验证）：
<https://alva.ai/u/shangguanfuhao1994/playbooks/nvda-tsla-aapl-watch>

## 文件结构

```
portfolio-watch-skill/
├── SKILL.md                    # 核心：方法论 + 面向 Alva 平台的构建指令（v3）
├── THINKING.md                 # 一页纸：设计思路（交付物 3）
├── README.md                   # 本文件
├── reference/
│   ├── built-playbook/         # Demo Playbook 的真实产物（证据 + 参考实现）
│   │   ├── feed-signals.js     #   快车道：三层量化信号引擎（云端 jagent JS）
│   │   ├── feed-pulse.js       #   慢车道：情绪聚合 + 每日摘要
│   │   ├── index.html          #   仪表盘（Alva 设计系统，lint 0 错误）
│   │   ├── playbook-README.md  #   Playbook 的 README（方法、公式、盲区）
│   │   ├── screenshot.png      #   正式发布页截图
│   │   └── archive-v2-feed.js  #   v2 单层信号引擎（存档）
│   └── monitor.py              # 公司层信号逻辑的本地 Python 原型（离线验证用）
└── archive/
    └── SKILL-v1-local-runner.md  # v1 本地文件架构（存档，见演进脉络）
```

## 使用方式

前置：本地 agent 已安装 Alva 官方 skill（`npx skills add
https://github.com/alva-ai/skills`），`alva` CLI 已登录，Telegram 已在
<https://alva.ai/settings> 绑定（未绑定则降级为 Web 通知）。

1. 把本文件夹放入 `~/.agents/skills/portfolio-watch/`（与 alva skill 并排）。
2. 新开会话，说出你的需求，例如：
   - `盯下我的 NVDA、TSLA、AAPL，有大事提醒我`
   - `watch BTC ETH SOL, I trade intraday, weights 50/30/20`
3. Skill 先做一轮偏好评测（缺什么问什么，只问一次，拒答用默认值），
   然后自动完成：数据覆盖验证 → 校准 → 双车道 Feed → 仪表盘 → 发布 →
   推送链路验证，最后交付分享链接。

## 方法论速览

- **偏好评测**：风险偏好 → Alert 门槛（2/4 · 3/5 · 4/6）；交易频次 → 节奏与
  长短期视野配比；持仓占比 → 布局与排序权重。存入 Alva 记忆，跨会话复用。
- **校准**：所有阈值来自标的自身分布（ATR20 / 20 日 σ），每次运行重算。
- **三层信号**：宏观（VIX、2Y/10Y、指数、金油的 σ 异动）、行业（板块 ETF
  的 ATR 异动、对 SPY 背离、200 日线周期穿越）、公司（量价、关键位、背离）。
- **排序**：`priority = 影响面(3/2/1) × 仓位敞口 × 强度`。
- **准入**：个性化门槛 · 噪音聚合（KOL 观点 → 多空比，聚合指标位移才准入）·
  时效保鲜（冷却过期 / 非当日宏观不告警 / 48h 日历窗）· 宁缺毋滥
  （静默哨兵 + 摘要直说 "Nothing important happened"）。
- **留痕**：推送与 Web 端 Alert Trail 读同一份 Feed 记录。

## 验证记录（2026-07-11）

- 仪表盘 lint：`alva lint playbook` 0 错误 0 警告
- 推送投递：`alva notification-history` 中 telegram `status: sent`
  （启动确认 + 收盘摘要两类消息均验证）
- 公开读取：两条 Feed 匿名 HTTP 200
- 校准实例：NVDA "大事" ≥ 4.8% · TSLA ≥ 7.0% · AAPL ≥ 4.0%（1.5×ATR20）；
  NVDA +4.5% 单日被正确判为 WATCH 不推送

## 已知边界

- Free tier：新闻/社交接口为 Pro 档，NEWS 信号显式降级（写入 Playbook README
  盲区）；1 个 Playbook 配额，重复调用原地更新。
- 托管分享页剥掉深链参数（实测），落点由 priority 排序结构性保证。
- 平台发布流程以实测为准：`automation publish → feed set-visibility`；
  automation 变更需删除重建（详见 SKILL.md Phase 7）。
