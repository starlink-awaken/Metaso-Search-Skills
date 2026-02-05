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

**创建配置目录：**
```bash
mkdir -p ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch
```

**创建配置文件：**
```bash
nano ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md
```

**配置文件内容：**
```markdown
# MetasoSearch API Configuration

## API Credentials

metaso_api_key: "your-api-key-here"

## Search Preferences

# 默认搜索模式: simple | deep | research
metaso_search_mode: "deep"

# 语言设置: zh-CN | en-US
metaso_language: "zh-CN"

# 是否自动生成思维导图 (仅在research模式有效)
metaso_generate_mindmap: true

# 结果格式化选项
metaso_show_sources: true
metaso_show_timeline: true
metaso_show_related_events: true
```

**配置说明：**

| 配置项 | 说明 | 可选值 | 默认值 |
|--------|------|--------|--------|
| `metaso_api_key` | API密钥 | 密钥字符串 | 必填 |
| `metaso_search_mode` | 默认搜索模式 | simple/deep/research | deep |
| `metaso_language` | 搜索语言 | zh-CN/en-US | zh-CN |
| `metaso_generate_mindmap` | 生成思维导图 | true/false | true |
| `metaso_show_sources` | 显示来源 | true/false | true |
| `metaso_show_timeline` | 显示时间线 | true/false | true |
| `metaso_show_related_events` | 显示相关事件 | true/false | true |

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
- 将PREFERENCES.md添加到.gitignore
- 定期更换密钥（建议每3个月）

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

**原因：** PREFERENCES.md文件不存在或路径错误

**解决：**
```bash
# 检查文件是否存在
ls -la ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md

# 如果不存在，重新创建
mkdir -p ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch
nano ~/.claude/skills/PAI/USER/SKILLCUSTOMIZATIONS/MetasoSearch/PREFERENCES.md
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

**完整配置模板：**

```markdown
# MetasoSearch API Configuration
# 文档：https://github.com/your-repo/MetasoSearch

## 必填配置

metaso_api_key: "your-api-key-here"

## 可选配置

# 搜索模式
metaso_search_mode: "deep"  # simple | deep | research

# 语言设置
metaso_language: "zh-CN"  # zh-CN | en-US

# 功能开关
metaso_generate_mindmap: true
metaso_show_sources: true
metaso_show_timeline: true
metaso_show_related_events: true

# 性能设置
metaso_timeout: 30
metaso_research_timeout: 120

## 高级配置（可选）

# 多密钥轮询
# metaso_api_keys:
#   - "sk-key1"
#   - "sk-key2"
# metaso_use_key_rotation: true

# 缓存设置（开发中）
# metaso_enable_cache: true
# metaso_cache_ttl: 3600
```

**复制此模板并替换 `your-api-key-here` 为你的实际API密钥**

---

**需要帮助？**
- 官方文档：https://metaso.cn/docs
- 问题反馈：GitHub Issues
- 配置验证：`SkillSearch('metasosearch configuration')`
