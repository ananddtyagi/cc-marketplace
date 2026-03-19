# env-doctor

Validate environment configuration files across any project. Finds missing variables, flags secrets, detects duplicates, and optionally checks service connectivity.

## Usage

```
/env-doctor
```

Run a full diagnostic on all `.env` files in the project.

### Options

```
/env-doctor check-connectivity
```

Also verify that database URLs and API endpoints are reachable.

```
/env-doctor file:.env.staging example:.env.example.staging
```

Check a specific env file against a specific example.

## What It Checks

| Check | Severity | Description |
|-------|----------|-------------|
| Missing variables | Critical | Keys in `.env.example` not in your `.env` |
| Exposed secrets | Critical | Secrets in files not listed in `.gitignore` |
| Duplicate keys | Critical | Same key defined multiple times |
| Empty values | Warning | Variables with blank values |
| Malformed lines | Warning | Lines that aren't valid assignments or comments |
| Commented-out vars | Warning | Required variables that are commented out |
| Extra variables | Info | Keys in `.env` not in `.env.example` |
| No example file | Info | Suggests creating `.env.example` |
| Connectivity | Optional | Whether referenced services are reachable |

## Supported Formats

- `.env`, `.env.local`, `.env.development`, `.env.production`, `.env.test`, `.env.staging`
- `.env.example`, `.env.sample`, `.env.template`
- Monorepos with env files in subdirectories
- `KEY=value`, `KEY="value"`, `KEY='value'`, `export KEY=value`

## Requirements

No dependencies. Works on any project with environment files.
