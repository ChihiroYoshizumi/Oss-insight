# CRUSH Commands & Style Guide

## Build / Test / Lint
- **Build**: `make build` (fallback: `npm run build`)
- **Run all tests**: `make test` or `npm test`
- **Run a single test**: `npm test -- -t <test-name>` or `go test -run <TestName>`
- **Lint**: `make lint` or `npm run lint`

## Code Style
- **Imports**: grouped, sorted alphabetically, separate third‑party from internal with a blank line.
- **Formatting**: use the project formatter (`gofmt`, `black`, `prettier`).
- **Types**: prefer explicit types, avoid `any`/`interface{}` unless required.
- **Naming**: `camelCase` for variables/functions, `PascalCase` for classes/types, `UPPER_SNAKE_CASE` for constants.
- **Error handling**: return errors, wrap with context (`fmt.Errorf`, `errors.New`).
- **Docs**: doc comments for exported symbols.
- **Tests**: table‑driven where appropriate, descriptive names.

## Misc
- Add `.crush/` to `.gitignore` (already done).
- Follow any existing `.cursor/rules/` or `.github/copilot-instructions.md` if present.
