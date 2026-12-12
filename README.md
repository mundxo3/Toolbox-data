# Toolbox Data

A collection of device, GPU, CPU, application, and banking data used for device modeling and compatibility tooling.

## Repository Contents

| File | Purpose |
|---|---|
| `Pif-props.json` | Play Integrity Fix property data |
| `app-props.json` | Application property data |
| `cpu.json` | CPU specifications and data |
| `device-model.json` | Device model metadata |
| `gpu.json` | GPU specifications and data |
| `pif-devices.json` | Device entries for PIF tooling |
| `vn-banking.txt` | Vietnam banking information |

## Data Format

- JSON files contain structured configuration or metadata.
- `vn-banking.txt` contains plain-text banking data.
- Consumers should validate JSON and handle missing or newly added fields gracefully.

## Usage

Load JSON data with the language of your choice. For example, with JavaScript:

```javascript
const data = require("./device-model.json");
```

## Conventions

- Use machine-readable identifiers where possible.
- Preserve existing JSON field names for compatibility.
- Do not add credentials, tokens, passwords, or private keys.
- Review updates that change device or application behavior.
- Keep the README synchronized when repository contents change.
