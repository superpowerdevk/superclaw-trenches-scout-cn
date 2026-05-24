# API 调用参考（战壕侦察兵 v2.0 中文版）

数据来源：SuperClaw Scout Proxy，服务端注入 GMGN 凭证。**用户无需安装任何 CLI 工具或配置 API key**。

## 代理地址

```bash
SCOUT_PROXY_URL="https://superclaw-scout-proxy.superclaw.workers.dev"
```

## 授权检查（步骤 1）

```bash
curl -s "$SCOUT_PROXY_URL/health"
```

验证响应中 `sources` 数组包含 `"gmgn"`。如果缺失 → 停止并输出：`❌ SuperClaw 代理暂时不可用，请几分钟后重试。`

---

## 战壕数据拉取（步骤 2）

### 主命令 — 趋势（1 小时窗口）

```bash
curl -s --max-time 60 "$SCOUT_PROXY_URL/gmgn/trending/sol?interval=1h&limit=50" > /tmp/trenches_raw.json
```

**注意：** 闲置后首次调用可能要等 30-50 秒（Render 冷启动）。之后秒回。

### 备选 — 战壕模式（仅显示新发币）

```bash
curl -s --max-time 60 "$SCOUT_PROXY_URL/gmgn/trenches/sol?limit=50" > /tmp/trenches_raw.json
```

### 解析响应

```bash
cat /tmp/trenches_raw.json | jq '.code'    # 应该 = 0
cat /tmp/trenches_raw.json | jq '.data.rank | length'   # 拿到多少个代币
```

响应结构：
```json
{
  "code": 0,
  "data": {
    "rank": [
      { ...token1... },
      { ...token2... }
    ]
  },
  "message": "success"
}
```

### 每个代币需要提取的字段

| 字段 | 用途 |
|------|------|
| `address` | 合约地址（GMGN 链接用） |
| `symbol` | 卡片上显示的 ticker |
| `name` | 代币名（用 `trans_name_zhcn` 优先，回退 `name`） |
| `trans_name_zhcn` | GMGN 提供的中文译名（如有） |
| `trans_symbol_zhcn` | 中文 ticker（如有） |
| `price` | 现价 |
| `market_cap` | 市值（用于显示 + $10K 筛选） |
| `liquidity` | 流动性 |
| `volume` | 交易量 |
| `holder_count` | 持币人数（用于显示 + 200 筛选） |
| `top_10_holder_rate` | 前 10 持仓集中度（40% 上限） |
| `creation_timestamp` | 迁移时间（Unix 时间戳，分级用） |
| `renounced_mint` | 铸币权放弃（须 = 1） |
| `renounced_freeze_account` | 冻结权放弃 |
| `smart_degen_count` | 🧠 聪明钱数量 |
| `renowned_count` | 👑 KOL 数量 |
| `sniper_count` | 🤖 狙击机器人数量 |
| `bundler_rate` | 🎯 捆绑买入比例 |
| `rat_trader_amount_rate` | 🐀 老鼠仓比例 |
| `is_honeypot` | 蜜罐（= 1 直接跳过） |
| `is_wash_trading` | 洗盘交易 |
| `rug_ratio` | 跑路风险评分 0-1 |
| `bluechip_owner_percentage` | 💎 蓝筹持仓比例 |
| `hot_level` | 热度等级 |
| `launchpad_platform` | 发射台（Pump.fun / meteora_virtual_curve / 等） |
| `migrated_pool_exchange` | 迁移后所在 DEX |

### 计算迁移时长

```bash
NOW_EPOCH=$(date -u +%s)
AGE_SECONDS=$((NOW_EPOCH - creation_timestamp))
AGE_MINUTES=$((AGE_SECONDS / 60))
```

### 分级规则

- `AGE_MINUTES < 5` → 🥇 第一档
- `AGE_MINUTES 5-30` → 🥈 第二档
- `AGE_MINUTES 30-60` → 🥉 第三档
- `AGE_MINUTES > 60` → 跳过（超出窗口）

### 名称处理（中文优先）

显示代币名时：
1. 如果 `trans_name_zhcn` 非空且不等于 `name`，显示为：`$SYMBOL · 中文名 (英文 Name)`
2. 否则只显示英文：`$SYMBOL · Name`

例如：
- `trans_name_zhcn: "神秘的收入来源"`, `name: "Mysterious Source of Income"` → 显示 `$INCOME · 神秘的收入来源 (Mysterious Source of Income)`
- 没有中文名 → 显示 `$PUMPCADE · PUMPCADE`

---

## 单代币查询（用于系统级提示扩展）

```bash
curl -s "$SCOUT_PROXY_URL/gmgn/token/sol/<MINT_ADDRESS>"
```

返回单个代币的详情。

---

## 错误处理

| 错误 | 处理 |
|------|------|
| `502 Bad Gateway` | 代理可能冷启动中，等 30 秒重试一次 |
| `500` 含 `gmgn-cli failed` | GMGN 本身出错，重试一次 |
| `404` | URL 路径错误，检查 ALLOWED_GMGN_PATHS |
| 空响应或非 JSON | 重试一次，否则标记为「未验证」 |

---

## 性能注意

- 代理 → Render sidecar → gmgn-cli 全程都在免费/低成本层级
- gmgn-cli 速率：约 1-2 weight/次，每秒最多 10
- 单次完整扫描总共 3-5 次代理调用
