# MetasoSearch 配置指南

## API密钥获取

### 步骤1: 注册秘塔AI搜索

访问：https://metaso.cn

**注册方式：**
- 使用手机号注册（推荐中国用户）
- 使用邮箱注册
- 支持微信快捷登录

**注意事项：**
- 新用户可获得5000点免费额度
- 每次简洁搜索消耗约1-2点
- 每次深入搜索消耗约3-5点
- 每次研究搜索消耗约10-20点

### 步骤2: 获取API密钥

**访问API密钥管理页面：**
```
https://metaso.cn/search-api/api-keys
```

**创建API密钥：**
1. 点击"创建新密钥"按钮
2. 输入密钥名称（如：Claude Code）
3. 选择密钥权限（建议选择"搜索权限"）
4. 点击"确认创建"
5. **重要：** 复制生成的密钥并妥善保管

**密钥格式示例：**
```
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

⚠️ **安全提示：**
- API密钥等同于账户密码，请勿泄露
- 不要将密钥提交到Git仓库
- 建议定期更换密钥

### 步骤3: 配置到Claude Code

**方式A: 使用配置文件（推荐）**

```bash
# 创建配置目录
mkdir -p ~/.config/metaso-search

# 复制配置模板
cp config.template.yaml ~/.config/metaso-search/config.yaml

# 编辑配置
nano ~/.config/metaso-search/config.yaml
```

**配置文件内容（YAML格式）：**
```yaml
# MetasoSearch API Configuration

api:
  key: "your-api-key-here"

search:
  mode: deep  # simple | deep | research
  language: zh-CN  # zh-CN | en-US

features:
  generate_mindmap: true
  show_sources: true
  show_timeline: true
  show_related_events: true
```

**方式B: 使用环境变量（快速测试）**

```bash
# 添加到 ~/.zshrc 或 ~/.bashrc
export METASO_API_KEY="your-api-key-here"
```

**配置说明（新格式）：**

| 配置项 | 说明 | 可选值 | 默认值 |
|--------|------|--------|--------|
| `api.key` | API密钥 | 密钥字符串 | 必填 |
| `search.mode` | 默认搜索模式 | simple/deep/research | deep |
| `search.language` | 搜索语言 | zh-CN/en-US | zh-CN |
| `features.generate_mindmap` | 生成思维导图 | true/false | true |
| `features.show_sources` | 显示来源 | true/false | true |
| `features.show_timeline` | 显示时间线 | true/false | true |
| `search.timeout` | API超时时间（秒） | 10-120 | 30 |
| `search.research_timeout` | 研究模式超时（秒） | 60-300 | 120 |

**配置优先级：**
1. 环境变量 `METASO_API_KEY`、`METASO_CONFIG_PATH`
2. 项目配置 `./.metaso-search/config.yaml`
3. 用户配置 `~/.config/metaso-search/config.yaml`（推荐）
4. 传统风格 `~/.metasorc`
5. PAI兼容路径（已弃用，但仍支持）

## 验证配置

### 方法1: 在Claude Code中测试

```
User: "用秘塔搜索 量子计算是什么"
```

**期望输出：**
- 如果配置正确，应返回量子计算的详细解释
- 如果配置错误，会提示API密钥未配置或无效

### 方法2: 命令行测试（可选）

如果需要测试API密钥是否有效，可以使用curl：

```bash
curl -X POST "https://metaso.cn/api/search" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "test", "mode": "simple"}'
```

**成功响应示例：**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "answer": "测试成功",
    "sources": []
  }
}
```

## 常见问题

### Q1: API密钥泄露怎么办？

**立即操作：**
1. 访问 https://metaso.cn/search-api/api-keys
2. 找到泄露的密钥，点击"删除"
3. 重新生成新密钥
4. 更新Claude Code配置文件

**预防措施：**
- 不要在公开场合展示密钥
- 将 config.yaml 添加到 .gitignore
- 定期更换密钥（建议每3个月）

**配置文件位置变更（v2.0）：**
- ✅ **新路径（推荐）：** `~/.config/metaso-search/config.yaml`
- ⚠️ **旧路径（已弃用）：** `~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md`
- 📖 **迁移指南：** [ConfigMigration.md](ConfigMigration.md)

### Q2: 免费额度用完怎么办？

**充值方式：**
1. 访问 https://metaso.cn/search-api/billing
2. 选择充值套餐
3. 支付完成后额度即时到账

**费用说明：**
- 简洁模式：~0.01元/次
- 深入模式：~0.03元/次
- 研究模式：~0.10元/次

**节省技巧：**
- 优先使用简洁模式快速验证
- 避免重复搜索相同内容
- 合理使用深入模式和研究模式

### Q3: 搜索速度慢怎么办？

**可能原因：**
- 网络连接问题
- API服务器负载高
- 选择了研究模式（耗时较长）

**解决方案：**
- 检查网络连接
- 切换到简洁模式获得更快响应
- 避开高峰时段使用

### Q4: 搜索结果不准确怎么办？

**优化建议：**
- 使用更具体的关键词
- 尝试不同的搜索模式
- 使用学术搜索搜索专业内容
- 检查查询语言是否与设置匹配

### Q5: 支持其他语言吗？

**支持语言：**
- 中文（zh-CN）- 效果最佳
- 英文（en-US）- 良好支持
- 其他语言 - 可用但效果一般

**配置示例：**
```markdown
metaso_language: "en-US"  # 切换到英文
```

### Q6: 可以在企业环境中使用吗？

**注意事项：**
- 确认企业允许使用外部API服务
- 检查数据隐私政策
- 考虑使用企业账户获得更多额度
- 建议配置独立的API密钥

## 高级配置

### 配置多个密钥（轮询使用）

如果需要使用多个API密钥实现负载均衡：

```markdown
# 多密钥配置（可选）
metaso_api_keys:
  - "sk-key1-xxxxxxxx"
  - "sk-key2-xxxxxxxx"
  - "sk-key3-xxxxxxxx"
metaso_use_key_rotation: true
```

### 自定义超时设置

```markdown
# API请求超时时间（秒）
metaso_timeout: 30

# 研究模式最大等待时间（秒）
metaso_research_timeout: 120
```

### 缓存配置（未来功能）

```markdown
# 启用结果缓存（开发中）
metaso_enable_cache: true
metaso_cache_ttl: 3600  # 缓存1小时
```

## 故障排查

### 错误1: "未检测到秘塔API密钥配置"

**原因：** 配置文件不存在或路径错误

**解决：**
```bash
# 检查新配置文件是否存在
ls -la ~/.config/metaso-search/config.yaml

# 如果不存在，创建新配置
mkdir -p ~/.config/metaso-search
cp config.template.yaml ~/.config/metaso-search/config.yaml
nano ~/.config/metaso-search/config.yaml

# 或者使用环境变量（快速测试）
export METASO_API_KEY="your-api-key-here"
```

### 错误2: "API密钥无效或已过期"

**原因：** API密钥错误或已被删除

**解决：**
1. 访问 https://metaso.cn/search-api/api-keys
2. 检查密钥状态
3. 重新生成密钥并更新配置

### 错误3: "API调用失败：网络错误"

**原因：** 网络连接问题或API服务不可用

**解决：**
1. 检查网络连接
2. 访问 https://metaso.cn 确认服务状态
3. 稍后重试

### 错误4: "搜索结果为空"

**原因：** 查询关键词过于专业或生僻

**解决：**
1. 尝试更通用的关键词
2. 切换到学术搜索模式
3. 使用英文关键词重试

## 配置文件模板

**YAML格式模板（推荐）：**

参见项目根目录的 `config.template.yaml` 文件。

**快速复制：**
```bash
cp config.template.yaml ~/.config/metaso-search/config.yaml
nano ~/.config/metaso-search/config.yaml  # 编辑填入API密钥
```

**Markdown格式（已弃用，向后兼容）：**

如果仍在使用旧格式，建议迁移到YAML。详见：[ConfigMigration.md](ConfigMigration.md)

---

**需要帮助？**
- 官方文档：https://metaso.cn/docs
- 问题反馈：GitHub Issues
- 配置验证：`SkillSearch('metasosearch configuration')`
