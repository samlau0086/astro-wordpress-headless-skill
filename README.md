# Astro + WordPress Headless Skill

面向 Astro + Tailwind 前端与 WordPress 后端项目的网站策略、设计和工程开发 skill。

## 安装

将本 skill 目录复制到所用 agent 支持的 skill 目录。Codex 常见的用户级位置为：

```text
~/.codex/skills/astro-wordpress-headless/
```

项目级安装可使用 agent 支持的项目 skill 目录，例如 `.agents/skills/` 或 `.codex/skills/`，具体取决于运行环境。

必要时重启或重新加载 agent。

## WordPress 内容与 ACF 工作流

本 skill 将 WordPress 核心内容（`post`、`page`、`product`、分类法）及 WooCommerce 原生产品数据作为主要数据源。需要额外的结构化编辑或业务字段时，设计 ACF 字段组，通常同时交付字段规格表和可导入的 ACF JSON。将字段连接到有类型定义、可复用的 Astro 组件之前，需确认配置的 GraphQL/REST 集成实际暴露了这些字段。详见 `references/acf-workflow.md`。

## 主要工作流

需求探索 → 定位简报 → 用户旅程 → 站点地图和信息架构 → 视觉方向 → 内容与素材 → 技术方案 → 实施 → 质量检查 → 部署。

针对已有代码库或范围较小的技术任务，先检查现状，跳过无关的需求探索问题。

前端开发与视觉验收要求可见文字计算后字号不小于 16 CSS px，检查菜单文字与 dropdown 图标的垂直对齐、同行元素和居中区域的布局，并优先使用现有 SVG 图标或图标组件。应在实际渲染的相关桌面和移动视口中验证；无法验证时明确报告范围。

具体页面的视觉设计与实现优先结合环境中可用的 `design-taste-frontend`（taste-skill），同时保持本项目 Astro + Tailwind 架构，并以用户确认的品牌、素材、功能和可访问性要求为准。集成边界和使用方式见 [`references/frontend-visual-design.md`](references/frontend-visual-design.md)。

## 插件代码存放位置

本 skill 区分以下三类内容：

1. **Skill 参考资料和目录：** 插件说明、API 调查、兼容性与使用说明放在 `references/plugins/`。这是文档，不是实际插件安装目录。
2. **可复用插件源代码：** 自定义或用户维护的插件源代码应放在独立的项目或工作区目录；对于独立复用的插件，优先使用单独的 Git 仓库。建议布局如下：

```text
workspace/
  skills/
    astro-wordpress-headless/
      SKILL.md
      references/
        acf-workflow.md
        plugins/
          README.md
          catalog/
            commerce.md
            seo.md
            security.md
            forms.md
            performance.md
            graphql.md
          templates/
            plugin-intake-template.md
  website-project/
    frontend/
    backend/
      wp-content/
        plugins/
          project-specific-plugin/
  wordpress-plugin-library/
    plugin-one/
      plugin-one.php
      readme.txt
      includes/
      tests/
    plugin-two/
      plugin-two.php
      readme.txt
      includes/
      tests/
```

3. **当前 WordPress 站点中安装的插件：** 通过项目正常的部署或包管理流程安装和启用。插件库或 skill 参考资料中存在副本，不代表插件已安装或启用。

用户提供的插件源代码放在 `wordpress-plugin-library/<plugin-slug>/` 或单独的 Git 仓库中，分析与使用说明放在 `references/plugins/catalog/<plugin-slug>.md`。只适用于单个网站的插件也可放在该网站的 `backend/wp-content/plugins/<plugin-slug>/` 目录。不要在多个位置重复保存同一份源代码。

第三方插件优先通过 WordPress.org、Composer 或包管理器安装并固定版本。仅在用户提供源码供检查或项目需要维护 fork 时保留源码压缩包。将第三方源码提交到共享仓库前，应检查许可和再分发权利。

## 插件类别

插件目录不限于 GraphQL，可收录任何 WordPress 插件类别，包括：

- GraphQL 与 API 扩展
- WooCommerce 与支付
- SEO 与结构化数据
- 安全与访问控制
- 表单、CRM 与潜在客户获取
- 自定义文章类型与自定义字段
- 搜索、筛选与索引
- 媒体、图像优化与 CDN
- 缓存与性能
- 多语言与本地化
- 会员、订阅与用户账户
- 分析、像素与同意管理
- 邮件、通知与自动化
- 导入导出、备份与迁移
- 管理界面体验与编辑工作流
- 外部服务集成

注册流程参见 `references/plugins/README.md`。
