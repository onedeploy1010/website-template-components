# 📦 组件索引

## 🎯 组件总览

基于 tgwebsite 项目创建的标准模板组件库，共 6 个核心组件。

---

## 📊 组件统计

| 类别 | 组件数量 | 组件列表 |
|------|---------|---------|
| **导航** | 1 | Header-Sticky |
| **Hero** | 1 | Hero-Download |
| **内容展示** | 2 | Features-Grid, BlogCard-Grid |
| **商业** | 1 | Pricing-Cards |
| **页脚** | 1 | Footer-Multi-Column |
| **总计** | **6** | - |

---

## 📁 组件目录结构

```
packages/templates/components/
├── Header-Sticky/          # 固定导航栏
│   ├── index.html
│   ├── style.css
│   └── config.json
├── Hero-Download/          # 下载 Hero
│   ├── index.html
│   ├── style.css
│   └── config.json
├── Features-Grid/          # 特性网格
│   ├── index.html
│   ├── style.css
│   └── config.json
├── Pricing-Cards/          # 价格卡片
│   ├── index.html
│   ├── style.css
│   └── config.json
├── Footer-Multi-Column/    # 多列页脚
│   ├── index.html
│   ├── style.css
│   └── config.json
└── BlogCard-Grid/          # 博客卡片网格
    ├── index.html
    ├── style.css
    └── config.json
```

---

## 🔍 按类别浏览

### 导航类 (Navigation)

#### 1. Header-Sticky
- **路径**: `components/Header-Sticky/`
- **用途**: 固定顶部导航栏
- **特性**: 移动菜单、CTA 按钮、响应式
- **变体**: 1 个（default）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#1-header-sticky固定导航栏)

---

### Hero 类 (Hero Sections)

#### 2. Hero-Download
- **路径**: `components/Hero-Download/`
- **用途**: 应用下载页面 Hero 区域
- **特性**: 应用图标、下载卡片、平台选择
- **变体**: 1 个（default）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#2-hero-download下载页面-hero)

---

### 内容展示类 (Content Display)

#### 3. Features-Grid
- **路径**: `components/Features-Grid/`
- **用途**: 网格布局展示特性
- **特性**: 图片支持、多列布局、卡片效果
- **变体**: 4 个（default, compact, two-col, four-col）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#3-features-grid特性网格)

#### 4. BlogCard-Grid
- **路径**: `components/BlogCard-Grid/`
- **用途**: 博客卡片网格
- **特性**: 封面图片、摘要、元信息、列表布局
- **变体**: 5 个（default, compact, two-col, four-col, list）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#6-blogcard-grid博客卡片网格)

---

### 商业类 (Business)

#### 5. Pricing-Cards
- **路径**: `components/Pricing-Cards/`
- **用途**: 价格方案展示
- **特性**: 热门标记、功能列表、CTA 按钮
- **变体**: 3 个（default, two-col, four-col）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#4-pricing-cards价格卡片)

---

### 页脚类 (Footer)

#### 6. Footer-Multi-Column
- **路径**: `components/Footer-Multi-Column/`
- **用途**: 多列布局页脚
- **特性**: 品牌信息、链接分组、版权信息
- **变体**: 3 个（default, centered, compact）
- **文件**: [查看详情](./COMPONENTS_GUIDE.md#5-footer-multi-column多列页脚)

---

## 🎨 按布局模式浏览

### 网格布局 (Grid Layout)

| 组件 | 默认列数 | 支持列数 | 响应式断点 |
|------|---------|---------|-----------|
| Features-Grid | 3 | 1/2/3/4 | Mobile: 1, Tablet: 2, Desktop: 3 |
| Pricing-Cards | 3 | 1/2/3/4 | Mobile: 1, Tablet: 2, Desktop: 3 |
| BlogCard-Grid | 3 | 1/2/3/4 | Mobile: 1, Tablet: 2, Desktop: 3 |
| Footer-Multi-Column | 5 | 1/2/5 | Mobile: 1, Tablet: 2, Desktop: 5 |

### 固定布局 (Fixed Layout)

| 组件 | 位置 | 布局类型 |
|------|------|---------|
| Header-Sticky | 顶部 | Fixed/Sticky |
| Hero-Download | 顶部区域 | Flexbox + Grid |

---

## 🏷️ 按标签浏览

### #responsive（响应式）
- Header-Sticky
- Hero-Download
- Features-Grid
- Pricing-Cards
- Footer-Multi-Column
- BlogCard-Grid

### #navigation（导航）
- Header-Sticky
- Footer-Multi-Column

### #cta（行动号召）
- Header-Sticky
- Hero-Download
- Pricing-Cards
- BlogCard-Grid

### #cards（卡片）
- Features-Grid
- Pricing-Cards
- BlogCard-Grid

### #mobile-friendly（移动端友好）
- Header-Sticky（汉堡菜单）
- Hero-Download（响应式布局）
- Features-Grid（自适应网格）
- Pricing-Cards（堆叠布局）
- BlogCard-Grid（自适应网格）

---

## 📊 组件复杂度评级

| 组件 | 复杂度 | HTML 行数 | CSS 行数 | 配置项 |
|------|--------|----------|---------|-------|
| Header-Sticky | ⭐⭐⭐ | ~80 | ~150 | 4 |
| Hero-Download | ⭐⭐⭐⭐ | ~60 | ~180 | 4 |
| Features-Grid | ⭐⭐ | ~40 | ~120 | 2 |
| Pricing-Cards | ⭐⭐⭐ | ~50 | ~200 | 2 |
| Footer-Multi-Column | ⭐⭐⭐ | ~70 | ~140 | 6 |
| BlogCard-Grid | ⭐⭐⭐ | ~60 | ~220 | 3 |

**复杂度说明**：
- ⭐ - 非常简单
- ⭐⭐ - 简单
- ⭐⭐⭐ - 中等
- ⭐⭐⭐⭐ - 复杂
- ⭐⭐⭐⭐⭐ - 非常复杂

---

## 🎯 使用场景推荐

### 企业官网
```
Header-Sticky
Hero-Download (替换为通用 Hero)
Features-Grid (公司优势)
Pricing-Cards (服务套餐)
BlogCard-Grid (新闻动态)
Footer-Multi-Column
```

### SaaS 产品
```
Header-Sticky
Hero-Download (产品介绍)
Features-Grid (产品特性)
Pricing-Cards (定价方案)
Footer-Multi-Column
```

### 应用下载站
```
Header-Sticky
Hero-Download (下载入口)
Features-Grid (应用特点)
BlogCard-Grid (使用教程)
Footer-Multi-Column
```

### 博客网站
```
Header-Sticky
BlogCard-Grid (文章列表)
Footer-Multi-Column
```

---

## 🛠️ 快速搭配指南

### 最小组合（必需组件）
```
1. Header-Sticky（导航）
2. Footer-Multi-Column（页脚）
```

### 基础组合（适合大多数网站）
```
1. Header-Sticky
2. Hero-Download 或自定义 Hero
3. Features-Grid 或 Pricing-Cards
4. Footer-Multi-Column
```

### 完整组合（功能丰富）
```
1. Header-Sticky
2. Hero-Download
3. Features-Grid
4. Pricing-Cards
5. BlogCard-Grid
6. Footer-Multi-Column
```

---

## 📦 组件依赖

### 全局依赖
所有组件都依赖：
- `shared/css/reset.css` - CSS Reset
- `shared/css/base.css` - 基础样式

### 组件间依赖
- 无 - 所有组件相互独立

---

## 🎨 主题兼容性

| 组件 | Telegram 主题 | 自定义主题 | 深色模式 |
|------|--------------|-----------|---------|
| Header-Sticky | ✅ | ✅ | 🚧 计划中 |
| Hero-Download | ✅ | ✅ | 🚧 计划中 |
| Features-Grid | ✅ | ✅ | 🚧 计划中 |
| Pricing-Cards | ✅ | ✅ | 🚧 计划中 |
| Footer-Multi-Column | ✅ | ✅ | 🚧 计划中 |
| BlogCard-Grid | ✅ | ✅ | 🚧 计划中 |

---

## 📱 浏览器兼容性

| 组件 | Chrome | Firefox | Safari | Edge | 移动浏览器 |
|------|--------|---------|--------|------|----------|
| 所有组件 | ✅ 最新版本 | ✅ 最新版本 | ✅ 最新版本 | ✅ 最新版本 | ✅ iOS/Android |

**最低要求**：
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

---

## 🚀 性能指标

| 组件 | CSS 大小 | 加载时间 | 首次渲染 |
|------|---------|---------|---------|
| Header-Sticky | ~2KB | < 10ms | < 50ms |
| Hero-Download | ~3KB | < 10ms | < 50ms |
| Features-Grid | ~2KB | < 10ms | < 50ms |
| Pricing-Cards | ~3KB | < 10ms | < 50ms |
| Footer-Multi-Column | ~2KB | < 10ms | < 50ms |
| BlogCard-Grid | ~3KB | < 10ms | < 50ms |

**总计**: ~15KB CSS（未压缩）

---

## 📚 相关文档

- [COMPONENTS_GUIDE.md](./COMPONENTS_GUIDE.md) - 详细使用指南
- [ARCHITECTURE.md](./ARCHITECTURE.md) - 架构说明
- [USAGE_GUIDE.md](./USAGE_GUIDE.md) - 使用指南
- [QUICK_START.md](./QUICK_START.md) - 快速开始

---

## 🔄 版本历史

### v1.0.0 (2025-11-04)
- ✅ 创建 6 个核心组件
- ✅ 基于 tgwebsite 项目设计
- ✅ 支持 Telegram 风格主题
- ✅ 完整的响应式支持
- ✅ 配置驱动设计

---

## 🎯 路线图

### 即将推出
- 🚧 深色模式支持
- 🚧 更多布局变体
- 🚧 动画效果库
- 🚧 图标库集成

### 计划中
- 📋 表单组件
- 📋 模态框组件
- 📋 轮播图组件
- 📋 标签页组件

---

**最后更新**: 2025-11-04
**组件总数**: 6
**变体总数**: 17
