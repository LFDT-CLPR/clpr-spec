---
name: clip-integrate
description: Integrate one or more accepted and scheduled CLIPs into the CLPR Specification, as CLIP-0001 §7.1 defines - write the text of the listed documents, update headers, History tables and revisions, remove resolved open issues, and prepare the integration PR for an Editor. Use only when a human asks to integrate named CLIPs.
disable-model-invocation: true
---

# clip-integrate

Writes the specification text for one or more scheduled CLIPs, in a single change set for one integration PR.

## Preconditions

Check all of these for each CLIP before editing, and stop if any fails:
- The CLIP is in `clips/` with `status: Scheduled` and a `target-release` that is the version open on `main` ([CLIP-0001 §6.4](../../../clips/clip-0001.md#64-lifecycle), [§7.2](../../../clips/clip-0001.md#72-releasing-a-version)).
- Every CLIP named under `requires` is already integrated, or is integrated in the same change set.
- The CLIP's `base-release` matches the current text. If the documents have changed since, list the conflicts for the human ([CLIP-0001 §6.5](../../../clips/clip-0001.md#65-rules), rule 4).

## Steps

1. **Read each CLIP fully,** especially its sections 4 (Proposed solution), 5 (Specification changes) and 6 (Compatibility and migration), and every document it lists under `modules`, `ledger-impact` and `other-impact`. Read the other CLIPs scheduled for the same version that change the same sections.
2. **Write the text.** Section 4 defines each design and section 5 names the sections that change and how. Section 5 does not give the text: write it for each listed document, so that it implements every CLIP in the change set.
   - The result reads as a whole: integrate the new rules into the existing structure, with no "this CLIP changes" or version wording in the prose.
   - Keep each rule in one place, and update every link to a heading you had to change. Ask before renaming a heading.
   - If a CLIP is ambiguous, conflicts with a document, or conflicts with another scheduled CLIP, stop and ask. Do not resolve it yourself.
3. **Update each changed Protocol module's header and History** ([CLIP-0001 §7.1](../../../clips/clip-0001.md#71-integration)). Schema files and `protocol/open-issues.md` carry none.
   - Set `Last changed` to the target version.
   - Add a History row for each CLIP that changed the module: the version, and the CLIP number with a one-line summary of the change.
4. **Write the Ledger Specification changes** listed under `ledger-impact`. Increase a document's `Revision` when implementers must act on the change. Tell the human which ledgers' scoped Maintainers must review it.
5. **Remove resolved open issues** that each CLIP's section 6 names from `protocol/open-issues.md`, and the links to them.
6. **Update the release notes** for the target version in `releases/`, if the file exists: list each CLIP and the documents it changed. Ask before creating the file.
7. **Prepare the status changes.** Draft each CLIP's front-matter edit to `status: Integrated`. An Editor decides when to apply them.
8. **Check the result:**
   - run `python3 tools/spec_lint.py` until it is clean;
   - search the tree for the terms, fields and functions each CLIP touches, to catch places that still state the old rule;
   - run `spec-review` on the change, or ask the human to.
9. **Hand it back.** List every file changed, each header and History update, the open questions, and the review findings, and draft the PR description, naming each CLIP and its milestone.

## Limits

- Integrate each CLIP completely. Several CLIPs scheduled for the same version may share a change set, which is simpler when they change the same sections; a version never contains part of a CLIP ([CLIP-0001 §6.5](../../../clips/clip-0001.md#65-rules), rule 5, [§7.1](../../../clips/clip-0001.md#71-integration)).
- Do not merge, label, or change the milestone. Do not apply a status change without an Editor's decision.
