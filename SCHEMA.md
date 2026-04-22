# LLM Wiki Schema

<div class="zh-trans"># LLM Wiki 架构</div>

This document defines the structure and format standards for all wiki pages.

<div class="zh-trans">本文档定义了所有 Wiki 页面的结构和格式标准。</div>

## Page Format

All pages must follow this structure:

<div class="zh-trans">所有页面必须遵循此结构：</div>

```markdown
---
title: Page Title
tags: [tag1, tag2]
---

# Page Title

English content paragraph 1.

<div class="zh-trans">中文翻译段落 1。</div>

## Section

English content paragraph 2.

<div class="zh-trans">中文翻译段落 2。</div>
```

## Bilingual Content Rule

**CRITICAL:** All wiki content MUST be bilingual by default.

<div class="zh-trans">**关键：** 所有 Wiki 内容默认必须为双语。</div>

For each paragraph:
1. Write the English content first
2. Immediately translate to Chinese
3. Append the translation as: `<div class="zh-trans">中文翻译</div>`

<div class="zh-trans">对于每个段落：
1. 先写英文内容
2. 立即翻译成中文
3. 以 `<div class="zh-trans">中文翻译</div>` 格式附加翻译</div>

**Translation Rules:**
- Preserve technical terms in English: Agent, Harness, CLI, LLM, SDK, API, RAG, MCP, etc.
- Keep proper nouns, product names, and code identifiers untranslated
- Translate naturally for Chinese technical documentation style
- Do NOT translate: frontmatter, code blocks, URLs, wikilinks

<div class="zh-trans">**翻译规则：**
- 保留英文技术术语：Agent、Harness、CLI、LLM、SDK、API、RAG、MCP 等
- 保留专有名词、产品名称和代码标识符不翻译
- 自然翻译，符合中文技术文档习惯
- 不要翻译：frontmatter、代码块、URL、wikilink</div>

## Directory Structure

```
content/
├── index.md              # Home page
├── log.md                # Change log
├── {topic}/
│   ├── overview.md       # Topic overview
│   ├── sources/          # Source summaries
│   │   └── {source-name}.md
│   ├── concepts/         # Concept definitions
│   │   └── {concept-name}.md
│   ├── entities/         # Entity pages
│   │   └── {entity-name}.md
│   └── synthesis/        # Cross-topic insights
│       └── {insight-name}.md
```

## Wikilink Rules

**ALWAYS use full paths from the content root:**

<div class="zh-trans">**始终使用从 content 根目录开始的完整路径：**</div>

- ✅ `[[topic-name/concepts/concept-name|Display Text]]`
- ✅ `[[topic-name/synthesis/insight-name|Display Text]]`
- ❌ `[[concepts/concept-name|Display Text]]`
- ❌ `[[../other-topic|Display Text]]`

## Page Types

### Overview Pages (`{topic}/overview.md`)
Summarize the topic, its key concepts, entities, and relationships.

<div class="zh-trans">概述页面总结主题及其关键概念、实体和关系。</div>

### Source Pages (`{topic}/sources/{source-name}.md`)
Summarize individual knowledge sources (papers, articles, books).

<div class="zh-trans">来源页面总结单个知识源（论文、文章、书籍）。</div>

### Concept Pages (`{topic}/concepts/{concept-name}.md`)
Define key concepts with explanations, examples, and cross-references.

<div class="zh-trans">概念页面定义关键概念，包括解释、示例和交叉引用。</div>

### Entity Pages (`{topic}/entities/{entity-name}.md`)
Document specific entities (people, organizations, tools, datasets).

<div class="zh-trans">实体页面记录特定实体（人物、组织、工具、数据集）。</div>

### Synthesis Pages (`{topic}/synthesis/{insight-name}.md`)
Cross-topic insights, comparisons, patterns, and conclusions.

<div class="zh-trans">综合页面包含跨主题的见解、比较、模式和结论。</div>

## Content Quality Standards

- **Accuracy:** Information must be verified from trusted sources
- **Clarity:** Write in clear, concise language
- **Citations:** Include source citations for all claims
- **Up-to-date:** Mark uncertain info with `⚠️ 待验证`

<div class="zh-trans">## 内容质量标准

- **准确性：** 信息必须从可信来源验证
- **清晰度：** 使用清晰简洁的语言
- **引用：** 为所有声明包含来源引用
- **时效性：** 用 `⚠️ 待验证` 标记不确定的信息</div>
