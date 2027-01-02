# Coding Standards

Rules the code in this repository follows that no lint, type check, or CI job enforces. Each one is a defect class that reached review or a fix commit here. Where [GOTCHAS.md](GOTCHAS.md) owns the detail, the rule names the section and does not repeat it.

Anything clippy, rustfmt, `cargo deny`, or CI already rejects is left out on purpose.

## Parser

- **Reject malformed suffixes and operands.** A type suffix, sign, count, or numeric form that is malformed, duplicated, or followed by trailing characters is a parse error. It is never dropped or reinterpreted. Sibling branches of one grammar accept the same number forms.
- **A general branch must not capture a specific token.** When alternatives are tried in order, an earlier, more general branch must not consume a token meant for a later, type-specific one. The symptom is a rule that loads and never matches. See GOTCHAS S2.12, S3.6, S3.12.
- **Accepted-but-ignored syntax leaves a log.** Syntax that is parsed and not honored, and any line the loader skips, is logged. Silent acceptance hides the gap from whoever wrote the magic file.

## Evaluator

- **Reading and anchor advance change together.** A change to how a value is read, bounded, clamped, or matched carries the matching change to how far the relative-offset anchor advances. See GOTCHAS S2.6, S3.8, S6.8 and [pstring-anchor-poisoning](docs/solutions/security-issues/pstring-anchor-poisoning.md).
- **Do not reuse a comparison value for display.** When the value compared or indexed is a prefix, a bounded read, or a converted form, the displayed value is derived separately. One number must not carry two meanings that happen to coincide in the common case. See GOTCHAS S14.3 and [two-coinciding-quantities](docs/solutions/design-patterns/two-coinciding-quantities-hide-a-conflation-bug.md).
- **Equality and ordering share one cross-type policy.** Cross-type or coercion handling added to one comparison path is added to the others, or equality and ordering disagree about the same pair. See GOTCHAS S2.3.
- **Operate at the rule type's width.** Masks, bitwise NOT, value transforms, and formatting use the width and signedness of the rule's type, not a 64-bit intermediate. See GOTCHAS S14.6.
- **Restore scoped context on every exit.** State changed for a nested evaluation, such as the anchor or base offset, is restored on every exit path, including early returns and nested re-entry. See [raii-scope-guards](docs/solutions/logic-errors/raii-scope-guards-for-evaluator-context-save-restore.md).
- **Skip narrowly, fail loudly.** A failure that depends on the data in one rule skips that rule and lets evaluation continue. A real capability gap propagates as an error and is not added to the skip allowlist. See GOTCHAS S2.1.

## Strings and bytes

- **No lossy decoding before a match or verbatim output.** File and pattern bytes of 0x80 and above do not pass through lossy UTF-8 conversion or character casts on any path that later compares them or prints them byte for byte. See GOTCHAS S6.7, S17.2a.
- **No string range slicing at an unproven boundary.** A `&str` is sliced by byte range only where the surrounding code proves the index is a character boundary. Otherwise use prefix or suffix stripping, or a checked accessor.

## Arithmetic, resources, and output

- **Integer math on untrusted values cannot overflow.** Every arithmetic operation on a value that comes from a file or a magic rule is checked or saturating. That includes negation and division at the minimum value, not only offset addition. Test with the type's maximum value, or a regression goes undetected.
- **Cap sizes that input controls.** A width, length, or count controlled by a file or a magic rule is bounded before it reaches an allocation, a log line, or rendered output. See GOTCHAS S2.8, S14.8.
- **Route file-derived text through the terminal escaping.** A new text-output path for file- or path-derived text escapes terminal control characters when stdout is a terminal, and passes bytes through unchanged when it is not. See GOTCHAS S17.3. The JSON path is a known open gap, recorded in S14.8.

## Tests

- **A test fails without the change it covers.** The fixture must be able to trigger the behavior, and the assertion must be tight enough that the test fails on the old code. A loose substring match or a fixture that never reaches the new branch does not count.
- **Tests do not depend on the host.** No reliance on a path that may be absent, the timezone, the clock, uptime, an unset environment variable, or a magic database different from the one the oracle uses.
- **Test a ported limit with input that crosses it.** A behavior ported from libmagic is tested with input past the upstream cap or trim, and with input where two candidate explanations give different answers. See [port-libmagic-limits](docs/solutions/design-patterns/port-libmagic-limits-and-preprocessing-not-just-output-strings.md).

## Consistency and docs

- **A new variant or field reaches the unchecked sites.** Catch-all match arms, string-family helper lists, builder-style serializers, and property-test generators do not fail to compile when a variant or field is added. Update them by hand. See the checklists in GOTCHAS S2.
- **Comments and docs change with the behavior.** A behavior change updates every comment, rustdoc block, and document that describes it, including statements elsewhere in the same file. Rustdoc `# Returns`, `# Errors`, and `# Security` sections state what the code actually does. Docs do not describe private items or unsupported features as available.
- **Rustdoc examples compile.** Signatures, field names, and import paths in examples match the code. No CI job runs doctests, so run `cargo test --doc` locally when an example changes.

## CI workflows

- **Pin actions and scope credentials.** Third-party actions are pinned to a commit. Checkout credentials are not persisted unless a later step needs them.
- **Suppress failures no wider than the reason.** A step allowed to fail is limited to the specific failure that justifies it.
- **Match permissions to the credential in use.** A `permissions:` block is sized for the credential each step actually authenticates with. See GOTCHAS S12.4.

## Maintaining this file

A rule enters this file only when the defect appeared in a review finding the author fixed, a fix commit, a cleanup that removed it across the codebase, or a solution record, and no automated check covers it. State the rule as a condition in a few sentences that stay true without naming volatile numbers or symbols, and place it under its area. Remove a rule when a check starts enforcing it or the code it guarded is gone.
