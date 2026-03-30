---
name: abby-article-workflow
description: B2B公众号文章全流程生产技能。负责从需求输入到公众号发布的完整12步流程：需求转写、大纲、素材搜索、文章创作、审核、配图、排版、发布。适用于「无声2020」公众号及其他B2B营销内容生产。当用户说"写文章"、"写公众号"、"Abby写文"、"出一篇文章"、"发布公众号"、"文章生产"时触发。
---

# Abby 文章生产全流程

B2B公众号文章从需求到发布的完整工作流，12个步骤，涉及5个角色（Abby写作、Ada素材、Derek配图、Lerek排版、Alex审核发布）。

## 流程总览

```
1. 需求输入（T Sir语音 → Alex转写）
2. 写大纲（Abby）
3. 素材搜索（Ada）→ 返回Abby
4. 文章创作（Abby）
5. Alex审核（4项标准，不通过退回）
6. T Sir确认文章 + 配图风格
7. 配图分析（Alex）+ 生图（Derek）
8. 配图确认（发邮箱）
9. Lerek排版 + 重点标注
10. Alex二次审核
11. 发布公众号草稿
12. T Sir手动群发
```

## Step 1：需求输入

**负责人：** T Sir → Alex

- T Sir发语音 → Whisper转写 → 整理成文字需求
- 需求包含：主题、核心观点、目标读者
- **忠于原意**：T Sir的口述是原始素材，不反问基础信息，不自行发挥

## Step 2：写大纲

**负责人：** Abby

- 确定结构（推荐四段式：是什么→能干什么→不能干什么→要不要干）
- 列出每个章节的核心观点
- 标注需要素材支撑的地方
- **产出：** 文章大纲

## Step 3：素材搜索

**负责人：** Ada

Alex把大纲发给Ada → Ada搜索：
- 权威数据（Gartner、Forrester、艾瑞等）
- 权威观点（德鲁克、芒格等）
- 来源验证（确保链接可点击）

**规则：**
- 短文（<1500字）：1-2条素材
- 长文（3000+字）：3-5条素材
- **产出：** 素材+来源，返回给Abby

## Step 4：文章创作

**负责人：** Abby

写作规范：
- 长短句结合，有节奏感
- 开头制造冲击力（故事/数据/场景）
- **故事化写作**：具体人物/场景开头、对话描写、细节、比喻类比
- 场景化表达，不说抽象概念
- 字数按需求执行（默认短文800-1200字，特别说明3000+）

## Step 5：Alex审核

**负责人：** Alex

**4项审核标准：**

1. **深度** — 有独特观点/方法论？读者能带走什么？
2. **开头** — 第一段抓住人？制造焦虑/悬念？避免"随着...的发展"
3. **权威佐证** — 有数据/观点支撑论点？
4. **结构** — 四段式清晰？逻辑连贯？

不通过 → 退回Abby修改 → 循环直到通过

## Step 6：T Sir确认

- 文章内容OK？
- 配图风格偏好？（默认水墨水彩）

## Step 7：配图

**7a Alex分析（生图前必做）：**
1. 通读全文，标记值得生图的亮点
2. 分类：📊数据类 / 💡观点类
3. 评估平衡（数据图和观点图交替）
4. 标记插入位置
5. 输出配图清单

**7b Derek生图：**
- 模型：Gemini 2.5 Flash Image（2K+，中文不乱码）
- 封面图：2.35:1（公众号封面900x383）
- 内容图：1:1或16:9
- 提示词用英文，图片内容避免中文文字

## Step 8：配图确认

发邮件到T Sir邮箱确认配图效果。

## Step 9：Lerek排版

**排版规范（McKinsey/BCG风格）：**
- 二级标题：左侧3px橙色竖线（#FF6B35）
- 正文：15-16px，行高2.0
- 重点句子：加粗（橙色#e8740c）
- 配图：居中、圆角8px、灰色底框
- 文末：引导关注公众号

**红线：**
- ❌ 不修改文章任何文字
- ❌ 不调整段落顺序
- ❌ 不删减内容
- ✅ 只做视觉美化

## Step 10：Alex二次审核

- 文章完整无乱码？
- 配图在正确位置？
- 排版美观？重点标注清晰？

## Step 11：发布公众号

技术操作：
1. `get_access_token`
2. `upload_permanent_image` → 封面图 → `thumb_media_id`
3. `upload_content_image` → 每张内容图 → 微信URL
4. 构建HTML，配图用微信返回的URL
5. `json.dumps(ensure_ascii=False).encode('utf-8')` — **禁止Unicode转义**
6. `POST /cgi-bin/draft/add` → 创建草稿

**血泪教训：**
- ❌ HTML中不能出现`\uXXXX`
- ❌ 不能漏配图
- ✅ `ensure_ascii=False` + `.encode('utf-8')`

## Step 12：T Sir发布

订阅号API只能创建草稿，T Sir手动群发。

---

## 详细参考

- **写作规范：** 见 [references/writing-rules.md](references/writing-rules.md)
- **审核标准：** 见 [references/review-standards.md](references/review-standards.md)
- **配图规范：** 见 [references/illustration-guide.md](references/illustration-guide.md)
- **排版规范：** 见 [references/layout-guide.md](references/layout-guide.md)
- **发布脚本：** 见 [references/publish-guide.md](references/publish-guide.md)
- **操作手册：** 见 [references/operation-manual.md](references/operation-manual.md)

## 角色分工

| Step | 角色 | 职责 |
|------|------|------|
| 1 | Alex | 语音转写、整理需求、全流程调度 |
| 2-4 | Abby | 大纲、写作 |
| 3 | Ada | 素材搜索 |
| 5,10 | Alex | 审核 |
| 6 | T Sir | 确认 |
| 7 | Derek | 生图 |
| 9 | Lerek | 排版 |
| 11 | Alex | 发布 |

## 默认偏好

| 项目 | 偏好 |
|------|------|
| 公众号 | 无声2020（订阅号） |
| 邮箱 | yulei@scrmtech.com |
| 配图风格 | 水墨水彩 |
| 短文字数 | 800-1200字 |
| 长文字数 | 3000+字 |
| 文章来源 | T Sir语音口述，忠于原意 |
