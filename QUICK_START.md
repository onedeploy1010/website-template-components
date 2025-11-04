# 快速开始指南

## 🚀 5分钟创建你的第一个网站主题

### 步骤 1: 复制示例主题

```bash
cd packages/templates/themes
cp -r example-website my-website
cd my-website
```

### 步骤 2: 修改基本配置

编辑 `config.json`:

```json
{
  "name": "我的网站主题",
  "site": {
    "name": "我的博客",
    "description": "分享技术和生活",
    "url": "https://myblog.com"
  },
  "variables": {
    "primaryColor": "#FF6B6B",     // 改成你喜欢的颜色
    "secondaryColor": "#4ECDC4"
  }
}
```

### 步骤 3: 替换LOGO

1. 准备你的logo图片（推荐PNG格式，透明背景）
2. 重命名为 `logo.png`
3. 放到 `assets/images/` 文件夹

### 步骤 4: 添加你的HTML模板

如果你已经有设计好的HTML文件:

```bash
# 将你的HTML文件复制到 templates/ 文件夹
cp /path/to/your/index.html templates/index.html
cp /path/to/your/blog.html templates/blog.html
```

### 步骤 5: 替换组件标记

在你的HTML文件中，用组件标记替换对应部分:

**原始HTML:**
```html
<header>
  <div class="logo">
    <img src="logo.png" alt="Logo">
  </div>
  <nav>
    <a href="/">Home</a>
    <a href="/blog">Blog</a>
  </nav>
</header>
```

**替换为:**
```html
{{component:Header}}
```

然后在 `config.json` 中配置:
```json
{
  "components": {
    "Header": {
      "variant": "default",
      "props": {
        "logoPath": "/assets/images/logo.png",
        "siteName": "我的博客",
        "navigation": [
          { "label": "首页", "url": "/" },
          { "label": "博客", "url": "/blog" }
        ]
      }
    }
  }
}
```

### 步骤 6: 添加图片资源

```bash
# 复制你的所有图片到对应文件夹
cp /path/to/your/images/* assets/images/
```

### 步骤 7: 自定义样式

创建 `assets/css/theme.css`:

```css
/* 覆盖或添加你的自定义样式 */
.header {
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.hero {
  background: linear-gradient(135deg, #FF6B6B 0%, #4ECDC4 100%);
}
```

## 📋 检查清单

在提交你的主题之前，确保:

- [ ] `config.json` 中所有字段已填写
- [ ] Logo图片已添加并路径正确
- [ ] 所有HTML模板文件已创建
- [ ] 图片资源已复制到正确位置
- [ ] 组件配置正确（在浏览器中测试）
- [ ] SEO信息已填写（标题、描述、关键词）
- [ ] 颜色变量已根据品牌调整

## 🎨 常用颜色方案

### 蓝色（专业）
```json
{
  "primaryColor": "#3B82F6",
  "secondaryColor": "#1E40AF"
}
```

### 绿色（环保）
```json
{
  "primaryColor": "#10B981",
  "secondaryColor": "#059669"
}
```

### 紫色（创意）
```json
{
  "primaryColor": "#8B5CF6",
  "secondaryColor": "#6D28D9"
}
```

### 红色（活力）
```json
{
  "primaryColor": "#EF4444",
  "secondaryColor": "#DC2626"
}
```

### 橙色（温暖）
```json
{
  "primaryColor": "#F59E0B",
  "secondaryColor": "#D97706"
}
```

## 📁 推荐文件结构

```
my-website/
├── config.json           # 主题配置（必需）
├── templates/            # HTML模板
│   ├── index.html       # 首页（必需）
│   ├── blog.html        # 博客列表（必需）
│   ├── post.html        # 文章页（必需）
│   ├── about.html       # 关于页（可选）
│   └── contact.html     # 联系页（可选）
└── assets/              # 资源文件
    ├── images/          # 图片
    │   ├── logo.png     # Logo（必需）
    │   ├── favicon.ico  # 网站图标（推荐）
    │   ├── og-image.jpg # 社交分享图（推荐）
    │   └── hero-bg.jpg  # 其他图片
    ├── css/
    │   └── theme.css    # 自定义样式（可选）
    └── js/
        └── theme.js     # 自定义脚本（可选）
```

## 🔍 测试你的主题

### 1. 检查所有页面
- 首页是否正常显示
- 博客列表页是否正常
- 文章页是否正常

### 2. 测试响应式
- 手机端显示是否正常
- 平板端显示是否正常
- 桌面端显示是否正常

### 3. 检查SEO
- 每个页面的标题是否唯一
- Meta描述是否填写
- 图片是否有alt属性
- 结构化数据是否正确

### 4. 性能检查
- 图片是否压缩
- CSS/JS是否精简
- 加载速度是否可接受

## 💡 下一步

创建完主题后:

1. 在管理后台中连接主题到网站
2. 添加博客文章内容
3. 生成并测试sitemap
4. 提交到搜索引擎
5. 监控SEO表现

需要帮助？查看 [详细使用指南](./USAGE_GUIDE.md)
