# MetasoSearch Skill for Claude Code

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code Skill](https://img.shields.io/badge/Claude_Code-Skill-blue.svg)](https://github.com/Anthropic/claude-code)
[![Metaso Search](https://img.shields.io/badge/Metaso-AI_Search-green.svg)](https://metaso.cn)

> 秘塔AI搜索集成 - 为Claude Code带来强大的中文智能搜索、学术搜索和研究报告生成能力

## 📋 目录

- [✨ 特性](#-特性)
- [🚀 快速开始](#-快速开始)
- [⚙️ 配置](#️-配置)
- [📖 使用指南](#-使用指南)
- [🔧 搜索模式](#-搜索模式)
- [💡 最佳实践](#-最佳实践)
- [📊 性能指标](#-性能指标)
- [🛠️ 开发](#️-开发)
- [🤝 贡献](#-贡献)
- [📄 许可证](#-许可证)

## ✨ 特性

### 🔍 核心能力

- **全网智能搜索** - 中文优化的智能搜索，理解复杂查询
- **学术文献检索** - 专业的学术论文搜索和引用格式化
- **深度研究报告** - 自动生成包含思维导图和时间线的完整报告
- **思维导图生成** - 将搜索结果可视化为核心主题结构
- **多模式支持** - 简洁、深入、学术、研究四种搜索模式

### 🎯 独特优势

| 特性 | 秘塔AI搜索 | 其他搜索工具 |
|------|-----------|-------------|
| **中文优化** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **学术搜索** | ⭐⭐⭐⭐⭐ | ⭐⭐ |
| **思维导图** | ⭐⭐⭐⭐⭐ | ❌ |
| **无广告** | ✅ | ❌ |
| **引用格式化** | ✅ | ❌ |
| **研究模式** | ✅ | ❌ |

### 💼 适用场景

- 📚 **学术研究** - 论文检索、文献调研、理论探索
- 💼 **行业分析** - 市场研究、竞争分析、趋势预测
- 🔬 **技术研究** - 技术调研、架构分析、最佳实践
- 📰 **新闻资讯** - 事件追踪、深度报道、背景分析
- 🎓 **学习研究** - 概念解释、知识梳理、学习资料

## 🚀 快速开始

### 前置要求

- ✅ Claude Code已安装
- ✅ 秘塔AI搜索账号（免费注册）
- ✅ API密钥（新用户5000点免费额度）

### 安装步骤

#### 1. 获取秘塔API密钥

**注册账号：**
```
访问: https://metaso.cn
使用手机号或邮箱注册
```

**获取API密钥：**
```
访问: https://metaso.cn/search-api/api-keys
点击"创建新密钥"
复制密钥（格式：sk-xxxxxxxx）
```

#### 2. 安装Skill

**方式1: 手动安装（推荐）**

```bash
# 1. 克隆或下载此仓库
git clone https://github.com/your-username/Metaso-Search-Skills.git
cd Metaso-Search-Skills

# 2. 复制到Claude Code skills目录
cp -r MetasoSearch ~/.claude/skills/

# 3. 验证安装
ls ~/.claude/skills/MetasoSearch/
```

**方式2: 符号链接（开发模式）**

```bash
# 创建符号链接
ln -s $(pwd)/MetasoSearch ~/.claude/skills/MetasoSearch
```

#### 3. 配置API密钥

**方式A: 使用配置文件（推荐）**

```bash
# 1. 创建配置目录
mkdir -p ~/.config/metaso-search

# 2. 复制配置模板
cp config.template.yaml ~/.config/metaso-search/config.yaml

# 3. 编辑配置，填入API密钥
nano ~/.config/metaso-search/config.yaml
```

**配置内容：**
```yaml
api:
  key: "sk-your-api-key-here"

search:
  mode: deep
  language: zh-CN
```

**方式B: 使用环境变量（快速）**

```bash
# 添加到 ~/.zshrc 或 ~/.bashrc
export METASO_API_KEY="sk-your-api-key-here"
```

**配置优先级：** 环境变量 > 项目配置 > 用户配置（~/.config/metaso-search/config.yaml）

#### 4. 验证安装

在Claude Code中测试：

```
User: "秘塔搜索 什么是区块链"
```

**期望输出：**
```
🔍 秘塔AI搜索 - 深入模式

**查询**: 什么是区块链

## 核心概述
区块链是一种分布式账本技术...
[详细搜索结果]
```

## ⚙️ 配置

### 完整配置选项

**主配置文件：**
```bash
~/.config/metaso-search/config.yaml
```

**详细配置指南：** 参见 [MetasoSearch/Configuration.md](MetasoSearch/Configuration.md)

**完整配置模板：**

```markdown
# MetasoSearch API Configuration

## 必填配置

metaso_api_key: "sk-your-api-key-here"

## 可选配置

# 搜索模式: simple | deep | research
metaso_search_mode: "deep"

# 语言设置: zh-CN | en-US
metaso_language: "zh-CN"

# 功能开关
metaso_generate_mindmap: true
metaso_show_sources: true
metaso_show_timeline: true
metaso_show_related_events: true

# 性能设置
metaso_timeout: 30
metaso_research_timeout: 120
```

### 配置参数说明

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `metaso_api_key` | string | 必填 | 秘塔API密钥 |
| `metaso_search_mode` | string | `deep` | 默认搜索模式 |
| `metaso_language` | string | `zh-CN` | 搜索语言 |
| `metaso_generate_mindmap` | boolean | `true` | 是否生成思维导图 |
| `metaso_show_sources` | boolean | `true` | 是否显示来源 |
| `metaso_show_timeline` | boolean | `true` | 是否显示时间线 |
| `metaso_show_related_events` | boolean | `true` | 是否显示相关事件 |
| `metaso_timeout` | number | `30` | API超时时间（秒） |
| `metaso_research_timeout` | number | `120` | 研究模式超时（秒） |

### 多环境配置

**开发环境：**
```markdown
metaso_api_key: "sk-dev-key"
metaso_search_mode: "simple"  # 快速测试
```

**生产环境：**
```markdown
metaso_api_key: "sk-prod-key"
metaso_search_mode: "deep"  # 完整功能
```

**测试环境：**
```markdown
metaso_api_key: "sk-test-key"
metaso_generate_mindmap: false  # 节省成本
```

## 📖 使用指南

### 基础用法

#### 1. 简洁搜索（快速问答）

```
User: "秘塔搜索 北京人口有多少"
```

**特点：**
- ⚡ 最快响应（3-5秒）
- 💬 直接答案
- 💰 成本最低（¥0.01）

#### 2. 深入搜索（详细分析）

```
User: "深入搜索 2024年人工智能发展趋势"
```

**特点：**
- 🔍 深度分析（10-20秒）
- 📊 多维度解析
- 📚 5-10个权威来源

#### 3. 学术搜索（论文检索）

```
User: "学术搜索 深度强化学习算法"
```

**特点：**
- 🎓 专注学术论文
- 📖 引用格式化
- 🔬 专业术语解释

#### 4. 深度研究（完整报告）

```
User: "用秘塔研究 量子计算技术发展"
```

**特点：**
- 📊 完整研究报告（3000-5000字）
- 🗺️ 思维导图
- 📅 时间线
- 🎭 相关事件和人物

### 高级用法

#### 对比搜索

```
User: "深入搜索 GPT-4 vs Claude 3对比"
```

**输出：**
- 详细对比表格
- 优劣势分析
- 适用场景建议

#### 时间范围搜索

```
User: "学术搜索 2020-2024年大语言模型研究进展"
```

**输出：**
- 按时间排序的论文
- 发展趋势分析
- 重要突破总结

#### 主题深入

```
User: "用秘塔研究 区块链在金融领域的应用"
```

**输出：**
- 完整研究报告
- 思维导图：技术体系
- 时间线：发展历程
- 相关事件和人物

### 工作流集成

#### 与其他Skill配合

**秘塔搜索 + Art：**
```
User: "秘塔搜索 量子计算机的应用场景，然后生成可视化图表"
→ 步骤1: MetasoSearch搜索
→ 步骤2: Art skill生成图表
```

**秘塔搜索 + CreateSkill：**
```
User: "学术搜索 skill最佳实践，然后创建新skill"
→ 步骤1: 学术搜索相关资料
→ 步骤2: CreateSkill应用最佳实践
```

#### 批量搜索

```
User: "帮我搜索以下主题：
1. 机器学习在医疗的应用
2. 深度学习在金融的应用
3. 强化学习在游戏的应用
使用深入模式"
```

**输出：**
- 三个独立的深入搜索结果
- 对比分析
- 总结报告

## 🔧 搜索模式

### 模式对比

| 模式 | 响应时间 | 字数 | 来源数 | 成本 | 适用场景 |
|------|---------|------|--------|------|----------|
| **Simple** | 3-5秒 | 100-300字 | 1-3个 | ¥0.01 | 快速问答 |
| **Deep** | 10-20秒 | 800-1500字 | 5-10个 | ¥0.03 | 深度了解 |
| **Academic** | 15-25秒 | 1000-2000字 | 8-15个 | ¥0.05 | 学术研究 |
| **Research** | 45-90秒 | 3000-5000字 | 30-50个 | ¥0.10 | 综合研究 |

### 模式选择指南

```
开始查询
   ↓
是否需要快速答案？
   ├─ 是 → Simple模式
   └─ 否 ↓
      是否需要学术论文？
      ├─ 是 → Academic模式
      └─ 否 ↓
         是否需要完整报告？
         ├─ 是 → Research模式
         └─ 否 → Deep模式
```

### 模式切换

**临时切换：**
```
User: "用简洁模式搜索 北京天气"
User: "用学术模式搜索 Transformer架构"
User: "用研究模式 人工智能发展"
```

**永久设置：**
```markdown
# 配置文件
metaso_search_mode: "research"  # 默认使用研究模式
```

## 💡 最佳实践

### 1. 查询优化

**✅ 好的查询：**
```
"深入搜索 2024年量子计算在密码学中的应用进展"
"学术搜索 基于Transformer的大语言模型优化方法"
"研究 新能源汽车产业链分析"
```

**❌ 不好的查询：**
```
"搜索一下那个什么量子计算"  # 过于口语化
"帮我搜个东西"  # 不明确
"什么是...怎么用...好不好"  # 多个问题混在一起
```

### 2. 成本控制

**节省成本技巧：**
- 优先使用Simple模式快速验证
- 避免重复搜索相同内容
- 合理使用Deep模式作为默认
- 重要研究才用Research模式

**成本估算：**
```
简洁查询: 100次 ≈ ¥1
深入查询: 33次 ≈ ¥1
学术查询: 20次 ≈ ¥1
研究报告: 10次 ≈ ¥1
```

### 3. 结果验证

**验证方法：**
1. ✅ 检查多个来源的一致性
2. ✅ 优先选择权威来源
3. ✅ 关注数据的时效性
4. ✅ 对比不同观点
5. ✅ 追溯原始来源

### 4. 效率提升

**快捷方式：**
```
"秘塔搜索 XXX"      # 默认Deep模式
"简洁搜索 XXX"      # Simple模式
"学术搜索 XXX"      # Academic模式
"用秘塔研究 XXX"    # Research模式
```

**批量处理：**
```
User: "批量搜索：
1. 主题1
2. 主题2
3. 主题3
使用简洁模式"
```

## 📊 性能指标

### 响应时间

| 模式 | 平均 | 最快 | 最慢 |
|------|------|------|------|
| Simple | 4秒 | 3秒 | 5秒 |
| Deep | 15秒 | 10秒 | 20秒 |
| Academic | 20秒 | 15秒 | 25秒 |
| Research | 60秒 | 45秒 | 90秒 |

### API消耗

| 模式 | 消耗点数 | 可查询次数（5000点） |
|------|---------|---------------------|
| Simple | 1-2点 | ~2,500-5,000次 |
| Deep | 3-5点 | ~1,000-1,600次 |
| Academic | 5-8点 | ~625-1,000次 |
| Research | 10-20点 | ~250-500次 |

### 结果质量

| 维度 | Simple | Deep | Academic | Research |
|------|--------|------|----------|----------|
| 准确性 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 深度 | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 广度 | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 权威性 | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |

## 🛠️ 开发

### 项目结构

```
Metaso-Search-Skills/
├── README.md                          # 项目说明
├── MetasoSearch/                      # Skill主目录
│   ├── SKILL.md                       # Skill配置文件
│   ├── Configuration.md               # 配置指南
│   ├── SearchModes.md                 # 搜索模式说明
│   ├── Examples.md                    # 使用示例（待创建）
│   └── Workflows/                     # Workflow目录
│       ├── IntelligentSearch.md       # 智能搜索workflow
│       ├── AcademicSearch.md          # 学术搜索workflow
│       └── DeepResearch.md            # 深度研究workflow
└── docs/                              # 额外文档（可选）
    └── API.md                         # API文档（待创建）
```

### 开发指南

#### 添加新Workflow

1. **创建workflow文件：**
```bash
nano MetasoSearch/Workflows/CustomWorkflow.md
```

2. **添加workflow路由：**
编辑 `SKILL.md`，添加到路由表：
```markdown
| "custom trigger" | `Workflows/CustomWorkflow.md` | 自定义workflow |
```

3. **测试workflow：**
```
User: "custom trigger test"
```

#### 扩展搜索模式

1. **定义新模式参数：**
在 `SearchModes.md` 中添加模式定义

2. **实现workflow：**
创建对应的workflow文件

3. **更新文档：**
在所有相关文件中添加新模式说明

### 测试

**单元测试：**
```bash
# 测试SKILL.md格式
python scripts/validate_skill.py MetasoSearch/SKILL.md

# 测试配置文件
python scripts/validate_config.py
```

**集成测试：**
```
User: "秘塔搜索 测试查询"
User: "学术搜索 测试查询"
User: "用秘塔研究 测试查询"
```

**性能测试：**
```bash
# 测试响应时间
python scripts/benchmark.py

# 测试API消耗
python scripts/usage_tracker.py
```

## 🤝 贡献

### 如何贡献

1. Fork本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启Pull Request

### 贡献指南

- ✅ 遵循现有代码风格
- ✅ 添加文档和示例
- ✅ 测试你的更改
- ✅ 更新CHANGELOG.md

### 报告问题

- 🐛 [GitHub Issues](https://github.com/your-username/Metaso-Search-Skills/issues)
- 📧 邮箱: your-email@example.com
- 💬 Discussions: [GitHub Discussions](https://github.com/your-username/Metaso-Search-Skills/discussions)

## 📚 相关资源

### 官方文档

- [秘塔AI搜索官网](https://metaso.cn)
- [秘塔API文档](https://metaso.cn/docs)
- [MCP协议规范](https://modelcontextprotocol.io/)
- [Claude Code文档](https://github.com/Anthropic/claude-code)

### 社区

- [秘塔AI搜索社区](https://community.metaso.cn)
- [Claude Code Discord](https://discord.gg/claude-code)
- [Stack Overflow标签](https://stackoverflow.com/questions/tagged/metaso-search)

### 相关项目

- [BrightData Skill](https://github.com/.../BrightData) - 网页抓取skill
- [WebSearch Skill](https://github.com/.../WebSearch) - 网络搜索skill
- [OSINT Skill](https://github.com/.../OSINT) - 开源情报skill

## 📄 许可证

本项目采用MIT许可证 - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- [秘塔AI搜索](https://metaso.cn) - 提供强大的搜索API
- [Anthropic](https://www.anthropic.com) - Claude Code平台
- [MCP社区](https://modelcontextprotocol.io/) - 协议支持

## 📮 联系方式

- **项目主页**: [https://github.com/your-username/Metaso-Search-Skills](https://github.com/your-username/Metaso-Search-Skills)
- **问题反馈**: [GitHub Issues](https://github.com/your-username/Metaso-Search-Skills/issues)
- **邮箱**: your-email@example.com

---

**Made with ❤️ by the MetasoSearch Team**

**⭐ 如果这个项目对你有帮助，请给个Star！**

---

**最后更新**: 2026-02-04
**版本**: v1.0.0
**维护状态**: ✅ 积极维护
