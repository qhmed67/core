# Slop patterns in code

Apply when reviewing your own diff, cleaning a file or reading scan findings.
Project conventions win: if the repo documents verbose comments, follow the repo.

### Patterns and the fix

| Pattern | Example | Fix |
| --- | --- | --- |
| Narrative comment | `// Check if user is null` | Delete. |
| Change narration | `// Added retry`, `// Now we parse` | Delete. History lives in git. |
| Banner comment | `// ===== Helpers =====` | Delete. Split the file if it needs sections. |
| Signature echo | `@param name The name` | Delete, or document the contract. |
| Wrapper that forwards | `function getUser(id) { return fetchUser(id) }` | Inline. |
| One-use abstraction | factory, interface or base class with one implementation | Inline the concrete type. |
| Constant as config | options object nobody varies | Use the constant. |
| Dump file | `utils`, `helpers`, `common` | Name the module for what it does. |
| Suffix soup | `UserDataManagerHandler` | Name the role once. |
| Empty or hiding catch | `catch {}`, `catch { return [] }` | Handle, rethrow with context, or let it surface. |
| Impossible-state guard | null check on a non-null type | Delete. |
| Hidden fallback | `count ?? 0` for a missing required input | Fail loudly at the boundary. |
| Type escape | `as any`, `@ts-ignore`, `unknown as T` | Fix the type. |
| Leftovers | `console.log`, commented-out code, `TODO`, "for now", stubs | Remove. Open items go in the report. |
| Hallucinated import | package or API not in the manifest | Verify it exists or replace it. |
| Vague names | `data2`, `tmp`, `result` everywhere, `processAndReturn` | Rename by meaning. |
| Cheerful logs | `Successfully completed!`, emoji | State the event and the key value. |
| Empty error text | `An error occurred` | Say what failed, with the input or id. |
| Hollow tests | `expect(true)`, "should work correctly" | Assert exact values. Name the behavior. |
| Doc bloat | marketing bullets in a README | State what it is, how to run it, how to test it. |

### Self-review before commit

Read `git diff` once. A comment that only says what: delete. A new function, file or option with no second caller or real need: inline. Run the repo's formatter and linter, then the scan below.

### Scanner

`aislop` (MIT, deterministic, no model at scan time). Not executed in this repository.

```sh
AISLOP_NO_TELEMETRY=1 aislop scan --changes   # changed against HEAD
AISLOP_NO_TELEMETRY=1 aislop scan --staged    # staged only
AISLOP_NO_TELEMETRY=1 npx --yes aislop@latest scan --changes   # no global install
aislop rules                                  # every rule
```

- Covers narrative comments, swallowed exceptions, unsafe casts, hallucinated imports, hardcoded URLs, console leftovers, todo stubs, unused CSS, lint and security.
- Telemetry is on unless `CI=true`. Keep `AISLOP_NO_TELEMETRY=1` (or `DO_NOT_TRACK=1`) in the command.
- A finding is a signal. Fix what is real. A false positive gets a one-line mention in the report, not a silencing comment.
- Severity is tuned in `.aislop/config.yml`. It is project config: the owner decides whether it is committed.
- The `pre-commit` hook runs `aislop scan --staged` when installed. It prints and never blocks.
- Alternatives, not default: `skew202/antislop`, `flamehaven01/AI-SLOP-Detector`.

### Prose slop

Commit messages, PRs, READMEs and docs follow the same rules: no filler, no hype, no AI attribution, say what changed and why.
