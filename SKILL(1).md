---
name: "canteen-menu-extractor"
description: "查询字节食堂菜单（早/午/晚餐），通过 ByteCanteen API 获取结构化菜品数据。支持所有字节办公室楼宇，按餐厅/档口结构化输出，标注新品标签。当用户问\"今天吃什么\"、\"午饭有什么\"、\"午餐菜单\"、\"食堂今日推荐\"时使用。"
---

# canteen-menu-extractor

通过 ByteCanteen API 获取字节食堂菜单，返回结构化菜品数据，按餐厅/档口分组输出。支持所有字节办公室楼宇，开箱即用。

## ⚠️ 路径约定

> 本文档中所有脚本路径均**相对于本 SKILL.md 所在目录**。
> Agent 执行命令时，需将 `{{SKILL_DIR}}` 替换为 SKILL.md 文件的实际所在目录的绝对路径。
>
> 例如：若本文件位于 `/home/user/my-bot/skills/canteen/SKILL.md`，
> 则 `{{SKILL_DIR}}/scripts/fetch_menu.mjs` 应解析为
> `/home/user/my-bot/skills/canteen/scripts/fetch_menu.mjs`

## 前置依赖

- **菜单获取脚本**：`scripts/fetch_menu.mjs` — 调用 ByteCanteen API 获取菜单，支持搜索/添加/移除楼宇
- **存档管理脚本**：`scripts/archive_menu.mjs` — 存档、新品检测、历史查询
- **初始化脚本**：`scripts/setup.mjs` — 一键配置楼宇和 Session（首次使用必跑）
- **配置文件**：`config.json` — 楼宇列表、品牌档口、默认参数（所有配置集中管理）
- **环境变量**：`LARK_SESSION` — 从飞书网页 Cookie 中获取的 session 字段值

## 快速开始（2 步上手）

### 步骤 1：配置 Session + 自动检测楼宇

```bash
# 交互式引导配置（推荐首次使用，自动检测你的默认楼宇）
node {{SKILL_DIR}}/scripts/setup.mjs
```

或手动一条命令搞定：
```bash
# 自动检测你的默认楼宇并添加到配置（需先设置 LARK_SESSION）
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs default
```

> 💡 `default` 子命令利用 ByteCanteen 用户偏好 API，自动读取你在小程序中上次使用的楼宇，
> 无需手动搜索。只要你在 ByteCanteen 小程序中选过楼宇，就能自动检测。

### 步骤 2：获取菜单 + 新品检测

```bash
# 获取菜单
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs

# 新品检测与存档
node {{SKILL_DIR}}/scripts/archive_menu.mjs diff
node {{SKILL_DIR}}/scripts/archive_menu.mjs save
```

## 楼宇管理

所有楼宇信息从 `config.json` 读取，无需修改代码即可适配任意字节办公室。

> ⚠️ **所有涉及网络请求的子命令（`default`/`search`/`add`）都需要有效的 LARK_SESSION**。
> 如果未设置，脚本会返回 `LARK_SESSION 未设置` 错误。请先通过 `setup.mjs` 或环境变量配置。

### 自动检测默认楼宇（推荐首选）

```bash
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs default
```

**原理**：调用 ByteCanteen 用户偏好 API（`/user/v1/preferences?key=CURRENT_BUILDING_KEY`），读取你在 ByteCanteen 小程序中上次选择的楼宇，自动添加到配置。

> 💡 **`default` 只能检测你最近使用的那一个楼宇**。如果你常去多个楼宇，需要额外通过 `search` + `add` 添加。

**输出示例**：
```json
{
  "action": "default",
  "status": "ok",
  "building": {
    "key": "上海新江湾广场T2a",
    "mdmCode": "MDBD00000827",
    "name": "上海新江湾广场T2a",
    "city": "上海",
    "campus": "新江湾"
  },
  "totalBuildings": 1,
  "hint": "已自动检测并添加默认楼宇，现在可以直接获取菜单了"
}
```

**适用场景**：只要你在 ByteCanteen 小程序中选过楼宇，就能零配置开始使用。

### 搜索楼宇

```bash
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs search <关键词>
```

**关键词可以是**：城市名（北京、上海、深圳）、园区名（方恒、新江湾、盈都）、楼栋名（T2a、A1）

**输出示例**：
```json
{
  "action": "search",
  "keyword": "北京方恒",
  "count": 3,
  "buildings": [
    { "mdmCode": "MDBD00000xxx", "name": "北京方恒时尚中心A座", "city": "北京", "campus": "方恒" },
    { "mdmCode": "MDBD00000yyy", "name": "北京方恒时尚中心B座", "city": "北京", "campus": "方恒" }
  ]
}
```

### 添加楼宇

```bash
# 默认添加搜索结果第 1 个
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs add 北京方恒

# 指定添加搜索结果第 N 个（从 0 开始）
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs add 北京方恒 --index 1
```

### 移除楼宇

```bash
node {{SKILL_DIR}}/scripts/fetch_menu.mjs remove <key>
```

### 查看已配置楼宇

```bash
node {{SKILL_DIR}}/scripts/fetch_menu.mjs list
```

## 交互流程

### 步骤 1：获取菜单数据

运行 `scripts/fetch_menu.mjs` 脚本，一次性获取所有已配置楼宇的结构化菜单数据：

```bash
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs [日期] [餐段]
```

**参数说明**：
- `日期`：可选，格式 `YYYY-MM-DD`，默认今天
- `餐段`：可选，`breakfast` / `lunch` / `dinner`，默认读取 config.json 中的 `defaults.meal`（默认 dinner）

**示例**：
```bash
# 获取今日晚餐
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs

# 获取指定日期午餐
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs 2026-04-16 lunch
```

**输出格式**（JSON，同时写入 `menu_data.json`）：
```json
{
  "date": "2026-04-16",
  "meal": "dinner",
  "restaurants": {
    "T2a": {
      "restaurant": "T2a",
      "buildingName": "上海新江湾广场T2a",
      "mealTimeName": "晚餐",
      "startTime": "18:00:00",
      "endTime": "20:00:00",
      "sites": [
        {
          "siteLabel": "3层现炒自选餐",
          "isBrand": false,
          "categories": [
            { "typeName": "主荤", "dishes": ["芥末蒜蓉焗虾", "干锅肥肠"], "folded": 0 },
            { "typeName": "半荤", "dishes": ["小炒香干"], "folded": 1 }
          ]
        }
      ]
    }
  }
}
```

**错误情况**：
- 某楼宇菜单未发布：`{ "restaurant": "xxx", "hidden": true, "reason": "菜单走丢了" }`
- LARK_SESSION 过期：脚本返回 `{"error": "mina login failed: ..."}`，需重新获取 session
- 未配置楼宇：脚本返回 `{"error": "config.json 中没有配置任何楼宇"}`

### 步骤 2：新品检测与存档

使用 `scripts/archive_menu.mjs` 完成新品检测和数据存档。脚本直接读取步骤 1 生成的 `menu_data.json`。

#### 2a. 新品检测
```bash
node {{SKILL_DIR}}/scripts/archive_menu.mjs diff [--lookback 7]
```

**输出示例**：
```json
{
  "action": "diff",
  "date": "2026-04-16",
  "meal": "晚餐",
  "lookbackDays": 7,
  "historicalCount": 409,
  "todayCount": 232,
  "newCount": 59,
  "newDishes": [
    { "name": "芥末蒜蓉焗虾", "stall": "T2a 3层现炒自选餐", "category": "主荤" }
  ]
}
```

- `newDishes` 中的菜品在输出中用 🆕 标签突出
- `historicalCount` 为 0 时表示暂无历史数据，所有菜品均视为首次出现

#### 2b. 存档今日菜品
```bash
node {{SKILL_DIR}}/scripts/archive_menu.mjs save
```

#### 2c. 历史查询（用户交互模式）
```bash
# 按菜品名搜索
node {{SKILL_DIR}}/scripts/archive_menu.mjs query --dish "酸菜鱼" --days 30

# 按档口过滤
node {{SKILL_DIR}}/scripts/archive_menu.mjs query --stall "棒约翰" --days 7

# 查询指定日期
node {{SKILL_DIR}}/scripts/archive_menu.mjs query --date 2026-04-14 --meal lunch
```

### 步骤 3：结构化输出

## ⚠️ 飞书卡片严格限制（必须遵守）

| 限制项 | 值 | 违规后果 |
|--------|-----|---------|
| 卡片 JSON 大小 | **≤ 30KB** | 卡片发送失败 |
| 表格数量 | **≤ 2 个** | 报 230099 错误 |

### 输出策略：精简推荐 + 交互追问

菜单数据量大，全量输出信息过载。采用「先推荐、再追问」的两段式输出。

#### 第一段：精简推荐卡片

每个楼宇只挑选 **3-5 个推荐档口**（新品/特色优先），每个档口展示 2-3 道推荐菜，末尾追问引导交互。

**挑选规则**：
1. 🆕 新品档口优先入选
2. 特色/人气档口优先（如自选餐、酸菜鱼、麻辣烫等选择多的档口）
3. 每个楼宇覆盖不同楼层，避免全挤在一层

**格式规则**：
- 每个档口单独一行：`楼层 档口名：菜品1、菜品2`
- 禁止按楼层合并档口，禁止只列档口名不列菜品
- 禁止使用表格

**示例**：
```markdown
## 🍽️ 今日午餐（4月16日）

📍 T2a — 午餐 12:00-14:00
3层 现炒自选餐：🆕 芥末蒜蓉焗虾、干锅肥肠、湖南小炒鸡
5层 川湘一品：🆕 小炒虎皮猪蹄擂饭、泡椒牛肉猪肚锅
6层 乡厨自选餐：蒜蓉虾、手工皮蛋肉丸、香酥鸡腿
7层 江浙印象：🆕 黄焖鸡、春笋韭香炒牛肉

📍 北京方恒A座 — 午餐 12:00-14:00
3层 自选餐：🆕 红烧狮子头、糖醋里脊
4层 面食窗口：牛肉拉面、炸酱面

---
🆕 今日新品 53 道 | 💬 回复楼宇名查看完整菜单，或告诉我你想吃什么口味～
```

#### 第二段：追问回复（用户追问时触发）

当用户回复楼宇名或指定口味/楼层时，展示该楼宇的完整菜单：

```markdown
📋 T2a 完整午餐菜单

3层 现炒自选餐：🆕 芥末蒜蓉焗虾、干锅肥肠、湖南小炒鸡 +13道
3层 巧厨娘好食汇：油渣萝卜干炒饭
3层 简卡轻食：咖喱牛肉、椒麻鸡腿肉 | 素菜7道
4层 粤港烧腊：烤鸭拼叉烧饭、烤鸭拼卤鹅饭、叉烧拼卤鹅饭
...（共24个档口）
```

完整菜单格式规则：
- 每个档口单独一行，最多展示 3 道菜（品牌档口 2 道），超出显示 `+N道`
- 素菜/主食/杂粮/汤类只显示数量，如 `素菜7道`
- 新品用 🆕 标注

### ⛔ 绝对禁止的格式
- **禁止按楼层合并档口**
- **禁止只列档口名不列菜品**
- **禁止使用表格展示**
- **禁止每个档口展示超过 3 道菜**

## Cron 定时任务模式

当本 Skill 被 cron 定时任务调用时，以下规则适用：
**Cron 模式的核心原则：用最少的调用完成任务，避免超时。**

### 必须执行的步骤（3 次脚本调用 + 1 次发送）
```bash
# 1. 获取菜单
LARK_SESSION="$LARK_SESSION" node {{SKILL_DIR}}/scripts/fetch_menu.mjs

# 2. 新品检测
node {{SKILL_DIR}}/scripts/archive_menu.mjs diff

# 3. 存档
node {{SKILL_DIR}}/scripts/archive_menu.mjs save

# 4. 格式化输出并发送卡片（精简推荐模式）
```

Cron 模式只发送精简推荐卡片，不发送完整菜单。

## LARK_SESSION 获取与更新

`LARK_SESSION` 是飞书网页 Cookie 中的 `session` 字段值，用于 ByteCanteen API 认证。

### 读取优先级

脚本按以下顺序读取 LARK_SESSION：
1. **`.session.json` 文件**（优先）— 路径：`{{SKILL_DIR}}/.session.json`
2. **环境变量 `LARK_SESSION`**（兜底）

### 获取步骤

1. 打开飞书网页版（https://feishu.cn）
2. F12 打开开发者工具
3. Application → Cookies → 找到名为 `session` 的条目
4. 复制其 Value 值

### 通过对话更新 Session（推荐）

用户在聊天中发送新的 session 值时，Agent 使用 `write_file` 工具写入 `.session.json`：

```json
{
  "session": "用户提供的session值",
  "updatedAt": 1713273600000
}
```

写入后下次执行脚本自动生效，无需重启服务。

**文件路径**：`{{SKILL_DIR}}/.session.json`

### 注意事项

- Session 有效期约 7 天，过期需重新获取
- ByteCanteen token 缓存在 `.token.json`，有效期约 24 小时
- 如果脚本返回 `mina login failed`，说明 session 已过期，需要用户重新提供

## config.json 配置说明

所有配置集中在 `config.json`，无需修改代码。

**最小化模板**（可直接复制使用，楼宇通过命令管理，无需手写）：
```json
{
  "version": 1,
  "buildings": [],
  "brandStalls": ["棒约翰", "KFC", "肯德基", "KPRO", "肯律"],
  "summaryOnlyTypes": ["素菜", "主食", "杂粮", "咸汤", "甜汤", "风味小吃", "小吃", "凉菜", "饮品", "饮料"],
  "defaults": { "meal": "dinner", "lookbackDays": 7, "maxDishesPerStall": 3, "maxBrandDishes": 2 }
}
```

**完整示例**（含楼宇数据）：

```json
{
  "version": 1,
  "buildings": [
    {
      "key": "T2a",
      "mdmCode": "MDBD00000827",
      "name": "上海新江湾广场T2a",
      "city": "上海",
      "campus": "新江湾"
    }
  ],
  "brandStalls": ["棒约翰", "KFC", "肯德基", "KPRO", "肯律"],
  "summaryOnlyTypes": ["素菜", "主食", "杂粮", "咸汤", "甜汤", "风味小吃", "小吃", "凉菜", "饮品", "饮料"],
  "defaults": {
    "meal": "dinner",
    "lookbackDays": 7,
    "maxDishesPerStall": 3,
    "maxBrandDishes": 2
  }
}
```

| 字段 | 说明 |
|------|------|
| `buildings` | 楼宇列表，通过 search/add 命令管理，也可手动编辑 |
| `brandStalls` | 品牌档口关键词列表，匹配到的档口展示更少菜品 |
| `summaryOnlyTypes` | 只显示数量的菜品分类（素菜、主食等） |
| `defaults.meal` | 默认餐段 |
| `defaults.lookbackDays` | 新品检测回溯天数 |
| `defaults.maxDishesPerStall` | 普通档口最多展示菜品数 |
| `defaults.maxBrandDishes` | 品牌档口最多展示菜品数 |

## 错误处理

| 错误信息 | 解决方案 |
|----------|----------|
| `mina login failed` | LARK_SESSION 过期，请用户提供新的 session 值，然后用 `write_file` 写入 `.session.json` |
| `菜单走丢了` | 该楼宇今日菜单尚未发布，标注"📋 菜单暂未发布" |
| `获取失败` | API 调用异常，检查网络连接和 session 有效性 |
| `config.json 不存在` | 运行 `setup.mjs` 或手动创建配置文件 |
| `没有配置任何楼宇` | 运行 `fetch_menu.mjs search <关键词>` 搜索并添加楼宇 |

## ⛔ 执行检查清单（输出前必须逐项确认）

| # | 检查项 | 通过标准 |
|---|--------|---------|
| 1 | 脚本执行成功 | `fetch_menu.mjs` 返回有效 JSON，无 error 字段 |
| 2 | 至少 1 个楼宇有数据 | restaurants 中至少 1 个返回了 sites 数据 |
| 3 | 每个档口单独一行且有菜品 | 不允许按楼层合并档口，不允许只列档口名 |
| 4 | 精简模式每个楼宇 ≤ 5 个档口 | 完整模式每个档口 ≤ 3 道菜 |
| 5 | 新品已标注 🆕 | 通过 archive_menu.mjs diff 检测的新品已标注 |
| 6 | 末尾有追问引导 | 提示用户可回复查看详细菜单或指定口味 |
