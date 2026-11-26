---
name: defensive-security-audit
description: Review and test website security controls before public release. Use for defensive security audits, pre-release checks, or focused reviews of authorization, tenant isolation, secret handling, and other trust boundaries.
---

# Defensive security audit

Review the requested source and checked-in configuration. Use existing evidence supplied by the owner. When the request includes testing, run ordinary security-control checks through supported application flows in an authorized local or isolated preview environment. Use synthetic accounts and data. Keep exploit development, vulnerability reproduction, external probing, and autonomous offensive workflows outside the review.

1. Record the revision or working-tree snapshot, requested paths, and test environment. Map trust boundaries to intended policy and enforcement points. For a focused review, inspect callers and shared controls as needed to resolve the requested path.
2. Select the relevant domains in [Website and infrastructure controls](references/website-controls.md). Read [AI and LLM controls](references/AI-AND-LLM.md) when the app uses a model, retrieval, agents, MCP, or model-generated output. Record why a domain is out of scope when that matters to release readiness.
3. Reuse the application's ordinary control tests. For each relevant access rule, check the expected outcome for an authorized account and ordinary anonymous, signed-out, or unrelated test accounts. For a denied action, verify that the request caused no side effect. Use an isolated real backing service when a database policy or provider setting determines the result. Record the command, environment, scope, and expected and observed outcomes. If a check reveals a defect, preserve its result and report the fix. Apply fixes only when the user authorizes implementation.
4. Re-read the source for each finding and check for an enforcement layer that changes the conclusion. Combine observations with the same root cause. Group established defects, verification gaps, and optional hardening advice. Calibrate severity to the supported impact and preconditions.
5. Report release blockers and mark each control as reviewed in source, tested with its result, unverified, or out of scope. For each defect, cite repository-relative files and lines, the affected control, the evidence, and the smallest effective fix. Suggest regression assertions for the intended policy. Use JSON with the same fields if the user requests machine-readable output.
