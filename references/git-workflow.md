# Git workflow — commit each completed logical change

The requirement is one commit for every independently completed logical change.

```bash
git status --short --branch
git diff
git diff --cached
```

After each logical unit:

```bash
git diff --check
git status --short
git add <specific-files>
git diff --cached
git commit -m "feat: describe the completed change"
```

Use Conventional Commit prefixes where practical: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `build`, `ci`.

Examples:
- `docs: add project positioning brief`
- `chore: scaffold Astro frontend`
- `feat: add reusable GraphQL client`
- `feat: implement product archive`
- `feat: add reusable quote-request plugin`
- `test: cover quote permission checks`

Never stage all files blindly. Preserve pre-existing user changes. Never commit secrets, `.env`, private keys, production data, uploads, caches or build output unless explicitly required. Do not reset, clean, amend, rebase shared history or force-push without authorization. Do not push or deploy unless requested.

For a new repository, check whether a parent Git repository already exists before `git init`. Add `.gitignore`, create an initial scaffold commit, then commit subsequent changes separately.
