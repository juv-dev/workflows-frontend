# workflows-frontend

Reusable GitHub Actions workflows and composite actions for frontend PR pipelines (pnpm/Node stack).

## Usage

Every repository calls one reusable workflow. The whole PR flow lives here, so a change is made once.

```yaml
# .github/workflows/pull_request.yml
name: Workflow PR

on:
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 8 * * 1'

permissions:
  contents: read
  actions: read
  security-events: write
  pull-requests: write

jobs:
  PR:
    uses: juv-dev/workflows-frontend/.github/workflows/frontend-pr-pipeline.yml@main
```

Stages run in this order; a failure stops the next stage:

```
vulnerability-scan ─┐
                    ├─▶ load-values ─▶ unit-test ─▶ code-quality ─▶ validate-tag
supply-chain       ─┘
```

- `vulnerability-scan`: Fluid Attacks SAST, OSV-Scanner, TruffleHog and license compliance.
- `supply-chain`: `pnpm audit` and `.npmrc` / `pnpm-workspace.yaml` hardening checks.
- `load-values`: installs dependencies, reads `package.json` values and checks that the PR adds no AI assistant files.
- `unit-test`: runs `test:coverage`, enforces the coverage threshold and writes the `## Testing` table in the PR description (skipped for pull requests from forks, whose token is read-only).
- `code-quality`: duplicated code (jscpd), unused dependencies and exports (Knip) and type coverage. Type coverage is skipped when the repository has no TypeScript dependency.
- `validate-tag`: fails when the `package.json` version already has a tag.

The scheduled run executes only the two scans, so new vulnerabilities in `main` still surface without opening pull requests.

## Composite actions (`.github/actions/`)

| Action | Qué hace |
|---|---|
| `vulnerability-scan` | Fluid Attacks SAST, OSV-Scanner, TruffleHog (pin por SHA) y licencias, en cadena con fail-fast |
| `supply-chain` | `pnpm audit`, credenciales en `.npmrc`, flags de hardening en `pnpm-workspace.yaml` |
| `load-values` | Expone `version`/`name` de `package.json` como outputs |
| `unit-test` | Corre tests con cobertura y **falla si algún métrico baja del umbral** (`coverage-threshold`, default 80%) |
| `code-quality` | Código duplicado (`jscpd`), dependencias/exports sin uso (`knip`), cobertura de tipos (`type-coverage`, instalado en un directorio temporal junto al `typescript` exacto del proyecto, en vez de `npx` directo, para no resolver el tag `latest` de `typescript` que puede traer una major incompatible como TypeScript 7) |
| `validate-tag` | Bloquea el merge si el tag `v<version>` de `package.json` ya existe |
| `no-ai-artifacts` | Bloquea el merge si el PR agrega archivos de configuración de IA (`.claude/`, `AGENTS.md`, `.claudeignore`, `.cursor/`, etc.) |

## Workflows reutilizables (`workflow_call`)

| Workflow | Uso |
|---|---|
| `frontend-pr-load-values.yml` | Wrapper `workflow_call` de `load-values` |
| `frontend-pr-unit-test.yml` | Wrapper `workflow_call` de `unit-test`, con `coverage-threshold` configurable |
| `frontend-pr-validate-tag.yml` | Wrapper `workflow_call` de `validate-tag` |
| `frontend-release.yml` | Crea el GitHub Release solo si el tag está en `main` |
| `frontend-security-scan.yml` | Security scan programado (push a `main` + cron semanal) |

## Reglas críticas

- No commitear secretos: usar siempre `${{ secrets.* }}`.
- Pinear actions de terceros por SHA (no `@main`/`@v1`), para evitar cambios no auditados en CI.
- Todo workflow productivo vive en `.github/workflows/` o `.github/actions/`. No mantener duplicados sueltos fuera de esas carpetas.
