# Maintaining the Catalog

The asset index is generated from files tracked by Git on the `main` branch.

## Add or replace assets

1. Add files with descriptive, stable names.
2. Place related files in an appropriate subdirectory when practical.
3. Stage newly added files so the generator can discover them.
4. Run the catalog generator from the repository root:

```console
node scripts/generate-catalog.mjs
```

5. Confirm `assets.json` changed as expected.
6. Commit the asset changes and regenerated catalog together.

GitHub Pages publishes from the root of `main`; no separate build command is required.

## Naming guidance

- Prefer clear names containing the brand, subject, and intended role.
- Keep extensions accurate and lowercase when possible.
- Avoid unexplained hashes, duplicate copies, and ambiguous names.
- Do not rename a published asset casually because its raw URL is part of the public interface.

## Catalog classification

The generator classifies common extensions into image, video, audio, document, metadata, code, archive, and other. Update `scripts/generate-catalog.mjs` when a new format needs a specific category.

## Verification

After Pages deploys, verify the visual directory, `assets.json`, `llms.txt`, and at least one raw asset URL.