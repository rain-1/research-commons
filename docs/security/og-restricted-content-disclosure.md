# OG Preview Restricted Content Disclosure

## Severity Estimate

Medium. Researcher-only submission content can be disclosed through unauthenticated Open Graph preview endpoints.

## Affected Files And Routes

- `src/routes/og-meta.ts`
- `GET /api/og-image/:submissionId`
- OG middleware for `/c/:submissionId`
- OG middleware for `/submissions/:submissionId`

## Current Behavior

The OG image endpoint and crawler middleware block submissions with `visibility === 'private'`. They do not block submissions with `visibility === 'researcher'`.

For non-private submissions, the OG code loads messages and includes the title, participant name, and preview text from the pinned or first message in either the generated PNG or HTML meta description.

## Expected Behavior

OG previews should only expose content that is intended for unauthenticated public sharing. If `researcher` submissions require authentication in the normal application, the OG preview path should not disclose their content to crawlers or unauthenticated requesters.

## Security Impact

Anyone with a researcher-only submission UUID can request the OG image endpoint and receive a generated image containing the title, participant name, and message text. Crawlers or link preview tools can also receive this content through the middleware path.

This can leak sensitive research context even if the main submission page is intended to be role-restricted. It may also persist in third-party preview caches after a link is shared.

## Reproduction Outline

1. Create a submission with `visibility` set to `researcher`.
2. Ensure the first or pinned message contains non-public content.
3. Request `GET /api/og-image/<submissionId>` without authentication.
4. Observe that the response is a generated preview image containing restricted content.
5. Request `/submissions/<submissionId>` with a crawler-like user agent and observe generated OG HTML rather than an access denial.

## Root Cause

The OG preview access check only treats `private` as restricted. It does not reuse the main submission visibility policy and does not account for `researcher` visibility requiring authenticated roles.

## Recommended Remediation Direction

Decide the intended preview policy explicitly:

- If OG previews are public-only, allow previews only for `public` and possibly `unlisted` submissions.
- If previews should support restricted content, require signed preview tokens or authenticated access rather than crawler-wide access.

Centralize this decision in a helper shared by the OG image endpoint and crawler middleware. Add tests for `public`, `unlisted`, `researcher`, and `private` submissions.

## Existing PR Overlap

Existing security PRs do not clearly change `src/routes/og-meta.ts`, so this issue appears uncovered.

## Validation Criteria For A Future Fix

- Unauthenticated requests to OG endpoints do not expose researcher-only submission titles, participants, or message text.
- Private submissions remain blocked.
- Public and any intentionally shareable unlisted submissions still generate previews.
- Middleware and `/api/og-image/:submissionId` enforce the same policy.
