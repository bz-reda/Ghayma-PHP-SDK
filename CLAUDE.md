# CLAUDE.md — ghayma/sdk for PHP (Ghayma-PHP-SDK)

> **Source of truth — Ghayma-Architect.** Platform and auth behaviour is specified in the Ghayma-Architect repo (`auth-service/`, `surfaces/sdks.md`; sibling folder `Ghayma-Architect/` in the operator's workspace). Read it before changing behaviour, and say in the PR body whether it was updated or did not need it.

## What this is

`ghayma/sdk` (Composer, namespace `Ghayma\Sdk\`, PHP ≥ 8.2): the PHP client of Ghayma. Two classes, two backends:

- **`Ghayma`** (`src/Ghayma.php`) holds a **project key** and talks to the API (`https://api.ghayma.tech`): `->auth` (auth-app user administration), `->storage`, `->databases` (`src/Admin/`).
- **`GhaymaAuth`** (`src/GhaymaAuth.php`) is the end-user auth client of the auth service (`https://auth.ghayma.tech`), built from an app slug and an optional server key. **It is stateless**: it stores no session, the calling app holds the tokens.

Infrastructure management (creating or deleting databases, buckets and auth apps) is not here: it lives in the console and the CLI. The TypeScript SDK (`@ghayma/sdk`, repo `Ghayma-SDK`) is the reference when behaviour is unclear.

**The repo is public**: nothing internal goes into code, comments, tests or PRs.

## Rules that always apply

- Customers' apps depend on this. A change to a request, a model or a default is a breaking change until proven otherwise. For anything beyond a small fix: discovery → plan → the maintainer's approval → phased commits.
- Work in a worktree cut from a fresh `origin/main`, one session per worktree. One PR for the change; the maintainer merges. Never push to `main`, never merge.
- **Never push a `v*` tag.** There is no `version` in `composer.json`: the tag *is* the release, and Packagist picks it up. The maintainer cuts releases; update `CHANGELOG.md` only when asked.
- No `Co-Authored-By` or AI attribution in commits, PRs or repo content. No real key or token in an example or a test.

## Commands

```bash
composer install
composer validate --strict
vendor/bin/php-cs-fixer fix --dry-run --diff     # PSR-12 + declare(strict_types=1); drop --dry-run to fix
vendor/bin/phpstan analyse --level 8 src
vendor/bin/phpunit --testsuite unit              # the conformance group is excluded by default
tool/conformance.sh                              # conformance tests against two Prism mocks (needs Node and npx)
tool/sync-spec.sh                                # refresh spec/*.yaml from the live openapi.yaml files
```

CI (GitHub-hosted): job `test` on PHP 8.2, 8.3, 8.4 and 8.5 (validate, cs-fixer, phpstan, unit tests); job `spec-freshness` (`tool/sync-spec.sh`, then `git diff --exit-code spec/`); job `conformance` on PHP 8.4.

**`spec-freshness` goes red when a live contract changes**, even on a PR that touched nothing related: the vendored `spec/runtime.v1.yaml` or `spec/auth.v1.yaml` no longer matches `api.ghayma.tech/openapi.yaml` or `auth.ghayma.tech/openapi.yaml`. The fix is to sync the spec, read the diff, and adapt the client and tests to it in the same PR.

## Layout

| Path | What |
|---|---|
| `src/Ghayma.php`, `src/Admin/` | The project-key client and its three sub-clients |
| `src/GhaymaAuth.php` | The end-user auth client |
| `src/Http/` | Transport (error mapping, `Retry-After`), `ClientResolver` |
| `src/Model/`, `src/Enum/`, `src/Exception/` | Response models, enums (`DatabaseEngine`: Postgres, MongoDB, Valkey; `Redis` kept, deprecated), exceptions |
| `spec/` | The vendored OpenAPI contracts |
| `tests/Unit/` | Unit tests on `tests/Support/RecordingClient.php` |
| `tests/Conformance/` | Group `conformance`, run only through `tool/conformance.sh` |
| `examples/` | `admin.php`, `auth.php` |

`.gitattributes` export-ignores `.github`, `docs`, `tests`, `tool` and the tool configs: they are not in the Composer package, and not in a `git archive` either.

## Behaviour to preserve

- **Nothing is read from the environment** in `src/`: the project key, the server key and both base URLs are explicit constructor arguments.
- **The HTTP client is the caller's.** PSR-18 client and PSR-17 factories are passed in or found by `php-http/discovery`; the package requires no concrete client (Guzzle is a dev dependency only).
- **Visitor address**: `X-Ghayma-Server-Key` and `X-Ghayma-Client-IP` are sent together or not at all, and only when the address passes the IP-literal check.
- A project key and a server key are server-side secrets: never in code that reaches a browser, never in an example with a real value.
