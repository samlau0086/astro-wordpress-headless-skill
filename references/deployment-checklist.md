# Deployment checklist

## Local development

- [ ] Required Node/PHP/database versions documented
- [ ] Local WordPress and required plugins active
- [ ] GraphQL/REST endpoints verified
- [ ] ACF field-group JSON imported/synchronized from the approved source of truth
- [ ] ACF field groups appear on intended `product` / `post` edit screens
- [ ] ACF fields exposed in the live API schema/response with expected permissions
- [ ] Frontend field mappings and empty/null states tested
- [ ] Astro points to local backend
- [ ] CORS, cookies, auth, media and redirects checked
- [ ] Lint/type checks/tests/build run

## Cloudflare frontend

- [ ] Astro rendering mode identified
- [ ] Adapter and Workers/Pages target confirmed for installed Astro version
- [ ] Build command/output/runtime settings checked
- [ ] Secrets configured in Cloudflare, not committed
- [ ] Backend CORS and cookie requirements checked
- [ ] Preview deployed and smoke-tested
- [ ] Production deployment explicitly authorized
- [ ] Routes, forms, APIs, images, metadata and redirects checked

## Linux WordPress backend

- [ ] OS/PHP/extensions/database/web server compatibility checked
- [ ] Database and files backed up
- [ ] Plugin dependencies and versions verified
- [ ] ACF field-group JSON and Local JSON paths deployed/synchronized consistently
- [ ] Staging tested where possible
- [ ] Least-privilege ownership and permissions
- [ ] No direct edits to WordPress core or vendor plugin source
- [ ] API/schema and permission checks after deployment
- [ ] WooCommerce critical journeys checked if used
- [ ] Logs reviewed; private files not publicly accessible
- [ ] Rollback plan and deployed commit recorded
