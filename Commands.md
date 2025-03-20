# 3. Commands

```markdown
## Available Commands

- `create-config`: Creates a configuration file in your project root
- `gen-arb`: Generates and merges ARB files from your project
- `translate`: Creates or updates translation files for specific languages
- `export`: Exports ARB files to XLIFF, JSON, PO, YAML, or XLSX format with metadata preservation

### Creating Configuration `gen_l10n_utils create-config`

```bash
dart run gen_l10n_utils create-config
```

### Translating Files `gen_l10n_utils translate`

```bash
dart run gen_l10n_utils translate --language fr
```

### Generating ARB Files `gen_l10n_utils gen-arb`

```bash
dart run gen_l10n_utils gen-arb
```

### Exporting ARB Files `gen_l10n_utils export`

```bash
dart run gen_l10n_utils export --format xlf
```