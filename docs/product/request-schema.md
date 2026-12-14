# Request schema

This is a product contract, not a finalized storage or wire format.

| Field | Accepted input | Behavior |
| --- | --- | --- |
| Repo | `owner/repo` or repository URL | Optional for non-repository work. Resolve and validate before fetching; do not invent a repository. |
| Request type | Bug fix, Feature, Investigation, Review, Continue prior work | Routing hint; evidence may justify correction, which should be visible. |
| Goal | Free text | Desired outcome in the user's words. Do not replace it with a guessed implementation. |
| Context | Free text, reports, screenshots, relevant issue/PR links | Preserve provenance and distinguish user reports from independently retrieved evidence. |
| Done means | Findings only, Tested/pushed PR, Merge-ready, Merged, Deployed | Receiving-agent endpoint; never expands Nzube's own authority. |
| Constraints | Optional free text and model/harness preferences | Preserve unchanged behavior, dependencies, selected models, reasoning levels, and permissions. |

## Incomplete input

Accept rough notes and partial forms. If routine details are inferable, proceed with clearly identified assumptions. Ask a focused question only when correctness, scope, or authorization would otherwise be ambiguous. For a repository fix, a tested pushed PR is the normal conservative endpoint; a read-only investigation should remain read-only.

## Revision behavior

Retain original user input and subsequent revisions. Store each output's relationship to the exact request revision, source versions, and repository refs used. Editing inputs or sources should make an old output visibly stale. Refinement returns a complete replacement brief while preserving unaffected requirements.

## Proposed supporting records

An implementation may use Request, Attachment, GuidanceSource, EvidenceRecord, and PromptRevision entities. These names are suggestions, not mandated classes. Credentials do not belong in any exported request or prompt record.

## Attachment handling

Support text/Markdown and screenshots. Surface unsupported files and extraction or vision failures. A filename is not proof of contents. Preserve drafts on cancellation, offline edits, failed generation, and restart.
