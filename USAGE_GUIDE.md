# 模板系统使用指南

## 📁 文件夹结构说明

```
packages/templates/
├── components/              # 可复用组件
│   ├── Header/             # 页眉组件
│   ├── Footer/             # 页脚组件
│   ├── Hero/               # 英雄区块组件
│   ├── BlogList/           # 博客列表组件
│   └── BlogPost/           # 博客文章组件
├── themes/                  # 网站主题
│   └── example-website/    # 示例网站
│       ├── templates/      # HTML模板文件
│       ├── assets/         # 网站特定资源
│       │   ├── images/     # 图片
│       │   ├── css/        # 样式表
│       │   └── js/         # JavaScript
│       └── config.json     # 主题配置
└── shared/                  # 共享资源
    ├── images/             # 所有网站共享的图片
    ├── css/                # 基础CSS
    └── js/                 # 共享JavaScript
```

## 🎨 为新网站创建主题

### 步骤 1: 创建主题文件夹

```bash
cd packages/templates/themes
mkdir your-website-name
cd your-website-name
mkdir -p templates assets/{images,css,js}
```

### 步骤 2: 复制配置文件

从示例网站复制配置文件并修改:

```bash
cp ../example-website/config.json ./config.json
```

编辑 `config.json` 修改:
- `name`: 主题名称
- `variables`: 颜色、字体等变量
- `site`: 网站信息
- `components`: 组件配置
- `pages`: 页面配置

### 步骤 3: 添加你的HTML模板

在 `templates/` 文件夹中放入你的HTML文件:

```
templates/
├── index.html      # 首页
├── blog.html       # 博客列表页
├── post.html       # 博客文章页
└── about.html      # 关于页面（可选）
```

### 步骤 4: 添加资源文件

将图片、CSS、JS文件放入对应的文件夹:

```
assets/
├── images/
│   ├── logo.png
│   ├── hero-bg.jpg
│   └── og-image.jpg
├── css/
│   └── theme.css
└── js/
    └── theme.js
```

## 🔧 使用组件系统

### 在HTML模板中使用组件

使用特殊标记来引用组件:

```html
{{component:Header}}
{{component:Hero}}
{{component:BlogList}}
{{component:Footer}}
```

### 配置组件属性

在 `config.json` 中配置组件:

```json
{
  "components": {
    "Header": {
      "variant": "default",
      "props": {
        "logoPath": "/assets/images/logo.png",
        "siteName": "我的网站",
        "navigation": [
          { "label": "首页", "url": "/" },
          { "label": "博客", "url": "/blog" },
          { "label": "关于", "url": "/about" }
        ]
      }
    }
  }
}
```

### 可用组件及其变体

#### Header (页眉)
- **变体**: `default`, `centered`
- **必需属性**: `logoPath`, `siteName`
- **可选属性**: `navigation`

#### Footer (页脚)
- **变体**: `default`, `centered`
- **必需属性**: `siteName`
- **可选属性**: `description`, `links`, `socialLinks`

#### Hero (英雄区块)
- **变体**: `default`, `minimal`, `fullheight`
- **必需属性**: `title`
- **可选属性**: `subtitle`, `backgroundImage`, `cta`

#### BlogList (博客列表)
- **变体**: `grid`, `list`, `compact`
- **必需属性**: `posts`
- **可选属性**: `title`, `description`, `showPagination`

#### BlogPost (博客文章)
- **必需属性**: `title`, `content`
- **可选属性**: `category`, `author`, `date`, `tags`, `relatedPosts`

## 🎨 自定义样式

### 修改主题变量

在 `config.json` 中修改:

```json
{
  "variables": {
    "primaryColor": "#3B82F6",      // 主色调
    "primaryColorDark": "#2563EB",  // 主色调（深色）
    "secondaryColor": "#8B5CF6",    // 次要颜色
    "backgroundColor": "#FFFFFF",    // 背景颜色
    "textColor": "#111827",          // 文字颜色
    "fontFamily": "'Inter', sans-serif"  // 字体
  }
}
```

### 添加自定义CSS

创建 `assets/css/theme.css`:

```css
/* 你的自定义样式 */
.custom-class {
  /* ... */
}

/* 覆盖组件样式 */
.header {
  background: linear-gradient(to right, #667eea, #764ba2);
}
```

## 📝 模板变量

在HTML中使用双花括号引用变量:

### 网站信息
```html
{{site.name}}
{{site.description}}
{{site.url}}
{{site.logo}}
```

### 页面信息
```html
{{page.title}}
{{page.metaDescription}}
```

### 主题变量
```html
<div style="color: {{variables.primaryColor}}">
  <h1>{{page.title}}</h1>
</div>
```

### SEO信息
```html
{{seo.keywords}}
{{seo.ogImage}}
{{seo.twitterSite}}
```

### 博客文章变量（post.html）
```html
{{post.title}}
{{post.content}}
{{post.excerpt}}
{{post.author}}
{{post.coverImage}}
{{post.tags}}
```

## 🖼️ 资源路径

### 主题特定资源
```html
<img src="/assets/images/logo.png" alt="Logo">
<link rel="stylesheet" href="/assets/css/theme.css">
<script src="/assets/js/theme.js"></script>
```

### 共享资源
```html
<img src="/shared/images/icon.png" alt="Icon">
<link rel="stylesheet" href="/shared/css/base.css">
<script src="/shared/js/main.js"></script>
```

## 🔄 多网站管理

### 场景：3个风格相似的网站

如果你有多个网站风格相似，只是颜色、布局略有不同:

1. **共享组件**: 所有网站使用相同的组件（Header, Footer等）
2. **独立主题**: 每个网站有自己的主题文件夹
3. **自定义配置**: 每个主题有自己的 `config.json`

```
themes/
├── website-1/
│   ├── config.json       # 网站1的配置（蓝色主题）
│   └── assets/
├── website-2/
│   ├── config.json       # 网站2的配置（绿色主题）
│   └── assets/
└── website-3/
    ├── config.json       # 网站3的配置（紫色主题）
    └── assets/
```

### 配置差异示例

**website-1/config.json** (蓝色主题):
```json
{
  "variables": {
    "primaryColor": "#3B82F6",
    "secondaryColor": "#1E40AF"
  },
  "components": {
    "Header": {
      "variant": "default"
    }
  }
}
```

**website-2/config.json** (绿色主题):
```json
{
  "variables": {
    "primaryColor": "#10B981",
    "secondaryColor": "#059669"
  },
  "components": {
    "Header": {
      "variant": "centered"
    }
  }
}
```

## 📤 部署和集成

### 与后台系统集成

模板系统将与管理后台集成:

1. **模板选择**: 在创建网站时选择主题
2. **内容注入**: 从数据库读取博客文章数据
3. **动态渲染**: 根据config.json和数据渲染HTML
4. **自动部署**: 生成静态HTML文件部署到服务器

### 数据流程

```
数据库 (Prisma)
    ↓
API 读取文章数据
    ↓
模板渲染引擎
    ↓
HTML 文件 (基于 config.json + 组件)
    ↓
部署到网站服务器
```

## 🎯 最佳实践

### 1. 组件复用
- 相同的Header/Footer使用共享组件
- 只修改配置文件中的属性
- 避免为每个网站创建重复组件

### 2. 图片管理
- 网站特定图片 → `themes/{website}/assets/images/`
- 通用图标/图片 → `shared/images/`
- 压缩图片以优化性能

### 3. CSS组织
- 共享样式 → `shared/css/`
- 主题样式 → `themes/{website}/assets/css/`
- 组件样式 → `components/{Component}/style.css`

### 4. 版本控制
- 修改模板时更新 `config.json` 中的版本号
- 保持主题配置的文档化
- 使用Git追踪所有更改

### 5. SEO优化
- 在每个页面配置独特的标题和描述
- 使用结构化数据（Schema.org）
- 优化图片alt文本和文件名

## 🆘 常见问题

### Q: 如何修改组件的样式？
A: 在主题的 `assets/css/theme.css` 中覆盖组件样式:
```css
.header {
  /* 你的自定义样式 */
}
```

### Q: 可以创建自定义组件吗？
A: 可以！在 `components/` 文件夹中创建新组件，遵循现有组件的结构。

### Q: 如何为不同页面使用不同的Header？
A: 在 `config.json` 中为不同页面配置不同的组件变体。

### Q: 图片路径如何处理？
A: 使用相对于网站根目录的绝对路径，如 `/assets/images/logo.png`

## 📚 示例文件参考

完整的示例可以在 `themes/example-website/` 中找到，包括:
- ✅ 完整的配置文件
- ✅ 三种页面模板（index, blog, post）
- ✅ 所有可用组件的使用示例
- ✅ SEO优化设置
- ✅ 响应式设计

开始创建你的网站主题吧！🚀
