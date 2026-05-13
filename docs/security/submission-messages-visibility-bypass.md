# Submission Messages Visibility Bypass

## Severity Estimate

High. Private or researcher-only submission content can be disclosed to unauthenticated users who know a submission UUID.

## Affected Files And Routes

- `src/routes/submissions.ts`
- `GET /api/submissions/:submissionId`
- `GET /api/submissions/:submissionId/messages`

## Current Behavior

`GET /api/submissions/:submissionId` checks `submission.visibility` before returning submission metadata. The `private` visibility is limited to the owner or admins, and `researcher` visibility is limited to the owner, researchers, or admins.

`GET /api/submissions/:submissionId/messages` loads and returns the message list without applying the same visibility decision. It only redacts messages that were separately marked as hidden.

## Expected Behavior

Every route that returns submission-scoped data should enforce the same visibility policy before returning any content. A caller that cannot access a private or researcher-only submission should receive a 403 or a non-enumerating 404 before messages are loaded or returned.

## Security Impact

An attacker who obtains a submission UUID can directly request the messages endpoint and read the full conversation/document content even when the submission itself is private or researcher-only. UUID guessing is not the main threat; UUIDs may leak through logs, browser history, referer headers, shared screenshots, folders, exports, or collaborator links.

This can expose sensitive research notes, participant conversations, hidden prompt context, model outputs, documents, or other private material stored in messages.

## Reproduction Outline

1. Create a submission with `visibility` set to `private` or `researcher`.
2. As an unauthenticated user, request `GET /api/submissions/<id>` and observe that access is denied.
3. As the same unauthenticated user, request `GET /api/submissions/<id>/messages`.
4. Observe that the route returns message content instead of denying access.

## Root Cause

Submission visibility checks are implemented inline in selected routes rather than centralized and reused for all submission-scoped endpoints. The messages route only considers hidden-message redaction and does not first verify whether the caller can access the submission at all.

## Recommended Remediation Direction

Introduce a shared submission authorization helper that:

- Resolves optional authentication from the request.
- Loads current user roles from the user store, not only token claims.
- Applies the same `public`, `unlisted`, `researcher`, and `private` rules consistently.
- Is used by all submission-scoped read and write routes before returning or mutating data.

Add HTTP-level regression tests for private, researcher, unlisted, and public submissions against both metadata and messages endpoints.

## Existing PR Overlap

Existing security PRs cover JWT hardening, XSS, rate limiting, CORS, dependency audits, and some submission schema hardening. They do not clearly cover this messages endpoint visibility bypass.

## Validation Criteria For A Future Fix

- Anonymous users cannot fetch messages for private or researcher-only submissions.
- Authenticated users without the required role cannot fetch researcher-only messages unless they own the submission.
- Owners and admins retain access.
- Public and unlisted access remains consistent with the intended product policy.
