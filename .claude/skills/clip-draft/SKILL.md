---
name: clip-draft
description: Draft a CLPR Improvement Proposal (CLIP) from an idea, issue or discussion, using clips/clip-template.md and the rules of CLIP-0001 §6. Use when someone wants to propose a change to Protocol behavior.
disable-model-invocation: true
---

# clip-draft

Writes a CLIP draft for a human author. The author owns the proposal; the agent drafts and asks.

## Inputs

Ask for any that are missing:
- the problem, and the issue or discussion it comes from;
- the author's name, or names, for `authors`;
- the base release, the final version the CLIP is written against (see `README.md`);
- any approach the author already prefers.

## Steps

1. **Check the vehicle.** Only Protocol behavior needs a CLIP ([CLIP-0001 §5.2](../../../clips/clip-0001.md#52-what-each-change-needs)). If the change is errata, editorial, or only to the Recommendations or a Ledger Specification, say so and stop.
2. **Read the base text.** Read every module the change could touch, the related open issues in [protocol/open-issues.md](../../../protocol/open-issues.md), and existing CLIPs in `clips/` that it may depend on, supersede or conflict with.
3. **Copy the template.** Copy [clips/clip-template.md](../../../clips/clip-template.md) to `clips/clip-NNNN.md`, numbered as [CLIP-0001 §6.4](../../../clips/clip-0001.md#64-lifecycle) defines, unless the author gives a number. Add a row for it to the index in `clips/README.md`.
4. **Fill the front matter** as [CLIP-0001 §6.3](../../../clips/clip-0001.md#63-front-matter) defines:
   - `status: Draft`, `target-release: unscheduled`, and `clip:` set to the number of the file;
   - `modules`: every file in `protocol/` the change edits, including schemas and `open-issues.md`;
   - `ledger-impact`: every Ledger Specification document that must change with it;
   - `other-impact`: any other document that changes, such as the Recommendations or `clpr-overview.md`.
5. **Write the sections in order** ([CLIP-0001 §6.2](../../../clips/clip-0001.md#62-structure)):
   - Abstract.
   - Problem, citing the current text by section.
   - Approaches considered, each with its drawback, ending with the requirements.
   - Proposed solution: the complete design. State every rule, formula, encoding, field and rejection condition here, at the strength the author intends, because Section 5 does not repeat them.
   - Specification changes, organized by module: which sections of the base release change, and how, in a sentence or a short list each. Do not write replacement specification text. The text is written at integration, in the context of the other CLIPs of the version.
   - Compatibility and migration, for implementations, Ledger Specifications and existing channels. Name any open issue the CLIP resolves.
   - Security considerations, stated as properties and rules. Do not describe how an existing implementation can be attacked.
   - Open issues: every question you could not settle, for the author.
6. **Check it:**
   - every rule in the Proposed solution states the strength the author intends (MUST, SHOULD or MAY);
   - Section 5 names every section of the base release that the design affects, including references to anything it removes (search `protocol/`, `ledgers/` and `recommendations/` for them);
   - every document listed is changed, and no unlisted document is;
   - the change does not contradict a module it does not list.
7. **Hand it back.** Give the path of the draft and a list of the decisions the author must make. Do not commit unless asked.

## Limits

- Do not change specification files. A draft CLIP proposes a change; integration writes the text later (`clip-integrate`).
- Do not choose between options the author has not decided. Present them under Approaches considered or Open issues.
