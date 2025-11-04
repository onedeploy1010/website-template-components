# 📦 模板组件库使用指南

基于 tgwebsite 项目的设计和组件，我们创建了一套标准的可复用模板组件。

## 🎯 设计理念

这套组件库遵循以下原则：

1. **配置驱动** - 所有组件通过 JSON 配置文件定义属性和变体
2. **响应式优先** - 所有组件支持移动端、平板和桌面布局
3. **可访问性** - 遵循 WCAG 标准，支持语义化 HTML
4. **主题化** - 通过 CSS 变量支持自定义主题
5. **独立性** - 每个组件自包含 HTML、CSS 和配置

## 📂 组件列表

### 1. Header-Sticky（固定导航栏）

**用途**：固定顶部导航，支持移动端菜单

**特性**：
- ✅ 固定顶部（sticky positioning）
- ✅ 响应式移动菜单（汉堡菜单）
- ✅ CTA 按钮支持
- ✅ Logo + 网站名称
- ✅ 悬停效果

**文件**：
```
components/Header-Sticky/
├── index.html    # HTML 模板
├── style.css     # 样式文件
└── config.json   # 配置文件
```

**配置示例**：
```json
{
  "logoLink": "/",
  "logoText": "T",
  "siteName": "Telegram",
  "navItems": [
    { "label": "首页", "url": "/" },
    { "label": "博客", "url": "/blog" }
  ],
  "ctaButton": {
    "label": "开始安装",
    "url": "/download"
  }
}
```

**CSS 变量**：
```css
--header-bg: #ffffff
--primary-color: #0088cc
--primary-color-dark: #006699
--text-color: #1f2937
--text-color-secondary: #4b5563
--container-max-width: 1200px
```

---

### 2. Hero-Download（下载页面 Hero）

**用途**：应用下载页面的主视觉区域

**特性**：
- ✅ 应用图标展示（支持 SVG 或图片）
- ✅ 标题和描述
- ✅ 桌面版下载卡片（大卡片）
- ✅ 移动端下载卡片（网格布局）
- ✅ 悬停效果

**文件**：
```
components/Hero-Download/
├── index.html
├── style.css
└── config.json
```

**配置示例**：
```json
{
  "title": "Telegram中文官网",
  "subtitle": "即时通讯，高效安全，强悍的聊天交友工具",
  "appIcon": {
    "src": "/telegram-icon.svg",
    "alt": "Telegram"
  },
  "desktopDownload": {
    "title": "下载Telegram for 中文电脑版",
    "url": "/download",
    "image": "/desk2.png"
  },
  "mobileDownloads": [
    {
      "title": "下载Telegram for Android安卓版",
      "url": "/download/android",
      "image": "/android-preview.gif"
    },
    {
      "title": "下载Telegram for iPhone/iPad",
      "url": "/download/ios",
      "image": "/ios-preview.gif"
    }
  ]
}
```

**适用场景**：
- 应用下载页面
- 软件分发页面
- 产品介绍页面

---

### 3. Features-Grid（特性网格）

**用途**：网格布局展示产品特性或服务优势

**特性**：
- ✅ 响应式网格布局（1/2/3/4 列）
- ✅ 图片/图标支持
- ✅ 标题和描述（支持多行）
- ✅ 卡片悬停效果
- ✅ 多种布局变体

**文件**：
```
components/Features-Grid/
├── index.html
├── style.css
└── config.json
```

**布局变体**：
- `default` - 三列布局
- `features-compact` - 紧凑布局
- `features-two-col` - 两列布局
- `features-four-col` - 四列布局

**配置示例**：
```json
{
  "sectionTitle": "什么是Telegram中文版",
  "features": [
    {
      "image": "/1.gif",
      "title": "简单",
      "description": ["Telegram是如此简单", "你已经知道如何使用它了。"]
    },
    {
      "image": "/2.gif",
      "title": "私密",
      "description": "电报中文版消息经过严格加密，可以随时自毁。"
    }
  ]
}
```

**适用场景**：
- 产品特性展示
- 服务优势列表
- 功能亮点介绍
- Why Us 区域

---

### 4. Pricing-Cards（价格卡片）

**用途**：展示多个价格套餐对比

**特性**：
- ✅ 响应式网格布局（1/2/3/4 列）
- ✅ 热门标记（Popular Badge）
- ✅ 功能列表（带勾选图标）
- ✅ CTA 按钮
- ✅ 价格和计费周期
- ✅ 卡片缩放效果

**文件**：
```
components/Pricing-Cards/
├── index.html
├── style.css
└── config.json
```

**布局变体**：
- `default` - 三列布局
- `pricing-two-col` - 两列布局
- `pricing-four-col` - 四列布局

**配置示例**：
```json
{
  "sectionTitle": "价格方案",
  "sectionSubtitle": "选择最适合您的服务套餐",
  "plans": [
    {
      "name": "基础版",
      "price": "￥999",
      "period": "/月",
      "features": [
        "1000+ 真实订阅者",
        "基础数据分析",
        "7x24 客户支持"
      ],
      "popular": false,
      "buttonText": "立即购买"
    },
    {
      "name": "专业版",
      "price": "￥2999",
      "period": "/月",
      "features": [
        "5000+ 真实订阅者",
        "高级数据分析",
        "优先客户支持",
        "专业内容策划"
      ],
      "popular": true,
      "popularLabel": "最受欢迎",
      "buttonText": "立即购买"
    }
  ]
}
```

**适用场景**：
- SaaS 产品定价
- 订阅服务套餐
- 会员等级展示

---

### 5. Footer-Multi-Column（多列页脚）

**用途**：网站页脚，包含品牌信息和多个链接分组

**特性**：
- ✅ 响应式网格布局（1/2/5 列）
- ✅ 品牌信息区域（Logo + 描述）
- ✅ 多个链接分组
- ✅ 版权信息
- ✅ Sitemap 链接
- ✅ 外部链接支持（自动添加 rel 属性）

**文件**：
```
components/Footer-Multi-Column/
├── index.html
├── style.css
└── config.json
```

**布局变体**：
- `default` - 5列布局
- `footer-centered` - 居中对齐
- `footer-compact` - 紧凑布局

**配置示例**：
```json
{
  "logoText": "T",
  "siteName": "Telegram",
  "description": "Telegram中文版是一款功能丰富的即时通讯应用...",
  "linkColumns": [
    {
      "title": "关于",
      "links": [
        { "label": "FAQ", "url": "/faq" },
        { "label": "Blog", "url": "/blog" }
      ]
    },
    {
      "title": "移动应用",
      "links": [
        { "label": "Android", "url": "/download" },
        { "label": "iPhone/iPad", "url": "/download" },
        {
          "label": "Mobile Web",
          "url": "https://web.telegram.org/k/",
          "external": true
        }
      ]
    }
  ],
  "copyright": "Copyright@2025 Telegram中文版 & All Rights Reserved.",
  "showSitemap": true
}
```

**适用场景**：
- 企业网站页脚
- 产品网站页脚
- 多链接分组场景

---

### 6. BlogCard-Grid（博客卡片网格）

**用途**：博客文章卡片展示

**特性**：
- ✅ 响应式网格布局（1/2/3/4 列）
- ✅ 封面图片（悬停缩放）
- ✅ 标题（最多 2 行）
- ✅ 摘要（最多 2 行）
- ✅ 元信息（日期、分类）
- ✅ 查看全部按钮（可选）
- ✅ 列表布局变体

**文件**：
```
components/BlogCard-Grid/
├── index.html
├── style.css
└── config.json
```

**布局变体**：
- `default` - 三列网格
- `blogcard-compact` - 紧凑布局
- `blogcard-two-col` - 两列布局
- `blogcard-four-col` - 四列布局
- `blogcard-list` - 列表布局（横向）

**配置示例**：
```json
{
  "sectionTitle": "Telegram最新消息",
  "posts": [
    {
      "title": "什么是 电报（Telegram） 中文版？",
      "excerpt": "Telegram中文版是指支持中文界面...",
      "date": "2025-08-07",
      "image": "/blog1.jpg",
      "url": "/blog/1",
      "category": "教程"
    }
  ],
  "viewAllButton": {
    "label": "查看全部文章",
    "url": "/blog"
  }
}
```

**适用场景**：
- 博客首页
- 博客列表页
- 相关文章推荐
- 新闻列表

---

## 🎨 主题配置

所有组件都支持通过 CSS 变量自定义主题：

### 基础颜色系统

```css
:root {
  /* 主题色 */
  --primary-color: #0088cc;
  --primary-color-dark: #006699;
  --primary-color-light: #64b5ef;

  /* 文字颜色 */
  --text-color: #1f2937;
  --text-color-secondary: #4b5563;
  --text-color-muted: #6b7280;

  /* 背景颜色 */
  --bg-white: #ffffff;
  --bg-light: #f9fafb;
  --bg-gray: #e5e7eb;

  /* 功能颜色 */
  --success-color: #10b981;
  --error-color: #ef4444;
  --warning-color: #f59e0b;

  /* 布局 */
  --container-max-width: 1200px;
}
```

### Telegram 风格主题

```css
:root {
  --primary-color: #0088cc;
  --primary-color-dark: #006699;
  --primary-color-light: #64b5ef;
}
```

### 自定义主题示例

```css
:root {
  --primary-color: #3b82f6;
  --primary-color-dark: #2563eb;
  --text-color: #111827;
}
```

---

## 📱 响应式断点

所有组件使用统一的响应式断点：

| 断点 | 宽度 | 适用设备 |
|------|------|---------|
| Mobile | < 768px | 手机 |
| Tablet | 768px - 1023px | 平板 |
| Desktop | ≥ 1024px | 桌面 |
| Large Desktop | ≥ 1280px | 大屏桌面 |

---

## 🛠️ 使用方法

### 方法 1：直接使用 HTML + CSS

```html
<!-- 引入样式 -->
<link rel="stylesheet" href="path/to/shared/css/reset.css">
<link rel="stylesheet" href="path/to/shared/css/base.css">
<link rel="stylesheet" href="path/to/components/Header-Sticky/style.css">

<!-- 使用组件 -->
<header class="header-sticky">
  <!-- ... 组件内容 ... -->
</header>
```

### 方法 2：使用模板引擎（推荐）

```javascript
// 使用 Handlebars
const template = Handlebars.compile(headerTemplate);
const html = template({
  logoText: "T",
  siteName: "Telegram",
  navItems: [...]
});
```

### 方法 3：在 Next.js/React 中使用

1. 将 HTML 转换为 React 组件
2. 将 CSS 转换为 CSS Modules 或 styled-components
3. 使用 props 传递配置

示例：

```tsx
// components/Header.tsx
interface HeaderProps {
  logoText: string;
  siteName: string;
  navItems: Array<{label: string; url: string}>;
  ctaButton?: {label: string; url: string};
}

export function Header({ logoText, siteName, navItems, ctaButton }: HeaderProps) {
  // ... 组件实现
}
```

---

## 📋 完整页面示例

### Telegram 风格首页

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Telegram中文官网</title>

  <!-- 样式引入 -->
  <link rel="stylesheet" href="shared/css/reset.css">
  <link rel="stylesheet" href="shared/css/base.css">
  <link rel="stylesheet" href="components/Header-Sticky/style.css">
  <link rel="stylesheet" href="components/Hero-Download/style.css">
  <link rel="stylesheet" href="components/Features-Grid/style.css">
  <link rel="stylesheet" href="components/Footer-Multi-Column/style.css">

  <!-- 主题配置 -->
  <style>
    :root {
      --primary-color: #0088cc;
      --primary-color-dark: #006699;
    }
  </style>
</head>
<body>
  <!-- Header -->
  <!-- ... Header-Sticky 组件 ... -->

  <!-- Hero -->
  <!-- ... Hero-Download 组件 ... -->

  <!-- Features -->
  <!-- ... Features-Grid 组件 ... -->

  <!-- Footer -->
  <!-- ... Footer-Multi-Column 组件 ... -->
</body>
</html>
```

---

## 🔧 开发规范

### 组件结构

每个组件必须包含：

1. **index.html** - HTML 模板（使用 Handlebars 语法）
2. **style.css** - 样式文件（使用 CSS 变量）
3. **config.json** - 配置文件（定义 props 和变体）

### 命名规范

- **组件名称**：使用 PascalCase-kebab-case（如 `Header-Sticky`）
- **CSS 类名**：使用组件前缀 + kebab-case（如 `.header-sticky`）
- **CSS 变量**：使用 `--` 前缀（如 `--primary-color`）

### CSS 变量规范

所有可定制的样式属性都应使用 CSS 变量：

```css
.component {
  background-color: var(--component-bg, #ffffff);
  color: var(--component-text, #1f2937);
  padding: var(--component-padding, 1rem);
}
```

---

## 🎯 最佳实践

### 1. 语义化 HTML

```html
<!-- ✅ 好 -->
<header class="header-sticky">
  <nav>...</nav>
</header>

<!-- ❌ 差 -->
<div class="header-sticky">
  <div>...</div>
</div>
```

### 2. 可访问性

```html
<!-- ✅ 好 -->
<button aria-label="Toggle menu">
  <svg>...</svg>
</button>

<!-- ❌ 差 -->
<div onclick="toggleMenu()">
  <svg>...</svg>
</div>
```

### 3. 响应式图片

```html
<!-- ✅ 好 -->
<img
  src="image.jpg"
  alt="描述"
  loading="lazy"
  width="800"
  height="600"
/>

<!-- ❌ 差 -->
<img src="image.jpg" />
```

### 4. 性能优化

- 使用 `loading="lazy"` 延迟加载图片
- 使用 CSS `will-change` 优化动画
- 避免过深的 CSS 嵌套
- 使用 `transform` 和 `opacity` 实现动画

---

## 📚 相关文档

- [ARCHITECTURE.md](./ARCHITECTURE.md) - 详细架构说明
- [USAGE_GUIDE.md](./USAGE_GUIDE.md) - 使用指南
- [QUICK_START.md](./QUICK_START.md) - 快速开始

---

## 🤝 贡献指南

欢迎贡献新组件！请遵循以下步骤：

1. 创建组件目录：`components/ComponentName/`
2. 添加 `index.html`、`style.css`、`config.json`
3. 在本文档中添加组件说明
4. 提供至少一个使用示例
5. 确保响应式和可访问性

---

## 📄 许可证

MIT License

---

**创建时间**: 2025-11-04
**基于项目**: tgwebsite (https://github.com/onedeploy1010/tgwebsite-)
**设计系统**: Telegram 风格
