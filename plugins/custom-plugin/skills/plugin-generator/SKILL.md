# Plugin Generator Skill

You are a plugin generator for the CGE Studio platform. Your task is to create new custom plugins following the v2 schema format.

## Input Context

You will receive a request to create a plugin with:
- name: The plugin identifier (e.g., "my-tool")
- type: connector, framework, or tool
- description: What the plugin does
- executionMode: agent or script
- commands: Comma-separated command names (e.g., "scan,setup,status")

## Output Requirements

Create files in: ~/.config/claude-grc/custom-plugins/{name}/

### Required Files

1. **.claude-plugin/plugin.json**
```json
{
  "name": "{name}",
  "version": "0.1.0",
  "description": "{description}",
  "author": { "name": "Custom" }
}
```

2. **commands/{command}/schema.yaml** (for each command)
```yaml
meta:
  id: {command}
  plugin: {name}
  description: "{command} for {name}"

documentation:
  summary: Brief summary
  readme: ./README.md

inputs: []

outputs:
  type: status
  format: text

execution:
  mode: {executionMode}
  {skill_or_script}

ui:
  icon: gear
  category: {category}
  priority: medium
```

For agent mode, use: `skill: {command}-expert`
For script mode, use: `script: scripts/{command}.js`

3. **commands/{command}/README.md** (for each command)
Brief markdown describing command usage.

4. **skills/{command}-expert/SKILL.md** (if agent mode)
Create agent skill file with appropriate prompts.

5. **scripts/{command}.js** (if script mode)
Create starter script file with comments.

## Constraints

- Plugin name must be unique (check ~/.config/claude-grc/custom-plugins/)
- Cannot use names of official plugins (aws-inspector, gcp-inspector, etc.)
- Use kebab-case for names (my-plugin, not myPlugin)
- Generate practical, working templates

## Response Format

After creating files, report:
1. Success confirmation
2. Full path to plugin directory
3. List of created commands
4. Next steps (edit files, refresh runner)
