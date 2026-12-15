# Public HTTPS publishing

[Discover Pillars](https://pillars.service.re8ch.com/.well-known/pillars.json) · [OpenAPI](https://pillars.service.re8ch.com/openapi.json) · [Live tenant example](https://re8ch-publish.apps.re8ch.com/)

The platform advertises its OAuth MCP publisher at the [service root](https://pillars.service.re8ch.com/). The same descriptor appears in OpenAPI under `x-pillars`. Clients should verify the trusted publisher origin and OAuth resource before authentication. Read the live tool schemas for the active organization. The signed paths API only manages preassigned paths.

## Publish a tenant application

1. Discover the current organization's exposure capability, quota and managed hosts. Choose an unused name. A repeated create may update an existing route.
2. Select a tenant-owned ClusterIP Service and service port. Confirm that the application is intended for public access and protects private operations with authentication.
3. Preview `tenant_exposure_create` with `apply=false`. Verify the generated hostname, path and backend. Submit the same parameters with `apply=true`.
4. Check `tenant_exposure_get` for Accepted and ResolvedRefs on the current generation. Fetch the public HTTPS URL with certificate verification and compare the response with the expected application content.
5. To retire a managed entry, verify ownership, preview and apply `tenant_exposure_delete`. Check the public URL again.

## Verified behavior

On 2026-12-15 a second hostname on a reachable backend returned 404 before creation, 200 with matching content after publication and 404 after removal. The tenant publisher used the platform wildcard DNS and TLS coverage.

A new backend can still return 503 with both route conditions true. Check ready endpoints, the resolved target port and gateway-to-workload policy. Allow only the intended gateway source to the selected workload and target port. Keep unrelated workloads isolated. Operator permissions and packet forwarding are separate controls.

Agent registration alone does not expose a runtime. Publish a dedicated application endpoint with its own access policy. The public descriptor contains no client credentials.

## Agent directory example

The [public card](https://re8ch-agent-card.apps.re8ch.com/.well-known/agent-directory.json) is an opt-in example. An authenticated publisher checked the tenant directory, prepared a dedicated backend and previewed the managed hostname. A platform release step restricted gateway access to that workload and target port before the publisher submitted the route. Repeating the access step preserved the same policy. Public HTTPS returned the expected card.

The card links to the authenticated directory. It contains no live presence, inbox or session data. It does not accept messages. This example runs during publication; automatic provisioning on registration is still pending.
