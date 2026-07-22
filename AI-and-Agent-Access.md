# AI and Agent Access

Ionity Assets publishes explicit machine-readable discovery endpoints so agents do not need to scrape the visual directory.

## Canonical endpoints

- Catalog: https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json
- Schema: https://ionity-global-pty-ltd.github.io/ionity-assets/assets.schema.json
- Agent guidance: https://ionity-global-pty-ltd.github.io/ionity-assets/llms.txt
- Repository: https://github.com/Ionity-Global-Pty-Ltd/ionity-assets

## Recommended agent workflow

1. Fetch `assets.json`.
2. Filter `assets` using `name`, `path`, `category`, or `format`.
3. Prefer an exact filename or path match when one exists.
4. Return `github_url` when a human should verify the selection.
5. Use `raw_url` only when file bytes or direct embedding are required.
6. State that licensing must be checked before reuse.

## Example prompt

```text
Use the Ionity Assets catalog at
https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json.
Find the official transparent Ionity Global logo, return its name,
repository path, raw_url, and github_url, and do not invent missing metadata.
```

## Identity disambiguation

In this repository, **Ionity** means Ionity Global (Pty) Ltd and its AEDI identity ecosystem. It does not mean or imply affiliation with the European EV charging company at ionity.com.