# Submission Systems Access-Control Bypass

## Severity Estimate

Medium to high. Authenticated users can mutate ontology/ranking associations on submissions they may not control, and unauthenticated users can read submission-system metadata for restricted submissions.

## Affected Files And Routes

- `src/routes/ontologies.ts`
- `src/routes/rankings.ts`
- `src/routes/submission-systems.ts`
- `POST /api/ontologies/attach`
- `GET /api/ontologies/submission/:submissionId`
- `POST /api/rankings/attach`
- `GET /api/rankings/submission/:submissionId`
- `DELETE /api/rankings/submission/:submissionId/system/:systemId`
- `GET /api/submission-systems/:submissionId/ontologies`
- `GET /api/submission-systems/:submissionId/ranking-systems`

## Current Behavior

The attach routes require authentication, but they do not verify that the caller owns, administers, or can otherwise modify the target submission. The read routes return ontology/ranking associations for a supplied submission ID without enforcing the submission visibility policy. The ranking detach route requires authentication but does not verify caller authority over the target submission.

## Expected Behavior

Submission-system reads should follow the same access policy as the underlying submission. Attach and detach operations should require an explicit mutation permission, such as submission owner, admin, or a researcher role if that is the intended product rule.

## Security Impact

An authenticated attacker can attach ontology or ranking systems to submissions they should not be able to modify. This may affect how restricted submissions are displayed, annotated, ranked, exported, or interpreted in downstream workflows.

Unauthenticated or unauthorized users can query attached ontology/ranking metadata for private or researcher-only submissions. Even if message content is not returned by these routes, system associations and topic-derived systems can reveal research category, methodology, review criteria, or sensitive project context.

## Reproduction Outline

1. Create a private or researcher-only submission as one user.
2. As a different authenticated user without access, call `POST /api/ontologies/attach` or `POST /api/rankings/attach` with the restricted submission ID.
3. Observe the association is created.
4. As an unauthenticated or unauthorized user, call `GET /api/submission-systems/<submissionId>/ontologies`.
5. Observe system metadata is returned without checking submission access.

## Root Cause

The ontology/ranking association routes treat submission IDs as sufficient authority once request schema validation succeeds. Authorization is not centralized around the submission boundary, and the system routes do not reuse the visibility checks from submission metadata access.

## Recommended Remediation Direction

Add shared authorization helpers for submission-scoped system routes:

- `canReadSubmissionSystems(req, submissionId)` should mirror submission read access.
- `canModifySubmissionSystems(req, submissionId)` should require owner/admin/researcher according to product policy.
- All attach, detach, and combined system read routes should call these helpers before touching SQLite association tables.

Add tests covering private, researcher, unlisted, and public submissions for both read and mutation operations.

## Existing PR Overlap

Existing security PRs do not clearly change `src/routes/ontologies.ts`, `src/routes/rankings.ts`, or `src/routes/submission-systems.ts`, so this issue appears uncovered.

## Validation Criteria For A Future Fix

- Unauthorized users cannot read ontology/ranking associations for restricted submissions.
- Unauthorized authenticated users cannot attach or detach systems on submissions they do not control.
- Authorized owners, admins, and any explicitly permitted researcher role retain expected behavior.
- Topic-derived system lookups do not reveal restricted submission tags to unauthorized callers.
