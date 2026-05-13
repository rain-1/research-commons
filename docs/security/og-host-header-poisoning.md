# OG Host Header Poisoning

## Severity Estimate

Medium. Open Graph metadata can contain attacker-controlled absolute URLs when the application derives its base URL from untrusted request headers.

## Affected Files And Routes

- `src/routes/og-meta.ts`
- OG middleware for `/c/:submissionId`
- OG middleware for `/submissions/:submissionId`

## Current Behavior

When `BASE_URL` is unset, the OG middleware builds `baseUrl` from `X-Forwarded-Proto`, `req.secure`, and `req.headers.host`. It then uses that value for canonical URLs, `og:url`, and `og:image`.

The code does not validate that `Host` or `X-Forwarded-Proto` belong to an expected public origin before reflecting them into the generated HTML.

## Expected Behavior

Absolute URLs in generated metadata should be derived from a trusted configured origin or a strict allowlist of known hostnames. Untrusted request headers should not control canonical or social-preview URLs.

## Security Impact

If the app is reachable through a proxy or hosting layer that forwards arbitrary `Host` headers, an attacker can request a legitimate submission path with a malicious host value and receive OG HTML pointing to attacker-controlled URLs.

This can support phishing, social-preview spoofing, cache poisoning in intermediary systems, or incorrect canonical indexing. The risk is higher if a CDN, reverse proxy, crawler cache, or shared preview system caches the poisoned response.

## Reproduction Outline

1. Run the app without `BASE_URL` configured.
2. Send a crawler-like request to `/submissions/<submissionId>` with `Host: attacker.example`.
3. Observe that the generated `og:url`, `og:image`, canonical link, and body link use `attacker.example`.
4. Repeat with manipulated `X-Forwarded-Proto` if the deployment trusts forwarded headers.

## Root Cause

The OG middleware falls back to request headers for public URL construction. `Host` and forwarded protocol headers are attacker-controlled unless the deployment layer normalizes and validates them before the request reaches the app.

## Recommended Remediation Direction

Require an explicit trusted public origin for production OG metadata:

- Prefer a mandatory `BASE_URL` or `APP_URL` value for production.
- Validate the configured URL at startup.
- If header fallback is retained for development, gate it behind `NODE_ENV !== 'production'`.
- Optionally add an allowed-host list and reject unexpected hosts before generating metadata.

Add tests that verify hostile `Host` and `X-Forwarded-Proto` headers do not appear in generated OG HTML in production-mode configuration.

## Existing PR Overlap

Existing security PRs mention trust-proxy and CORS hardening but do not clearly change `src/routes/og-meta.ts`, so this issue appears uncovered.

## Validation Criteria For A Future Fix

- Production OG metadata always uses the trusted configured origin.
- Requests with attacker-controlled `Host` headers do not affect `og:url`, `og:image`, canonical links, or body links.
- Development fallback behavior, if retained, is clearly limited to non-production environments.
- Startup fails or warns loudly when production has no trusted public base URL configured.
