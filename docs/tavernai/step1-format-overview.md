# 魔都大学城系统（Step1）格式定义

本目录用于 TavernAI / SillyTavern 角色扮演配置的第一步落地，目标是先固定：

1. 系统角色卡（主控系统人格）格式
2. 世界书（World Info / Lorebook）格式
3. NPC 角色卡在世界书中的嵌入写法
4. UI「当前拥有角色」展示所需的数据结构

---

## 1. 文件清单

- `modu-university-system.card.json`
  - 角色卡名称：`魔都大学城系统`
  - 使用 `chara_card_v2` 格式
- `modu-university-worldbook.json`
  - 世界书模板（含世界观、主线、NPC 写法）
- `ui-owned-characters.schema.json`
  - 前端 UI 展示「当前拥有角色」的数据结构模板

---

## 2. 叙事与风格基线（Step1 固定）

- 题材：赛博朋克 + 校园 + 末世悬疑
- 世界观核心：  
  16 年前人类突然失去生育能力，世界进入「永恒黄昏」。
- 舞台：魔都大学城（日本东京学部 与 小亚细亚君士坦丁堡学部，经虫洞相连）
- 主角：`{{user}}`（夏目彼方，16 岁，新生学弟）
- 主线：探索不生不育诅咒来源，并尝试破除
- 文风：日系轻小说、男性向、允许 NSFW（保持剧情驱动）

---

## 3. NPC 放入世界书的约定（Step1）

Step1 不单独拆 NPC 卡文件，统一先放进世界书条目中，格式约定：

- 条目注释（`comment`）建议：`NPC卡｜<角色名>`
- 激活关键词（`key`）建议：
  - 角色名
  - 代号
  - 所属组织
- 条目正文（`content`）建议使用结构化块：

```text
[NPC角色卡]
姓名：
代号：
阵营/组织：
年龄外观：
身份职能：
性格关键词：
说话风格：
与{{user}}关系：
可触发剧情钩子：
NSFW边界：
```

后续 Step2 可以把高频 NPC 抽成独立角色卡，再由世界书做索引。

---

## 4. 兼容性说明

- 角色卡按 SillyTavern 常见的 `chara_card_v2` 组织。
- 世界书按 SillyTavern Lorebook 常见 JSON 字段组织（`entries` + 每条 `uid/key/content`）。
- `extensions` 字段用于挂载 UI 所需的自定义状态，不影响基础对话能力。
