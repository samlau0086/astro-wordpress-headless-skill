# Architecture decision guide

## Default architecture

```text
Browser
  |
  v
Astro + Tailwind
  |  GraphQL / REST / form submission
  v
WordPress
  |-- Core content and users
  |-- WooCommerce (if commerce is needed)
  |-- ACF field groups for structured editorial/custom data
  |-- Custom WordPress plugins
  |-- Third-party plugins
  |-- WPGraphQL and optional GraphQL extensions
  |-- ACF fields exposed through a verified GraphQL/REST integration
  |
  v
Database / external services
```

## Content-driven frontend and ACF

Prefer WordPress-native content and structured fields as the data source for Astro components:

- Use core WordPress fields for standard post/page content and metadata.
- Use WooCommerce native product fields for commerce facts such as price, SKU, stock, attributes and variations.
- Use ACF for structured editorial or domain-specific fields that are not already represented by native WordPress/WooCommerce data.
- Use taxonomies, relationships or custom post types instead of large collections of loosely related text fields when they better represent the content model.

For every new ACF field group, maintain a human-readable field specification and an importable ACF JSON export. Keep the JSON in version control when the project manages its content model as code. ACF Local JSON can be used for synchronization, but its load/save directory must be explicitly configured and verified. ACF fields must also be explicitly exposed by a compatible API integration; installing ACF alone does not make them available in WPGraphQL or REST.

Map each API field to a typed frontend data model and a reusable Astro component. Do not let UI components depend on unverified raw schema assumptions.

## Choose the integration surface per plugin

Do not force all plugins through GraphQL. A plugin may be consumed through:
- GraphQL query/mutation.
- WordPress REST API.
- Custom REST route.
- Server-side PHP hook/filter.
- Form submission endpoint.
- Webhook or scheduled job.
- WordPress admin/editor UI only.
- No frontend integration at all.

Prefer server-side integration when secrets, privileged permissions or sensitive customer data are involved.

## Suggested repository layout

```text
workspace/
  skills/
    astro-wordpress-headless/
  website-project/
    frontend/
    backend/                 # WordPress project/deployment assets, if managed in repo
      wp-content/
        plugins/
          project-specific-plugin/
  wordpress-plugin-library/  # shared reusable plugin source; can be its own Git repo
    reusable-plugin-a/
    reusable-plugin-b/
```

For an individual site, custom plugins can live directly under that site's `backend/wp-content/plugins/` path. For plugins intended to be reused across several sites, prefer an independent repository per plugin or a shared plugin-library repository with each plugin isolated in its own directory.

Do not copy WordPress core, uploads, cache, production database or all third-party vendor plugin source into the website Git repository by default. Use Composer/WordPress.org/package management and version pinning where practical.

## Plugin source vs plugin documentation

- Source code is maintained in a plugin repository/library or the site's actual plugin directory.
- Documentation/analysis belongs in this skill's `references/plugins/catalog/`.
- The active WordPress server has its own installed plugin directory.
- These locations have different purposes and must not be confused.

## Environment configuration

Maintain distinct local, staging and production configuration. Use environment variables and secret stores. Do not hard-code production URLs or silently use production as a local fallback.

## Rendering and deployment

Decide static vs SSR/hybrid from actual requirements. Confirm Astro adapter support for the installed version before selecting Cloudflare Pages or Workers. Do not assume that every Astro project belongs on the same Cloudflare target.
