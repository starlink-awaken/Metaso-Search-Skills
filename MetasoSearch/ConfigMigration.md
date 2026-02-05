# MetasoSearch 配置迁移指南

## 📋 从旧版本迁移

**旧配置路径（已弃用）：**
```bash
~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md
```

**新配置路径（推荐）：**
```bash
~/.config/metaso-search/config.yaml
```

---

## 🚀 快速迁移

### 步骤1：备份旧配置（可选）

```bash
# 备份旧的配置文件
cp ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md ~/metaso-preferences-backup.md
```

### 步骤2：创建新配置

**方式A：使用模板（推荐）**

```bash
# 1. 创建配置目录
mkdir -p ~/.config/metaso-search

# 2. 复制模板文件
cp config.template.yaml ~/.config/metaso-search/config.yaml

# 3. 编辑配置，填入API密钥
nano ~/.config/metaso-search/config.yaml
```

**方式B：从旧配置转换**

如果你有旧的Markdown格式配置：

```bash
# 1. 提取旧配置中的API密钥
grep "metaso_api_key" ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md

# 2. 创建新配置目录
mkdir -p ~/.config/metaso-search

# 3. 手动创建YAML配置
cat > ~/.config/metaso-search/config.yaml << 'EOF'
api:
  key: "这里填入你的API密钥"

search:
  mode: deep
  language: zh-CN
  timeout: 30
  research_timeout: 120

features:
  generate_mindmap: true
  show_sources: true
  show_timeline: true
  show_related_events: true
  show_related_people: true

academic:
  citation_style: APA
  include_preprints: true
EOF
```

### 步骤3：验证新配置

```bash
# 检查配置文件是否存在
ls -la ~/.config/metaso-search/config.yaml

# 查看配置内容
cat ~/.config/metaso-search/config.yaml
```

---

## 🔄 配置格式对比

### 旧格式（Markdown - 已弃用）

```markdown
# MetasoSearch API Configuration

## API Credentials
metaso_api_key: "mk-xxxxxxxx"

## Search Preferences
metaso_search_mode: "deep"
metaso_language: "zh-CN"
...
```

### 新格式（YAML - 推荐）

```yaml
api:
  key: "mk-xxxxxxxx"

search:
  mode: deep
  language: zh-CN
...
```

**主要改进：**
- ✅ 结构化，易于程序解析
- ✅ 支持嵌套配置
- ✅ 更简洁清晰
- ✅ 符合业界标准

---

## 🎯 配置优先级

系统按以下优先级加载配置（从高到低）：

1. **环境变量**（最高优先级）
   ```bash
   export METASO_API_KEY="mk-xxxxx"
   export METASO_CONFIG_PATH="/custom/path/config.yaml"
   ```

2. **项目级配置**
   ```bash
   ./.metaso-search/config.yaml
   ./.metaso
   ```

3. **用户配置**（推荐）
   ```bash
   ~/.config/metaso-search/config.yaml
   ```

4. **传统Unix风格**
   ```bash
   ~/.metasorc
   ```

5. **PAI兼容路径**（已弃用，但仍支持）
   ```bash
   ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md
   ```

---

## 🔧 高级配置

### 使用环境变量（推荐用于容器/CI）

```bash
# 方式1：仅设置API密钥
export METASO_API_KEY="mk-xxxxx"

# 方式2：设置自定义配置路径
export METASO_CONFIG_PATH="$HOME/dotfiles/metaso-config.yaml"

# 方式3：同时设置多个参数
export METASO_API_KEY="mk-xxxxx"
export METASO_SEARCH_MODE="deep"
export METASO_LANGUAGE="zh-CN"
```

### 项目级配置（适合团队协作）

```bash
# 在项目根目录创建配置
mkdir -p .metaso-search
cat > .metaso-search/config.yaml << 'EOF'
api:
  key: "${METASO_API_KEY}"  # 引用环境变量

search:
  mode: deep
  language: zh-CN
EOF

# 添加到.gitignore（避免提交密钥）
echo ".metaso-search/config.yaml" >> .gitignore

# 提交配置模板
cp .metaso-search/config.yaml .metaso-search/config.template.yaml
git add .metaso-search/config.template.yaml
```

---

## ❓ 常见问题

### Q1: 为什么要迁移到新路径？

**A:**
- ✅ 框架无关：不绑定特定工具（PAI/Claude Code等）
- ✅ 符合标准：遵循[XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/basedir-spec-latest.html)
- ✅ 路径简洁：仅2层目录，易于管理
- ✅ 跨平台：macOS/Linux/WSL通用

### Q2: 旧配置还能用吗？

**A: 可以的！** 系统会按优先级自动查找配置，旧路径仍然有效（只是优先级较低）。

### Q3: 需要删除旧配置吗？

**A: 不需要。** 建议保留旧配置作为备份，确认新配置工作正常后再删除。

### Q4: 如何确认迁移成功？

**A:**
```bash
# 检查新配置文件存在
test -f ~/.config/metaso-search/config.yaml && echo "✅ 配置文件存在"

# 在Claude Code中测试
User: "秘塔搜索 测试"
```

### Q5: YAML格式支持注释吗？

**A: 完全支持！** 使用 `#` 添加注释，详见模板文件。

---

## 📚 更多资源

- **配置模板：** `config.template.yaml`
- **完整文档：** `MetasoSearch/Configuration.md`
- **问题反馈：** [GitHub Issues](https://github.com/xiamingxing/Metaso-Search-Skills/issues)

---

**最后更新：** 2026-02-05
**配置版本：** v2.0
