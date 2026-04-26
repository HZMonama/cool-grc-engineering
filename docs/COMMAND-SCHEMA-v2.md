# Command Schema Format (v2)

This document defines the schema format for CLI commands in the new directory-based structure.

## Directory Structure

Each command lives in its own directory:

```
plugins/{plugin}/commands/{command}/
├── schema.yaml    # Command definition, inputs, outputs
└── README.md      # Prose documentation
```

## Schema.yaml Format

```yaml
meta:
  id: <command-id>              # Required: Unique command identifier
  plugin: <plugin-id>           # Required: Parent plugin
  description: <string>         # Required: Brief description

documentation:
  summary: <string>             # Required: One-line summary
  readme: <path>                # Required: Path to README.md (typically ./README.md)

inputs:                         # Optional: List of input fields
  - name: <field-name>          # Required: Field identifier
    type: <field-type>          # Required: See Field Types below
    label: <string>             # Required: Human-readable label
    description: <string>       # Optional: Helpful description
    required: <boolean>         # Optional: Default false
    placeholder: <string>       # Optional: Input placeholder text
    help: <string>              # Optional: Extended help text
    default: <value>            # Optional: Default value
    options:                    # Required for select/multiselect
      - value: <option-value>
        label: <option-label>
    range: [min, max]           # Optional for number type

outputs:                        # Required: Output specification
  type: <output-type>           # Required: document | findings | json
  format: <format>              # Required: markdown | json | sarif | oscal-ar
  filename: <pattern>           # Optional: Output filename pattern
  schema:                       # Output schema definition
    <field-name>:               # Each output field
      type: <data-type>         # string | number | boolean | array | object
      required: <boolean>       # Whether field must be present
      description: <string>     # Field description
      range: [min, max]         # For number type
      items:                    # For array type
        <nested-schema>
      properties:               # For object type
        <nested-schema>

execution:                      # Required: Execution configuration
  mode: <mode>                  # Required: script | workflow | agent
  script: <path>                # Required if mode=script: Path to script
  skill: <skill-id>             # Required if mode=agent: Skill to use

ui:                             # Optional: UI hints
  icon: <icon-name>             # Optional: Icon identifier
  category: <category>          # Optional: UI categorization
  priority: <priority>          # Optional: high | medium | low
```

## Field Types

| Type | Description | Options Required |
|------|-------------|------------------|
| `text` | Single-line text input | No |
| `textarea` | Multi-line text input | No |
| `select` | Single selection dropdown | Yes |
| `multiselect` | Multiple selection checkboxes | Yes |
| `boolean` | True/false toggle | No |
| `number` | Numeric input | No |
| `path` | File/directory path input | No |
| `secret` | Password/token input (masked) | No |

## Execution Modes

| Mode | Description | Required Fields |
|------|-------------|-----------------|
| `script` | Execute Node.js/bash script | `script` path |
| `agent` | Spawn Claude Code with skill | `skill` identifier |
| `workflow` | Multi-step runner-managed workflow | (defined in runner) |

## Output Types

| Type | Description | Typical Format |
|------|-------------|----------------|
| `document` | Human-readable report | markdown |
| `findings` | Structured findings array | json |
| `json` | Generic JSON output | json |
| `sarif` | SARIF format for CI/CD | sarif |
| `oscal` | OSCAL format | json/xml |

## Schema Strictness (Mixed)

Use `required: true` sparingly:

- **Required fields**: Critical data that consumers depend on
  - Example: `title`, `readinessScore`, `findings`
  - Validated strictly by runner
  
- **Optional fields**: Nice-to-have data that agents can include when relevant
  - Example: `recommendations`, `timeline`, `metadata`
  - Serves as guidance for agents
  - Not strictly validated

## Example: Framework Assessment

```yaml
meta:
  id: assess
  plugin: soc2
  description: Assess SOC 2 readiness

documentation:
  summary: Evaluates organizational readiness for SOC 2 audit
  readme: ./README.md

inputs:
  - name: scope
    type: select
    label: Assessment Scope
    description: Which Trust Service Criteria to assess
    required: false
    options:
      - value: security
        label: Security (CC)
      - value: all
        label: All Criteria
    default: security

outputs:
  type: document
  format: markdown
  schema:
    title:
      type: string
      required: true
    readinessScore:
      type: number
      required: true
      range: [0, 100]
    gaps:
      type: array
      description: Control gaps identified

execution:
  mode: agent
  skill: soc2-assessor

ui:
  icon: shield
  category: framework-assessment
```

## Example: Connector Collection

```yaml
meta:
  id: collect
  plugin: aws-inspector
  description: Query AWS for compliance configuration

documentation:
  summary: Scan AWS and emit findings
  readme: ./README.md

inputs:
  - name: regions
    type: text
    label: Regions
    required: false
    placeholder: us-east-1,us-west-2

  - name: services
    type: multiselect
    label: Services
    required: false
    options:
      - value: iam
        label: IAM
      - value: s3
        label: S3
    default: [iam, s3, cloudtrail, ebs]

outputs:
  type: findings
  format: json
  schema:
    findings:
      type: array
      required: true
    summary:
      type: object
      required: true

execution:
  mode: script
  script: ../../scripts/collect.js
```

## Migration from v1 (Old Format)

Old format: Single markdown file with frontmatter + prose

```markdown
---
description: Assess SOC 2 readiness
---

# SOC 2 Assessment

Evaluates organizational readiness...

## Arguments

- `$1` - Assessment scope (optional: security, availability...)
```

New format: Separate schema.yaml + README.md

**schema.yaml**: Explicit inputs/outputs/execution
**README.md**: Prose documentation only

### Migration Steps

1. Create `{command}/` directory
2. Create `schema.yaml` with explicit schema
3. Move prose to `README.md`
4. Delete old `{command}.md` file
5. Test command via runner

## CLI Standalone Operation

The CLI must function without the runner. Commands should:

1. Read their own schema.yaml for input validation
2. Validate inputs against schema
3. Produce outputs conforming to schema
4. Exit with appropriate codes on validation failure

Example validation error:
```
Error: Invalid input 'scope'
  Expected: one of [security, availability, confidentiality, processing-integrity, privacy]
  Received: "invalid-value"
Exit code: 10 (validation error)
```
