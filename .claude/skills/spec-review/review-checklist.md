# Review checklist

## A. Normative strength and category

- Every added, removed or changed MUST, SHOULD or MAY is listed, with the request that asked for it. An unrequested change of strength is at least S2.
- A Protocol behavior change has an accepted CLIP behind it ([CLIP-0001 §5.2](../../../clips/clip-0001.md#52-what-each-change-needs)).
- Each rule sits in the right category:
  - **Protocol:** what every ledger must do to interoperate.
  - **Ledger Specification:** what one ledger's verifier API, bundle aggregation or proof scheme requires.
  - **Recommendations:** the advised design of a deployment, with no MUST.
- A rule moved into the Recommendations loses its force. Flag it unless the request said so.
- Non-normative documents (`clpr-overview.md`, `protocol/open-issues.md`) contain no keywords and no requirements.

## B. Consistency

- The rule is stated once, in its owning module. Other places link to it.
- No other module, ledger document or section of the Recommendations now contradicts the change. Search for the field, term or function name across the tree.
- Pseudocode and prose agree, and the pseudocode follows [protocol/conventions.md](../../../protocol/conventions.md).
- Schema changes in `protocol/schema/` or a `ledgers/` `schema/` directory match the prose: field numbers, types and deprecation marks.
- A `README.md` only orients: it says what its directory holds and lists the files. It states no rule; any rule in it is at least S2 and moves to a named document.
- Terms are used as [clpr-overview.md §7](../../../clpr-overview.md#7-vocabulary) defines them.
- Every changed heading still matches the links to it (`tools/spec_lint.py` checks this).

## C. Fidelity

- Every document the integrated CLIPs list under `modules`, `ledger-impact` and `other-impact` is changed, and nothing else apart from `releases/` and the CLIPs' front matter.
- The text implements each CLIP's Proposed solution, and covers every change its Specification changes section names.
- Each open issue a CLIP resolves is removed from `protocol/open-issues.md`, with the links to it.
- Each changed Protocol module has its `Last changed` updated and a History row naming the CLIP ([CLIP-0001 §7.1](../../../clips/clip-0001.md#71-integration)).
- Each Ledger Specification document that changed in a way implementers must act on has its `Revision` increased.
- `releases/` reflects the change when the version's release notes exist.

## D. Editorial and reads as a whole

- No version numbers, earlier drafts, "now", "no longer", "not yet specified", or implementation status appear in `protocol/`, `ledgers/` or `recommendations/` prose.
- Rules are stated in the present tense, one per sentence, with defined terms.
- Explanation belongs in the overview or the CLIP, not in normative text, unless one clause is needed for clarity.
- No security weakness, private name or unverifiable claim appears.
