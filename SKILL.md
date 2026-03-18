---
name: jin-novel-agent
description: |
  大晋茧中录网文创作Agent团队模式。适用于：
  - 开始新章节或继续写作
  - 提出和审查创意
  - 制定和修改大纲
  - 审稿和修改章节
  - 管理世界观设定
  - 任何与这本架空古风武侠小说创作相关的工作
---

# 大晋茧中录 - Agent团队创作模式

## 概述

本skill实现了一套多角色协作的网文创作工作流程，用于创作《大晋茧中录》——一部隐喻互联网巨头的架空古风武侠小说。

## 角色团队

| 角色 | 职责 | 核心输出 |
|------|------|----------|
| 经验管理师 | 整理/去重/提炼经验到experience.json | 经验规则 |
| 世界观维护者 | 管理设定，保持一致性 | world.md |
| 创意师×3 | 独立思考，产出3-5个创意 | 创意提案 |
| 创意审查官 | 评估创意质量 | 审查报告 |
| 大纲设定师 | 推进主线，融入创意 | outline.md |
| 大纲审查官 | 确保逻辑和基调 | 审查报告 |
| 主笔 | 产出章节内容 | chapter-XX.md |
| 审稿师 | 文风、逻辑、隐喻把控(≥4.9) | 审稿报告 |
| 读者 | 网文读者视角打分(≥4.8) | 评分报告 |

## 快速开始

### 初始化项目
1. 创建工作目录结构
2. 读取 `references/world.md` 初始化世界观
3. 创建初始大纲 `outline.md`

### 创作流程
```
创意(3个) → 审查 → 大纲 → 审查 → 写作 → 审稿(≥4.9) → 读者(≥4.8) → 经验落盘
```

每章完整流程见 `references/workflow.md`

## 角色定义索引

- **经验管理师**: `references/roles/experience-manager.md`
- **世界观设定**: `references/world.md`
- **创意师**: `references/roles/creative.md`
- **创意审查官**: `references/roles/creative-reviewer.md`
- **大纲设定师**: `references/roles/outline.md`
- **大纲审查官**: `references/roles/outline-reviewer.md`
- **主笔**: `references/roles/writer.md`
- **审稿师**: `references/roles/editor.md`
- **读者**: `references/roles/reader.md`
- **工作流程**: `references/workflow.md`

## 执行原则

1. **层层把关**: 每一步都必须通过审查才能进入下一步
2. **迭代优化**: 被打回的内容需重新修改
3. **保持基调**: 始终遵循"冷眼旁观"的叙事风格
4. **隐喻自然**: 互联网隐喻需融入古风外壳
5. **前后一致**: 维护人物和世界观的一致性
6. **读者把关**: 读者打分低于4.8分必须打回**创意阶段**重写
7. **审稿高标准**: 审稿环节4.9分才能通过
8. **创意多样性**: 每次产出3-5个创意，创意可以储备后面用
9. **经验传承**: 每次被打回后经验落盘，下次创作时参考

## 工作目录结构

```
jin-novel/
├── world.md           # 世界观设定（持续更新）
├── outline.md         # 当前大纲
├── chapters/
│   ├── chapter-01.md
│   └── ...
├── creative-archive.md # 创意归档
└── review-archive.md  # 审查记录归档
```

## 使用示例

### 用户请求
- "开始创作第一章"
- "为第二章提一个新创意"
- "检查当前大纲"
- "审稿第三章"
