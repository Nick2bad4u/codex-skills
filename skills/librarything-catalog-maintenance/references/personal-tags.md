# Audit and Normalize Personal Tags

## Build a tag vocabulary from the member's export

1. Scope the audit to the member's chosen collections. Obtain a fresh export that contains the tags and a stable member book identifier where available. Keep an untouched copy. Inventory the exact tag strings, counts, and book assignments. Count a tag once per book and keep distinct physical copies separate.
2. Flag spelling, capitalization, punctuation, spacing, and singular or plural variants for review. Use normalized strings to find candidates while retaining the original strings. Compare the assigned books before merging synonyms. A rare tag can carry a useful distinction.
3. Choose a preferred term for each concept and document what it means, when to apply it, and which variants it replaces. Reuse it on future books. Use a simple convention such as lowercase topic labels, while preserving meaningful case for names or acronyms. Prefer labels that help the member retrieve books by subject, purpose, or another distinction they use.
4. Look for missing tags only when the book's contents or reliable evidence support them. Check which tags overlap and which are narrower. Preserve deliberate collection, reading-status, and other organizational choices. Tag normalization does not call for changing a collection or community tag alias.

| Example                                                              | Proposed treatment                                                                                               |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `cactus`, `cacti`, `Cacti`                                           | Propose `cacti` for the same topic after checking where the variants appear.                                     |
| `cacti` and `succulents`                                             | Keep the concepts distinct. Use both where the book treats both as subjects.                                     |
| `mushrooms`, `fungi`, and `mycology`                                 | Preserve scope differences. Apply each term only where it describes the book or the member's intended retrieval. |
| `field guide`, `species identification`, and `illustrated reference` | Keep format, purpose, and presentation distinct. A book can qualify for more than one.                           |

A broad tag such as reference may cover different books for different reasons. Preserve unclear occurrences and review any proposed narrower tags book by book.

## Prepare and verify the cleanup

- Return a reviewable mapping with the old tag, proposed tag, member book IDs or verified copy identifiers affected, reason, and whether it applies to every occurrence or only a subset. Defer a row when only a title or a shared ISBN is available and the copies cannot be distinguished. Include uncertain mappings and any credible missing tags. Show affected counts and retain distinct vocabulary when the intention is unclear.
- For a true catalog-wide rename, have the member use the edit action on the personal **Your Books → Tags** view if available. Check every occurrence in a complete catalog export or in Your Books with all collections selected before applying a global rename. For a subset, have the member filter their books, inspect the selected copies and count in **Power Edit**, add the preferred tag, verify it, then remove the old variant from that same set. For case-only changes, remove the old spelling only if the preferred spelling persisted and the site can remove the old spelling independently. Use a small first batch and clear the selection before the next batch.
- Compare the new export or member-provided screenshots with the plan. Verify the expected tags on the edited records and spot-check overlapping or untouched labels. Keep the original assignment list for recovery and use Edit History when the relevant operation is supported.
- Personal retagging changes the member's catalog. Community tag combinations affect shared discovery. See [shared metadata](shared-metadata.md) if the request explicitly concerns LibraryThing's shared tag aliases.

## Sources

- [LibraryThing's tag and alias model](https://www.librarything.com/services/feeds/tags)
- [LibraryThing's current Your Books and Power Edit announcement](https://www.librarything.com/topic/387028)
- [LibraryThing's tag replacement discussion](https://www.librarything.com/topic/370336)
- [LibraryThing export settings](https://www.librarything.com/export)
