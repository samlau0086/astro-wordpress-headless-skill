# ACF content-model workflow

This reference defines how to design, generate, import, expose and consume Advanced Custom Fields (ACF) in a headless Astro + WordPress project.

## 1. Decide whether ACF is the right model

Use the most appropriate existing source first:

| Requirement | Preferred source |
|---|---|
| Article title, slug, body, excerpt, publish date, featured image | WordPress core `post` / `page` fields |
| Product price, SKU, stock, product type, variation, attributes, gallery | WooCommerce native product data |
| Categories, brands, product families, content classification | Taxonomies, including existing WooCommerce taxonomies |
| Structured editorial facts, product specifications, page sections, technical attributes not covered natively | ACF fields |
| Repeated structured records | ACF Repeater / Group, or a related CPT when records need independent identity/querying |
| Reusable independently managed entities | CPT + relationship/post object, taxonomy or another normalized model |
| Layout, spacing, colors, responsive behavior and other presentation-only decisions | Astro/Tailwind component code and design tokens |

Inspect existing fields and plugins before adding anything. Avoid duplicate storage for data that WordPress or WooCommerce already owns.

## 2. Define the field group

For each field group, document:

- Group title and stable `group_...` key.
- Intended content type(s) and exact ACF location rules.
- Whether it appears in REST/GraphQL and why.
- Editor instructions and intended editorial workflow.
- Position, style, label placement and active status where relevant.
- Field order and conditional logic.

For every field, specify:

| Property | Required design decision |
|---|---|
| Label | Human-readable editor label |
| Name | Stable `snake_case` API/storage key |
| Key | Unique stable `field_...` identifier |
| Type | Text, textarea, number, true/false, select, image, link, URL, group, repeater, relationship, post object, gallery, etc. |
| Required | Whether editors must provide a value |
| Default | Safe initial value, if applicable |
| Choices | Exact allowed values for select/radio/checkbox fields |
| Return format | Explicit image/link/relationship/number format |
| Validation | Min/max, character limits, allowed file types, custom rules |
| Conditional logic | When the field should appear |
| Instructions | Clear editorial guidance and units/examples |
| API exposure | GraphQL/REST visibility and permissions |
| Frontend mapping | Component and expected data shape |
| Empty behavior | Hide, fallback, calculate or show placeholder |

Use meaningful field names, not labels or presentation-specific CSS class names. For measurements, specify units in the field label/instructions or store value and unit separately where filtering/conversion is required. Define numeric values as numbers, booleans as booleans, and structured values as structured data rather than encoding everything as text.

## 3. Required deliverables

When new ACF fields are needed, create:

1. `docs/acf-field-specification.md` (or the project's equivalent): field group and field tables, location rules, editorial notes, API exposure, component mapping and empty-state behavior.
2. `acf-json/<descriptive-field-group>.json`: valid ACF field-group export JSON with stable unique keys, suitable for import through ACF → Tools → Import Field Groups.
3. If the project uses Local JSON, the configured theme/plugin `acf-json` directory copy or canonical file location, with no conflicting duplicate definitions.
4. GraphQL operation or REST response examples based on a verified running environment.
5. Frontend TypeScript types/schema and data mapping when the API data is consumed by Astro.

If the user requests only a field plan, do not create or claim a tested JSON file. If a JSON file is generated, validate it as JSON and inspect its structure before delivery.

## 4. ACF JSON import and Local JSON

ACF provides field group export/import through its admin Tools screen. The generated JSON should follow the export structure produced by the installed ACF version; do not invent a simplified custom schema and call it importable. Stable group and field keys are essential for synchronization and updates.

Two common workflows are supported:

### Admin import/export workflow

- Generate the ACF field-group export JSON.
- In WordPress admin, open ACF → Tools → Import Field Groups.
- Import the JSON in a local/staging environment first.
- Confirm the group appears and its location rules target the correct post type.
- Open representative `product` / `post` edit screens and verify every field, conditional rule and return format.
- After validation, promote the same version-controlled JSON to the target environment.

### ACF Local JSON workflow

- Place field-group JSON in the configured `acf-json` directory (commonly a theme-level `acf-json` folder).
- If field definitions live in a custom plugin, configure ACF Local JSON load/save paths using the supported ACF filters for the installed version.
- Verify the load path and save path; do not assume a plugin folder is scanned automatically.
- Confirm ACF recognizes the file and offers synchronization when the database definition differs.
- Avoid editing the same field group independently in production and source control; define one canonical source of truth.

Do not overwrite an existing field group with a newly generated group key if the intention is to update it. Preserve its existing group/field keys when editing an established schema. Changing field names, types or return formats after content has been entered may require a data migration.

## 5. Expose fields through the chosen API

ACF field definitions are stored in WordPress, but API exposure is a separate concern.

### WPGraphQL

- Inspect the actual ACF-to-WPGraphQL integration plugin, version, licensing and compatibility.
- Confirm the field group is enabled for GraphQL exposure if the integration requires it.
- Confirm each relevant field is exposed and inspect its generated type/field name.
- Run schema introspection or query through the project's actual GraphQL endpoint.
- Record nullability, list/object shape, enum values, image return structure and permission behavior.
- Test queries for both `product` and `post` where applicable.

Do not assume that the field appears under a generic `acf` object or that the GraphQL field name exactly matches the ACF field name. Use the live schema.

### REST API

- Verify the installed ACF version and REST integration behavior.
- Confirm the relevant post type and fields are exposed in the actual REST response.
- Check `show_in_rest`, field registration and permission callbacks as applicable.
- Do not expose private editorial notes, internal costs, supplier details, customer information or privileged fields publicly.

If the selected API integration cannot expose a field, consider a narrowly scoped custom resolver/REST route with explicit permission checks. Do not expose the entire ACF field store as a shortcut.

## 6. Map fields to Astro components

Maintain a mapping table in project documentation. Example only:

| Content type | ACF field | Type | API field/path | Astro component | Empty behavior |
|---|---|---|---|---|---|
| `product` | `technical_specifications` | Repeater with label/value subfields | Must be copied from verified schema | `ProductSpecifications.astro` | Hide section if no valid rows |
| `product` | `downloadable_documents` | Repeater / File | Must be copied from verified schema | `ProductDownloads.astro` | Hide when no permitted files |
| `post` | `article_callout` | Group | Must be copied from verified schema | `ArticleCallout.astro` | Omit if disabled or empty |

Frontend rules:

- Define TypeScript types from the verified API response; use code generation if available.
- Normalize GraphQL/REST response shape in a data-access layer.
- Keep presentational components independent from transport details.
- Validate optional/null values and malformed repeater rows.
- Define image size/URL handling and link safety.
- Use semantic markup and accessible labels.
- Do not render empty headings, empty lists, `null`, `undefined` or internal field names.
- Preserve server-side authority for commerce values; never use ACF as a competing source for WooCommerce price, stock or order state.

## 7. Test and maintain the content model

- [ ] JSON parses successfully.
- [ ] Group key and field keys are unique and stable.
- [ ] Location rules target only intended content types.
- [ ] Field types, choices, defaults, return formats and conditional logic are correct.
- [ ] JSON imports cleanly into a disposable/local or staging environment.
- [ ] Existing content remains intact after update.
- [ ] API integration exposes the intended fields only.
- [ ] Live schema/REST response confirms exact names and types.
- [ ] `product` and `post` examples are tested as relevant.
- [ ] Empty, null, false, zero, missing and malformed values are tested.
- [ ] Astro component renders correctly at desktop and mobile breakpoints.
- [ ] Field spec, JSON, API operation/types and frontend mapping are committed together as one logical content-model change.

For breaking changes, document a migration: old field key/name, new field key/name, affected post types, content conversion, compatibility window, rollback and deployment order. Never delete or rename production fields casually.
