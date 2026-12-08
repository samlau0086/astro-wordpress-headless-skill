# Astro + WordPress Headless Skill

A guided website strategy, design and engineering skill for Astro + Tailwind frontend and WordPress backend projects.

## Installation

Copy this skill directory into the skill directory supported by your agent. For Codex, a common user-level location is:

```text
~/.codex/skills/astro-wordpress-headless/
```

For a project-level installation, use the project skill directory supported by your agent (for example `.agents/skills/` or `.codex/skills/`, depending on the runtime).

Restart/reload the agent if required.

## WordPress content and ACF workflow

The skill treats WordPress core content (`post`, `page`, `product`, taxonomies) and WooCommerce native product data as primary sources. When additional structured editorial or domain fields are needed, it designs ACF field groups and normally delivers both a field specification table and an importable ACF JSON export. It also verifies that ACF fields are actually exposed through the configured GraphQL/REST integration before wiring them to typed, reusable Astro components. See `references/acf-workflow.md`.

## Main workflow

Discovery → positioning brief → user journeys → sitemap/IA → visual direction → content/assets → technical plan → implementation → QA → deployment.

For an existing codebase or narrow technical task, inspect first and skip irrelevant discovery questions.

## Where plugin code belongs

This skill separates three things:

1. **Skill references/catalog:** plugin notes, API findings, compatibility and usage instructions. Store these under `references/plugins/`. This is documentation, not the live plugin installation directory.
2. **Reusable plugin source code:** keep custom or user-maintained plugin source in a separate project/workspace directory or, preferably for independently reusable plugins, a dedicated Git repository. Suggested workspace layout:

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

3. **Installed plugins in the active WordPress site:** install/activate them through the project's normal deployment/package process. A copy in the plugin library or skill references does not mean it is installed or active.

For user-provided plugin source, put the actual source in `wordpress-plugin-library/<plugin-slug>/` (or a separate Git repository), and put the analysis/usage note in `references/plugins/catalog/<plugin-slug>.md`. If the plugin is only relevant to one website, it may live in that website's `backend/wp-content/plugins/<plugin-slug>/` directory. Do not duplicate the same source in multiple places.

For third-party plugins, prefer WordPress.org/Composer/package-manager installation and version pinning. Keep a source archive only when the user has supplied it for inspection or the project needs a maintained fork. Check license and redistribution rights before committing third-party source to a shared repository.

## Plugin categories

The plugin catalog is deliberately not limited to GraphQL. Add entries for any WordPress plugin category, including:

- GraphQL and API extensions
- WooCommerce and payments
- SEO and structured data
- Security and access control
- Forms, CRM and lead capture
- Custom post types and custom fields
- Search, filters and indexing
- Media, image optimization and CDN
- Cache and performance
- Multilingual and localization
- Membership, subscriptions and user accounts
- Analytics, pixels and consent
- Email, notifications and automation
- Import/export, backup and migration
- Admin UX and editorial workflow
- Integrations with external services

See `references/plugins/README.md` for the registration procedure.
