# Using the Catalog

## Browse visually

Open the [Ionity Asset Directory](https://ionity-global-pty-ltd.github.io/ionity-assets/). Search accepts filenames, repository paths, file formats, and categories. Category filters narrow the result set to images, video, audio, documents, metadata, code, archives, or other files.

Each result provides:

- **Preview:** opens the raw file in a new tab.
- **Copy raw URL:** copies a stable URL suitable for HTML, Markdown, CSS, applications, and automation.
- **Download:** retrieves the original file.
- **Source arrow:** opens the file on GitHub for history and repository context.

## Use the JSON catalog

Retrieve the complete index from:

```text
https://ionity-global-pty-ltd.github.io/ionity-assets/assets.json
```

Each asset record follows this structure:

```json
{
  "id": "ionity-global-pty-ltd-transparrent-png",
  "name": "Ionity_Global_Pty_LTD_Transparrent.png",
  "path": "Ionity_Global_Pty_LTD_Transparrent.png",
  "category": "image",
  "format": "png",
  "bytes": 2082820,
  "raw_url": "https://raw.githubusercontent.com/...",
  "github_url": "https://github.com/.../blob/main/..."
}
```

The complete contract is published as [assets.schema.json](https://ionity-global-pty-ltd.github.io/ionity-assets/assets.schema.json).

## Choose the right URL

Use `raw_url` when software needs the actual file bytes. Use `github_url` when a person needs to inspect the file, commit history, or repository context.

Public access does not automatically grant unrestricted reuse. Review the repository license and any asset-specific notice before publication.