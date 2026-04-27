---
name: Custom Plugin Create
description: Create a new custom plugin with v2 schema format
---

# /custom-plugin:create

Generates a new custom plugin in `~/.config/claude-grc/custom-plugins/`.

## Usage

```bash
/custom-plugin:create --name=my-tool --type=connector --description="Scans internal systems" --executionMode=script --commands=scan,setup
```

## Parameters

- `--name`: Unique plugin identifier (kebab-case, no spaces)
- `--type`: `connector`, `framework`, or `tool`
- `--description`: What the plugin does
- `--executionMode`: `agent` (AI-driven) or `script` (code implementation)
- `--commands`: Comma-separated command names

## Output

Creates directory structure:
```
~/.config/claude-grc/custom-plugins/my-tool/
├── .claude-plugin/plugin.json
├── commands/
│   ├── scan/
│   │   ├── schema.yaml
│   │   └── README.md
│   └── setup/
│       ├── schema.yaml
│       └── README.md
└── scripts/  (if script mode)
    └── scan.js
```

## Notes

- Plugin name cannot match existing official or custom plugins
- Custom plugins appear in sidebar with an asterisk (*)
- Edit generated files directly in the filesystem
- Restart runner or wait for auto-refresh to see new plugin
