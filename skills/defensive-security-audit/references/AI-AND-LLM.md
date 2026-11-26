# AI and LLM controls

Trace the application from user and retrieved inputs through context assembly, model output, and deterministic enforcement. Include streaming, queued work, and resumed sessions if they can reach the same controls.

| Surface | Control to inspect |
| --- | --- |
| Context, retrieval, and memory | Enforce account and tenant permissions before context assembly. Keep trusted instruction roles and provenance separate from documents, uploads, web content, tool results, and user-authored memory. Scope cached context and embeddings to the authorized account or tenant. Apply revocation and deletion at retrieval time where applicable. |
| Tool dispatch and approvals | Enforce verified identity, resource access, tool allowlists, and typed arguments outside the model. Bind a user's intent or approval to the exact normalized action and actor. Recheck before execution and preserve approval and idempotency rules across retries and resumed sessions. |
| MCP and delegated work | Scope credentials and capabilities to the requester and task. Verify tool origin and bound permissions. Require the receiving service to enforce access. Treat tool metadata and returned text as data. |
| Rendering and disclosure | Validate structured output before acting on it. Use the normal escaping or sanitization boundary for rendered output. Keep secrets and unrelated records out of model context, rendered output, traces, analytics, and logs. Check retention settings where the app relies on them. |
| Limits and failure handling | Bound tokens, tool calls, spend, and parallel work per applicable account or request. Enforce timeouts, cancellation, and safe failure. Check which external effects can be retried and where deduplication is enforced. |

Use ordinary fixture inputs to check scoped retrieval, saved memory, expected refusals at the tool gateway, approval state changes, safe rendering, and limits. Use deterministic model and tool stubs to assert application policy. Where an isolated provider setting is part of the guarantee, record verified configuration or an approved normal-flow check separately. Judge the application control from its enforcement and evidence. A model response on its own establishes only that response.
