---
description: Validate .env files — find missing vars, flag secrets, detect duplicates and malformed lines, optionally check service connectivity
argument-hint: "[check-connectivity] [file:.env.local] [example:.env.example]"
allowed-tools: ["Read", "Glob", "Grep", "Bash"]
---

# Env Doctor

Validate environment configuration files for the current project. Produce a clear, actionable diagnostic report.

## Arguments

$ARGUMENTS — Optional flags:
- `check-connectivity` — attempt to reach URLs and hosts found in env values
- `file:<path>` — check a specific env file instead of auto-discovering
- `example:<path>` — use a specific example file instead of auto-discovering

## Step 1: Discover Environment Files

Use Glob to find all env files in the project root and common locations:

1. Search for these patterns from the project root:
   - `**/.env`
   - `**/.env.*` (captures `.env.local`, `.env.development`, `.env.production`, `.env.test`, `.env.staging`, etc.)
   - `**/.env.example`, `**/.env.sample`, `**/.env.template`
2. Exclude `node_modules/`, `.git/`, `dist/`, `build/`, `.next/`, `vendor/`, `.venv/`, `__pycache__/` directories from results.
3. If the user specified `file:<path>`, use only that file as the target.
4. If the user specified `example:<path>`, use only that file as the example/template.
5. Classify each discovered file:
   - **Example/template files**: names containing `example`, `sample`, or `template`
   - **Active env files**: everything else (`.env`, `.env.local`, `.env.development`, etc.)
6. For monorepos, group files by their parent directory (each directory with env files is a separate "context").

If no env files are found at all, report that clearly and stop.

## Step 2: Parse Each Environment File

Use Read to load each discovered env file. Parse every line and classify it as one of:

- **Valid assignment**: `KEY=value` or `KEY="value"` or `KEY='value'` or `export KEY=value`
- **Comment**: line starting with `#`
- **Commented-out variable**: line matching `# KEY=value` or `#KEY=value` (comment immediately before a valid assignment pattern)
- **Empty line**: blank or whitespace-only
- **Malformed line**: anything else that is not blank and not a pure comment

For each valid assignment, record:
- The variable name (key)
- The value (note if empty string)
- The line number
- Whether it uses `export` prefix

For each file, also detect:
- **Duplicate keys**: same key defined more than once (record all line numbers)
- **Empty values**: keys with empty or whitespace-only values
- **Multiline values**: values that span multiple lines (within quotes)

## Step 3: Compare Against Example File

If an example/template file exists for a given context:

1. Parse the example file using the same logic from Step 2.
2. Identify **missing variables**: keys present in the example but absent from the active env file(s).
3. Identify **extra variables**: keys present in the active env file(s) but absent from the example. These are not necessarily problems but should be noted.
4. Identify **commented-out in example**: variables that are commented out in the example (these are optional/documented).

If no example file exists, note this in the report and suggest creating one. Skip the comparison and proceed to the other checks.

## Step 4: Flag Potential Secrets

Scan ALL active env file values for patterns that suggest real secrets. Check each variable against these heuristics:

**Key name patterns** (case-insensitive) — flag if the key contains any of:
- `SECRET`, `PASSWORD`, `PASSWD`, `TOKEN`, `API_KEY`, `APIKEY`, `PRIVATE_KEY`, `ACCESS_KEY`, `AUTH`, `CREDENTIAL`

**Value patterns** — flag if the value looks like a real secret:
- Starts with `sk-`, `sk_`, `pk_`, `ghp_`, `gho_`, `ghu_`, `ghs_`, `github_pat_`, `xoxb-`, `xoxp-`, `xapp-`, `glpat-`, `AKIA`, `whsec_`, `sk_live_`, `sk_test_`, `rk_live_`, `rk_test_`
- Base64-encoded strings longer than 40 characters
- Strings that look like JWT tokens (three dot-separated base64 segments)

**Do NOT flag**:
- Placeholder values like `your-api-key-here`, `changeme`, `xxx`, `TODO`, empty values
- Values that are clearly URLs without embedded credentials
- Values that are `true`, `false`, numeric, or short non-secret strings
- Keys like `NODE_ENV`, `PORT`, `HOST`, `DEBUG`, `LOG_LEVEL`

Then use Grep to check if each flagged env file appears in `.gitignore`. If a file containing secrets is NOT in `.gitignore`, this is a **critical** finding.

## Step 5: Check Service Connectivity (Optional)

Only perform this step if the user passed `check-connectivity` in the arguments.

Scan env values for URLs and connection strings:
- HTTP/HTTPS URLs: values starting with `http://` or `https://`
- Database URLs: values starting with `postgres://`, `postgresql://`, `mysql://`, `mongodb://`, `redis://`
- Generic host:port patterns

For each discovered endpoint, use Bash to check reachability:
- For HTTP(S) URLs: `curl -s -o /dev/null -w "%{http_code}" --connect-timeout 5 --max-time 10 <URL>`
- For database/service hosts: extract the hostname and port, then `nc -z -w 5 <host> <port>`

**Important safeguards**:
- NEVER log or display full connection strings — redact passwords and tokens from output
- Only check connectivity, never attempt authentication
- Use short timeouts (5 seconds connect, 10 seconds total)
- If a check fails, report it as "unreachable" — do not retry

## Step 6: Generate Report

Present a structured diagnostic report in this format:

```
## Env Doctor Report

### Files Analyzed
| File | Variables | Status |
|------|-----------|--------|
| `.env` | 12 vars | Active |
| `.env.example` | 15 vars | Template |

### Critical Issues
- **[MISSING]** `DATABASE_URL` — defined in `.env.example` but missing from `.env`
- **[SECRET_EXPOSED]** `.env` contains secrets and is NOT in `.gitignore`
- **[DUPLICATE]** `API_KEY` defined on lines 4 and 22 in `.env`

### Warnings
- **[EMPTY]** `REDIS_URL` has an empty value in `.env` (line 8)
- **[MALFORMED]** Line 15 in `.env`: not a valid KEY=value assignment
- **[COMMENTED_OUT]** `SENTRY_DSN` is commented out but required in `.env.example`

### Info
- **[EXTRA]** `DEBUG_MODE` in `.env` but not in `.env.example`
- **[NO_EXAMPLE]** No `.env.example` found — consider creating one

### Connectivity (if checked)
| Variable | Host | Status |
|----------|------|--------|
| `DATABASE_URL` | db.example.com:5432 | Reachable |
| `API_ENDPOINT` | api.example.com | Unreachable (timeout) |

### Summary
- Total variables: 20
- Missing from example: 3
- Potential secrets: 4 (all gitignored: yes/no)

### Suggested Fixes
1. Add missing variables to `.env`
2. Add `.env` to `.gitignore`
3. Remove duplicate on line 22
```

Adapt the report to what was actually found — omit sections that have no findings. Always include "Files Analyzed" and "Summary".

## Edge Cases

- **No `.env.example`**: Skip comparison, note in report, suggest creating one.
- **No active `.env` files**: Only example exists — list required variables from the example.
- **Monorepo**: If env files exist in multiple directories, run analysis for each context separately and label sections by directory.
- **Empty env files**: Report as a warning.
