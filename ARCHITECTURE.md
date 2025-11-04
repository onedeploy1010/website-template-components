# 模板系统架构文档

## 📐 系统设计理念

本模板系统采用**组件化、主题化**的设计，实现多网站管理的高效复用。

### 核心概念

1. **组件 (Components)**: 可复用的UI片段（Header, Footer等）
2. **主题 (Themes)**: 网站特定的配置和资源
3. **共享资源 (Shared)**: 所有网站通用的资源
4. **配置驱动 (Config-Driven)**: 通过JSON配置文件控制渲染

## 🏗️ 架构图

```
┌─────────────────────────────────────────────────────────┐
│                    Templates Package                     │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ Components  │  │   Themes    │  │   Shared    │     │
│  │             │  │             │  │             │     │
│  │ • Header    │  │ • Website-1 │  │ • CSS       │     │
│  │ • Footer    │  │ • Website-2 │  │ • JS        │     │
│  │ • Hero      │  │ • Website-3 │  │ • Images    │     │
│  │ • BlogList  │  │ • ...       │  │             │     │
│  │ • BlogPost  │  │             │  │             │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
│                                                           │
└─────────────────────────────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   Template Engine                        │
│  (将来实现: 读取config.json + 数据 → 生成HTML)          │
└─────────────────────────────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    Generated HTML                        │
│              (部署到网站服务器)                          │
└─────────────────────────────────────────────────────────┘
```

## 📂 目录结构详解

```
packages/templates/
│
├── components/                 # 可复用组件库
│   ├── Header/                # 页眉组件
│   │   ├── index.html        # HTML模板
│   │   ├── style.css         # 样式表
│   │   └── config.json       # 配置（变体、属性）
│   ├── Footer/               # 页脚组件
│   ├── Hero/                 # 英雄区块
│   ├── BlogList/             # 博客列表
│   └── BlogPost/             # 博客文章
│
├── themes/                    # 网站主题集合
│   ├── example-website/      # 示例主题
│   │   ├── config.json       # 主题配置（颜色、组件等）
│   │   ├── templates/        # HTML模板
│   │   │   ├── index.html   # 首页
│   │   │   ├── blog.html    # 博客列表页
│   │   │   └── post.html    # 文章详情页
│   │   └── assets/          # 主题资源
│   │       ├── images/      # 图片（logo、背景等）
│   │       ├── css/         # 主题样式
│   │       └── js/          # 主题脚本
│   │
│   ├── website-1/            # 网站1（你的主题）
│   ├── website-2/            # 网站2
│   └── website-3/            # 网站3
│
└── shared/                    # 所有网站共享的资源
    ├── css/                  # 基础CSS（reset, utilities）
    ├── js/                   # 共享脚本（主函数）
    └── images/               # 通用图片（图标等）
```

## 🔄 数据流程

### 1. 静态渲染流程

```
配置文件 (config.json)
    ↓
┌─────────────────────────┐
│  读取主题配置            │
│  - 变量（颜色、字体）    │
│  - 组件配置              │
│  - 页面配置              │
└─────────────────────────┘
    ↓
┌─────────────────────────┐
│  加载组件模板            │
│  - Header template       │
│  - Footer template       │
│  - Hero template         │
│  - etc.                  │
└─────────────────────────┘
    ↓
┌─────────────────────────┐
│  从数据库获取内容        │
│  - 博客文章列表          │
│  - 文章详情              │
│  - 网站信息              │
└─────────────────────────┘
    ↓
┌─────────────────────────┐
│  模板引擎渲染            │
│  - 替换 {{变量}}         │
│  - 注入组件              │
│  - 生成完整HTML          │
└─────────────────────────┘
    ↓
┌─────────────────────────┐
│  输出静态HTML文件        │
│  - index.html            │
│  - blog/index.html       │
│  - blog/post-1.html      │
└─────────────────────────┘
```

### 2. 组件渲染流程

```
HTML模板中使用 {{component:Header}}
    ↓
读取 components/Header/index.html
    ↓
从 config.json 获取 Header 配置
{
  "variant": "default",
  "props": {
    "logoPath": "/assets/images/logo.png",
    "siteName": "My Blog"
  }
}
    ↓
替换组件内的变量
{{logoPath}} → /assets/images/logo.png
{{siteName}} → My Blog
    ↓
应用组件样式
加载 components/Header/style.css
    ↓
插入到最终HTML中
```

## 🎯 设计模式

### 1. 配置驱动 (Configuration-Driven)

所有主题通过 `config.json` 配置，无需修改代码即可调整样式和内容。

**优点:**
- 易于维护
- 降低出错率
- 非技术人员也可修改
- 支持版本控制

### 2. 组件化 (Component-Based)

UI拆分为独立组件，每个组件自包含HTML、CSS和配置。

**优点:**
- 高度复用
- 易于测试
- 独立开发
- 清晰的职责分离

### 3. 主题隔离 (Theme Isolation)

每个网站有独立的主题文件夹，互不影响。

**优点:**
- 避免冲突
- 独立部署
- 便于管理
- 支持多版本

### 4. 层级样式 (Cascading Styles)

```
基础样式 (shared/css/reset.css)
    ↓
通用样式 (shared/css/base.css)
    ↓
组件样式 (components/*/style.css)
    ↓
主题样式 (themes/*/assets/css/theme.css)
```

## 🔧 扩展性

### 添加新组件

1. 创建组件文件夹: `components/NewComponent/`
2. 添加三个文件:
   - `index.html` - 组件HTML
   - `style.css` - 组件样式
   - `config.json` - 组件配置

### 添加新主题

1. 复制示例主题: `cp -r themes/example-website themes/new-site`
2. 修改 `config.json`
3. 替换资源文件
4. 自定义模板

### 添加新页面模板

1. 在主题的 `templates/` 中创建HTML文件
2. 在 `config.json` 的 `pages` 中添加配置
3. 使用组件标记构建页面

## 🌐 多网站支持

### 场景: 3个相似网站

**需求:**
- 相同的布局结构
- 不同的颜色方案
- 部分组件样式不同

**解决方案:**

```
共享层:
├── components/          # 所有网站使用相同组件
└── shared/             # 基础CSS/JS

差异层:
├── themes/website-1/
│   ├── config.json    # 蓝色主题
│   └── assets/
├── themes/website-2/
│   ├── config.json    # 绿色主题
│   └── assets/
└── themes/website-3/
    ├── config.json    # 紫色主题
    └── assets/
```

**配置差异示例:**

```json
// website-1/config.json
{
  "variables": {
    "primaryColor": "#3B82F6"  // 蓝色
  },
  "components": {
    "Header": { "variant": "default" }
  }
}

// website-2/config.json
{
  "variables": {
    "primaryColor": "#10B981"  // 绿色
  },
  "components": {
    "Header": { "variant": "centered" }
  }
}
```

## 🔐 最佳实践

### 1. 组件设计原则

- **单一职责**: 每个组件只做一件事
- **高内聚**: 相关功能放在一起
- **低耦合**: 组件间独立，通过配置通信
- **可配置**: 通过props支持不同使用场景

### 2. 主题管理

- **版本控制**: 每次修改更新版本号
- **文档化**: 记录配置项含义
- **备份资源**: 定期备份图片等资源
- **测试覆盖**: 确保所有页面正常显示

### 3. 性能优化

- **图片优化**: 压缩图片，使用WebP格式
- **CSS精简**: 移除未使用的样式
- **延迟加载**: 图片使用lazy loading
- **CDN加速**: 静态资源使用CDN

### 4. SEO优化

- **语义化HTML**: 使用正确的HTML标签
- **结构化数据**: 添加Schema.org标记
- **Meta标签**: 每页独特的标题和描述
- **响应式设计**: 移动端友好

## 🚀 未来规划

### 短期 (1-2周)
- [ ] 实现模板渲染引擎
- [ ] 添加管理后台集成
- [ ] 支持实时预览

### 中期 (1-2月)
- [ ] 添加更多组件（卡片、表单等）
- [ ] 支持组件嵌套
- [ ] 实现主题市场

### 长期 (3-6月)
- [ ] 可视化编辑器
- [ ] A/B测试支持
- [ ] 性能监控仪表板

## 📚 相关文档

- [README.md](./README.md) - 项目概述
- [USAGE_GUIDE.md](./USAGE_GUIDE.md) - 详细使用指南
- [QUICK_START.md](./QUICK_START.md) - 快速开始教程

## 🤝 贡献

欢迎贡献新组件和主题！

贡献流程:
1. Fork项目
2. 创建组件/主题
3. 提交Pull Request
4. 等待审核

---

**设计者**: SEO Websites Monorepo Team
**更新时间**: 2024
**版本**: 1.0.0
