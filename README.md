# Templates Package

This package manages HTML templates and assets for multiple websites in the monorepo.

## Structure

```
packages/templates/
├── components/              # Shared reusable components
│   ├── Header/
│   │   ├── index.html      # Component HTML
│   │   ├── style.css       # Component styles
│   │   └── config.json     # Component configuration
│   ├── Footer/
│   ├── Hero/
│   ├── BlogList/
│   └── ...
├── themes/                  # Website-specific templates
│   ├── website-1/
│   │   ├── templates/
│   │   │   ├── index.html
│   │   │   ├── blog.html
│   │   │   └── post.html
│   │   ├── assets/
│   │   │   ├── images/
│   │   │   ├── css/
│   │   │   └── js/
│   │   └── config.json     # Theme configuration
│   ├── website-2/
│   └── ...
└── shared/                  # Resources shared across all websites
    ├── images/             # Common images
    ├── css/                # Base CSS utilities
    └── js/                 # Common JavaScript

```

## Usage

### 1. Creating a New Theme

1. Create a new folder under `themes/` named after your website
2. Add your HTML templates in `templates/`
3. Add your assets in `assets/`
4. Configure `config.json` with theme metadata

### 2. Using Components

Components are reusable HTML fragments that can be included in any theme:

```html
<!-- Example: Including a header component -->
{{component:Header}}
```

### 3. Configuration

Each theme has a `config.json` that defines:
- Template variables
- Component overrides
- Asset paths
- SEO defaults

Example `config.json`:
```json
{
  "name": "Website Theme 1",
  "version": "1.0.0",
  "description": "Template for website-1",
  "variables": {
    "primaryColor": "#3B82F6",
    "secondaryColor": "#1E40AF",
    "fontFamily": "Inter, sans-serif"
  },
  "components": {
    "Header": {
      "variant": "default",
      "logoPath": "/assets/images/logo.png"
    },
    "Footer": {
      "variant": "centered"
    }
  },
  "pages": {
    "index": {
      "template": "index.html",
      "title": "Home",
      "components": ["Header", "Hero", "BlogList", "Footer"]
    },
    "blog": {
      "template": "blog.html",
      "title": "Blog",
      "components": ["Header", "BlogList", "Footer"]
    }
  }
}
```

### 4. Template Variables

Use double curly braces for variables:
```html
<div style="color: {{variables.primaryColor}}">
  <h1>{{page.title}}</h1>
</div>
```

### 5. Asset Management

- Place website-specific images in `themes/{website-name}/assets/images/`
- Place shared images in `shared/images/`
- Reference assets: `{{asset:images/logo.png}}` (theme-specific) or `{{shared:images/icon.png}}` (shared)

## Component Structure

Each component should have:
- `index.html` - The component markup
- `style.css` - Component-specific styles (optional)
- `config.json` - Component configuration and variants

Example component config:
```json
{
  "name": "Header",
  "description": "Website header with navigation",
  "variants": {
    "default": {
      "layout": "horizontal"
    },
    "centered": {
      "layout": "vertical"
    }
  },
  "props": {
    "logoPath": {
      "type": "string",
      "required": true
    },
    "navigation": {
      "type": "array",
      "default": []
    }
  }
}
```

## Best Practices

1. **Keep components atomic** - Each component should do one thing well
2. **Use shared assets** - Common images/CSS should go in `shared/`
3. **Document variants** - If a component has multiple styles, document them in config.json
4. **Version your themes** - Update version in config.json when making changes
5. **Optimize images** - Compress images before adding them to the repository
