# prism-audit

Audits an HTML file against a registered PRISM spec from Supabase.

Outputs a markdown report or JSON.

## Usage

```bash
node prism-audit.js <file> <spec-name> [--json]
```

Examples:

```bash
node prism-audit.js fixtures/innershift-fixture.html wellness-dusk
node prism-audit.js dashboard.html supabase-dark --json > audit.json
```

## Env vars

```bash
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
```

The script is pure Node >=18 and has no npm dependencies.

## Offline smoke test

```bash
node test-offline.js
```

## Files

- `prism-audit.js` — CLI audit script
- `fixtures/innershift-fixture.html` — fixture HTML file
- `AUDIT_INNERSHIFT.md` — sample audit output
- `test-offline.js` — offline smoke test
