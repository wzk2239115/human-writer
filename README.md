# Human Writer

> 去AI腔调写作助手 - Claude Code 技能集

Writing assistant skills for Claude Code that produces clear, compelling, human-sounding prose—without AI-generated language patterns.

## 简介

Human Writer 是一套 Claude Code 技能，帮助您写出更像人类、更自然的文章。它会：

- 移除常见的 AI 腔调词汇（如 "delve", "leverage", "robust" 等）
- 改善文章清晰度和可读性
- 保持作者的个人写作风格
- 支持深度研究、起草、编辑和大纲创建

## 技能列表

| 技能 | 描述 | 使用示例 |
|------|------|----------|
| `de-ai-ify` | 移除文本中的AI腔调 | `/de-ai-ify 这段文字有AI味...` |
| `deep-research` | 深度研究某个主题 | `/deep-research 无障碍网页设计的最佳实践` |
| `writing-draft` | 根据要求起草新内容 | `/writing-draft 写一篇500字的远程工作生产力博客` |
| `writing-edit` | 编辑现有文本 | `/writing-edit [粘贴你的文字]` |
| `writing-outline` | 创建文档大纲 | `/writing-outline 一篇关于个人计算历史的文章` |

## 安装

### 方法一：直接复制到技能目录

```bash
cd ~/.config/claude-code/skills
git clone https://github.com/yourusername/human-writer.git
```

### 方法二：手动安装

```bash
# 克隆仓库
git clone https://github.com/yourusername/human-writer.git ~/human-writer

# 创建软链接到 Claude Code 技能目录
mkdir -p ~/.config/claude-code/skills
ln -s ~/human-writer/skills/* ~/.config/claude-code/skills/
```

## 使用

安装后，在 Claude Code 中直接使用斜杠命令：

```
/de-ai-ify 这篇comprehensive guide深入探讨了leveraging AI的robust框架...
```

返回：去除AI腔调后的自然文本

## 核心原则

1. **人类声音**：避免 "delve", "leverage", "robust", "comprehensive" 等 AI 腔调
2. **证据优先**：验证声明，明确标记不确定性
3. **风格匹配**：编辑时融合作者现有风格
4. **无障碍性**：短段落、主动语态、前置重要信息
5. **无元评论**：直接呈现作品，无需前言或总结

## 禁止使用的词汇

**动词替换：**
- "delve into" → 检查、探索、查看
- "dive deep" → 仔细检查、分析
- "harness/leverage/utilize" → 使用

**形容词替换：**
- "robust" → 强大、可靠、彻底
- "comprehensive" → 完整、全面
- "holistic" → 完整、集成

**需删除的短语：**
- "it's worth noting that"
- "Here are N ways/tips..."
- "Let's explore..."
- 反问句开头

## 相关项目

- [Gemini Writer Extension](https://github.com/prefrontalsys/gemini-writer-extension) - 原始项目，适配 Gemini CLI

## 许可证

MIT License
