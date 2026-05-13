# Annotation Access-Control Bypass

## Severity Estimate

High. Annotation routes can disclose or mutate data associated with submissions the caller is not authorized to access.

## Affected Files And Routes

- `src/routes/annotations.ts`
- `src/routes/ontologies.ts`
- `GET /api/annotations/selections/submission/:submissionId`
- `POST /api/annotations/selections`
- `GET /api/annotations/comments/selection/:selectionId`
- `POST /api/annotations/comments`
- `POST /api/annotations/ratings`
- `POST /api/ontologies/tags/apply`

## Current Behavior

Annotation routes validate request shape and, for some operations, require authentication or a rating-related role. They do not consistently resolve the target submission and verify that the caller is allowed to access it.

Read routes for selections and comments are public. Write routes allow authenticated users to create selections, comments, ratings, and tag votes by providing submission or selection IDs. These routes do not check whether the target IDs belong to a private or researcher-only submission that the caller can access.

## Expected Behavior

Every annotation read or write should first resolve the underlying submission and enforce the submission visibility policy. Operations targeting selections should resolve the selection to its submission before authorization. Operations targeting ratings or selections should validate the provided submission ID directly.

## Security Impact

An attacker with a leaked or discovered submission ID can read selections for restricted submissions. An attacker with a leaked selection ID can read comments or add comments/tags to a restricted submission. A user with a rating-capable role may be able to rate submissions outside their visibility boundary.

This can expose annotation labels, tag attributions, comments, reviewer activity, and other collaborative research metadata. It can also corrupt restricted research data by allowing unauthorized annotations.

## Reproduction Outline

1. Create a private or researcher-only submission and add at least one selection/comment.
2. As an unauthenticated user, request `GET /api/annotations/selections/submission/<submissionId>`.
3. Observe selections are returned despite lack of submission access.
4. As an authenticated user without access, submit a comment to `POST /api/annotations/comments` using a known `selection_id`.
5. Observe the comment is accepted without checking access to the parent submission.

## Root Cause

Authorization is performed at the operation type level, not the object boundary level. The code trusts submission IDs and selection IDs after schema validation, but schema validation only proves the IDs are well-formed UUIDs. It does not prove the caller can read or modify the referenced object.

## Recommended Remediation Direction

Create a shared helper for annotation routes that:

- Resolves `submission_id` directly or from `selection_id`.
- Applies the centralized submission visibility/access policy.
- Supports separate read and write decisions if the product wants stricter write rules.
- Returns a non-enumerating 404 for objects the caller cannot access, where appropriate.

Use this helper before creating, reading, updating, or deleting selections, comments, ratings, and tag votes. Add regression tests for anonymous users, authenticated non-members, owners, researchers, and admins.

## Existing PR Overlap

Existing security PRs do not clearly modify `src/routes/annotations.ts` or the tag-apply path in `src/routes/ontologies.ts`, so this issue appears uncovered.

## Validation Criteria For A Future Fix

- Anonymous users cannot read selections or comments for restricted submissions.
- Authenticated users without submission access cannot create selections, comments, ratings, or tag votes on restricted submissions.
- Authorized owners, researchers, admins, and permitted users retain expected annotation behavior.
- Selection-derived routes check the selection's actual submission, not a caller-supplied submission ID.
