# @vladstudio/pi-file-tree

Pi extension that adds a `file_tree` tool — returns an ASCII tree structure of a path with smart auto-depth that expands to fill available context.

## Features

- **Smart auto-depth** — when `depth` is omitted, expands to the deepest level that fits within a 400-line cap.
- **Folders-only by default** — toggle files with `includeFiles`.
- **Hidden files** — opt in with `includeHidden` (dotfiles like `.gitignore`, `.env`).
- **ASCII connectors** — `├──` / `└──` visualization.
- Always excludes `node_modules` and `dist`.
- Text files show size and line count.

## Parameters

| param          | type    | default | description |
|----------------|---------|---------|-------------|
| `path`         | string  | —       | Path to generate tree for (relative or absolute) |
| `includeFiles` | boolean | `false` | Include files in the tree (folders only by default) |
| `includeHidden`| boolean | `false` | Include hidden files/dirs starting with dot |
| `depth`        | number  | auto    | Max directory depth. When not set, auto-expands to fit context |

## Install

```bash
pi install npm:@vladstudio/pi-file-tree
```

## Usage

The model calls `file_tree` automatically when it needs to understand project structure. Example output:

```
5 folder(s), 17 file(s)
extensions
├─ biome
│  └─ index.ts · 3Kb · 124 lines
├─ skim
│  ├─ index.ts · 19Kb · 670 lines
│  └─ package.json · 160b · 10 lines
└─ web_fetch
   └─ index.ts · 3Kb · 90 lines
```

## License

MIT