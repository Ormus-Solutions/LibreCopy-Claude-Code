# API Documentation

> OpenAPI/AsyncAPI, examples that work, error codes that help, changelogs developers can scan. The patterns that turn an API into a usable API.

## Contents
- **Agent**: `api-doc-writer` — technical writer specializing in API documentation
- **Agent**: `sdk-doc-generator`: client library guides with idiomatic examples per language
- **Command**: `/api-docs` — structure design, example crafting, error catalog, changelog format
- **Command**: `/api-doc`: generate reference docs from code, or `validate`, `publish`, and `diff` an OpenAPI spec
- **Skill**: pattern library for OpenAPI, AsyncAPI, examples, errors, getting-started, changelogs (`api-documentation`)
- **Skill**: `api-doc-patterns`: writing individual operations inside an OpenAPI spec
- **Skill**: `openapi-patterns`: OpenAPI 3.x structure, naming, schemas, and auth schemes

## Install

```
/plugin install api-documentation --marketplace Ormus-Solutions/LibreCopy-Claude-Code
```

From a terminal: `claude plugin install api-documentation --marketplace Ormus-Solutions/LibreCopy-Claude-Code`. This one step needs Claude Code 2.1.275 or later; on an older version run `/plugin marketplace add Ormus-Solutions/LibreCopy-Claude-Code`, then `/plugin install api-documentation@libre-copy`.

## Key capabilities

- **Structure (Diátaxis-aware)**: Reference (precise), Tutorial (first experience), How-to (specific task), Explanation (concept)
- **OpenAPI 3.1**: schemas, examples, links, callbacks, webhooks, security schemes
- **AsyncAPI 3.0**: event-driven API documentation (Kafka, Pub/Sub, WebSocket)
- **Examples that work**: copy-paste runnable, language-appropriate, with expected output
- **Error codes**: structured, scannable, actionable error message catalogs
- **Authentication walkthroughs**: OAuth2, API keys, mTLS — first-use friendly
- **Changelog discipline**: what's customer-facing vs. internal, breaking-change communication
- **Docs-as-code**: API docs from source; specs in version control; lint + test in CI
- **SDK + code samples**: language-specific examples (TS, Python, Go, Java, curl)

## When to use

- Designing API documentation from scratch
- Migrating from hand-written to OpenAPI-generated
- Adding a new public API endpoint (each new endpoint = doc update)
- API documentation that "looks good but no one uses"
- Pre-launch API documentation review
- Internal API documentation for cross-team consumers

## Compatibility

OpenAPI 3.1 + AsyncAPI 3.0. Tooling: Redocly, Stoplight, Mintlify, Scalar, Bump.sh. Self-hosted via Swagger UI, Redoc, Slate.
