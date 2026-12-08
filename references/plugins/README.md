# WordPress Plugin Source & Knowledge Catalog

This catalog is for **all WordPress plugins**, not only WPGraphQL extensions.

## Important separation

- `catalog/`: Markdown notes describing plugins, compatibility, setup, hooks, APIs, risks and verification.
- `templates/`: reusable intake/documentation templates.
- Actual plugin PHP/source code: keep outside this catalog, in a separate plugin library/repository or the active website's `backend/wp-content/plugins/<slug>/` directory.

The catalog is knowledge/reference material. It is not a WordPress installation directory and should not be treated as proof that a plugin is active.

## Categories

Create notes under a suitable category when the catalog grows:

```text
catalog/
  graphql/
  woocommerce/
  seo/
  security/
  forms-crm/
  custom-fields/
  search/
  media/
  performance/
  multilingual/
  membership/
  analytics/
  integrations/
  backup-migration/
  admin-workflow/
```

A plugin can belong to more than one category. Prefer one canonical note and cross-reference it rather than duplicating notes.

## Adding a plugin

When the user supplies plugin source or asks to integrate a plugin:

1. Identify plugin name, slug, version, source and license.
2. Store/locate actual source in the plugin library or target site's plugin directory, not in this documentation folder.
3. Inspect its main file, readme, dependencies, hooks, filters, database changes, REST/GraphQL endpoints, cron jobs, webhooks, permissions and tests.
4. Check whether it is installed and active in the target WordPress environment.
5. Verify compatibility with WordPress, PHP, WooCommerce and WPGraphQL versions where relevant.
6. Test actual behavior in local/staging.
7. Create a note using `templates/plugin-intake-template.md`.
8. Add the note to the catalog index below.
9. Commit the source and documentation in the appropriate repository as separate logical changes.

Do not assume every plugin exposes GraphQL. Inspect the actual extension surface: admin screens, hooks, blocks, shortcodes, REST routes, GraphQL fields, scheduled jobs, webhooks, CLI commands, external APIs or database tables.

## Catalog index

| Plugin | Category | Version | Source location | Integration surface | Runtime verified |
|---|---|---|---|---|---|
| _No plugins registered yet_ | — | — | — | — | No |

## Security and licensing

- Do not store credentials, customer data, production database dumps or private keys with plugin source.
- Do not redistribute commercial or GPL/other licensed plugin source unless the license and user's rights permit it.
- Do not modify vendor code directly. Use supported hooks or maintain a clearly documented fork.
- Record exact versions and update/rollback considerations.


## ACF and content-model integration

ACF is a common part of the backend stack, but it is not itself a guarantee that custom fields are available to Astro. Record the installed ACF version, relevant integration extensions, field-group ownership, API exposure settings and verified schema/REST behavior.

When a project needs new structured fields, follow `references/acf-workflow.md`. The expected deliverables are a field specification table and importable ACF field-group JSON. Keep actual field-group definitions in the website/backend source or the configured ACF Local JSON location; keep reusable analysis and integration notes in this skill's plugin catalog. Do not store a site's live content or production database in the skill.

ACF integration notes should cover:

- ACF and integration plugin versions/requirements.
- Which post types/taxonomies/options pages have field groups.
- Whether field groups and fields are exposed to GraphQL or REST.
- Verified API type/path, return format and permission behavior.
- Field JSON source-of-truth and import/sync process.
- Astro components and TypeScript models consuming the data.
- Known limitations, migrations and compatibility notes.
