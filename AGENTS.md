# case-docs

## Comparing with case-backend

- When asked to compare APIs, use the case-backend commit in `BACKEND_REVISION`
  as the baseline unless the user specifies a commit range.
  State the comparison baseline and reviewed backend commit; identify assumptions
  when no verified baseline is available.
- Document only changes resulting from that backend diff. Do not perform a general
  overhaul of the existing documentation as part of the comparison.
- The implementation is the source of truth: inspect affected handlers and the
  shared types, validation and functions they use.
- Treat case-backend as a read-only source. For review-only requests, report
  findings without editing files.
- Update `BACKEND_REVISION` with the full backend commit hash only after reviewing
  all changes since the recorded baseline and verifying any required docs updates.
  Leave it unchanged for partial or review-only requests.

| Backend service | OpenAPI file | Generator profile |
| --- | --- | --- |
| `services/participant-api` | `openapi/participant-api.yaml` | `participant-api` |
| `services/management-api` | `openapi/management-api.yaml` | `management-api` |
| `services/smtp-bridge` | `openapi/smtp-bridge.yaml` | `smtp-bridge` |

## Scope and style

- Focus on concrete changes to request bodies and response data: added or removed
  fields, JSON names, data types, nesting, required fields and changed returned
  values. Include new or removed endpoints and actual HTTP status code changes
  where relevant.
- Derive `required` from validation and actual use, not merely from Go struct
  fields. Distinguish a required body from required fields within it, and missing
  fields from explicit `null`.
- Represent request types using their relevant input fields. Do not automatically
  reuse the complete response schema when the backend uses separate request types
  with different fields or requirements.
- Preserve the existing minimalist style, English language and YAML structure.
  Keep existing descriptions and definitions unless the new backend changes
  require an adjustment.
- Add `description` only when needed to understand a concrete change. Avoid extra
  explanations distinguishing individual error cases, internal implementation
  details and long explanatory text.
- Avoid unrelated schema corrections, reformatting and refactoring.

## Generation and verification

- Check Git status first and preserve other people's existing changes.
- After OpenAPI changes, generate only the affected profiles as described in README:

  ```sh
  pnpm exec tsx --no-cache scripts/generate-docs.ts <profile>
  ```

- Always specify the profile explicitly. Omitting it generates only the
  management API. Use `--all` only when all profiles are affected.
- The generator replaces the corresponding output directory. Check for manual
  changes there first. Do not edit generated MDX files or `meta.json` directly.
- MDX pages reference the YAML files. Schema-only changes may therefore produce
  no MDX diff; do not force artificial changes to generated files.
- Check YAML, schema references, processing through Fumadocs and
  `git diff --check`. Review the final diff for changes outside the requested
  scope. Do not claim complete OpenAPI validation or backend runtime tests unless
  they were actually performed.
- Summarize changes and checks briefly. Commit or push only when explicitly
  requested.
