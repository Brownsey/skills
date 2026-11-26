# Website and infrastructure controls

Use source, checked-in configuration, owner evidence, and normal-flow tests for the domains the application actually exposes. Test the shared enforcement point and an application journey where both matter. Review equivalent paths such as background jobs, exports, and alternate clients when they reach the same resource.

| Domain | Defensive checks |
| --- | --- |
| HTTP and identity | Verify route and API authorization, session rotation and logout, cookie flags, origin and CSRF settings, and separation of private and public cache entries. If the app uses federation, MFA, passkeys, API keys, or mTLS, check the relevant identity configuration and account lifecycle. |
| Browser and client | Review escaping and sanitization, safe navigation, cross-origin messages, client storage, service-worker scope, and what ships in the public bundle. Check that the server enforces permissions independently of rendered UI. |
| Cloud and deployment | Review preview and production settings, service identities and least-privilege grants, ingress and storage visibility, secret injection, and client/server configuration boundaries. Verify environment and account identity before relying on provider evidence. |
| Data isolation and lifecycle | Review access to objects, derived views, caches, search, exports, backups, and signed links. Use synthetic accounts to verify expected access and revocation. Review retention, deletion, migration, and restore controls when relevant. |
| Dependencies and release | Review lockfiles, dependency sources, CI permissions, build secrets, artifact provenance, and separation between preview and release credentials. Use approved dependency reports and examine the actual release configuration. |
| RPC, queues, and webhooks | Check schema validation, service identity, per-operation authorization, tenant-scoped routing, delivery authenticity, idempotency, and state consistency across retries. |
| Availability and spend | Review configured limits, quota scope, queue backpressure, bounded retries, timeouts, and recovery. Use ordinary boundary-value assertions for configured limits. |
| Native components | If the web app includes a native extension, binary parser, or FFI boundary, review bounds and lifetime invariants, build hardening, and dependencies. Use existing ordinary fixture tests where they cover the intended contract. |
| Mobile, desktop, and local interfaces | If the website has a wrapper or helper, check trusted origins, approved navigation and handoffs, webview bridge permissions, scoped helper requests, and data or session cleanup. |
