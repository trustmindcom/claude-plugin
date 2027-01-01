# Rules, batches and changes

How to offer rules, show a batch, and make each kind of change. Every change here runs only after the person's yes to it.

## Rules

A rule clears many problems with one decision. Offer the two or three that would clear the most of what is actually there, each with what it would close: "Applying every confirmed fix fixes 18 problems on 11 pages." Don't offer a rule that matches nothing. Then ask: "Any rules of your own? For example, 'the Security Policy wins over any FAQ page'."

Principles:

- A rule only selects items. Each rule becomes a batch, and the batch is shown in full before anything changes.
- Rules never cross the safety lines: no third-party documents, no conflicts settled by a rule, no not-backed item treated as settled.
- A rule the person writes is said back in one line, with what it matches, before it becomes a batch. If it is ambiguous, ask once.
- Rules last for this conversation only. Say so if the person asks.

Examples, when they fit what's there:

- **Apply every confirmed fix.** Every `fix_page` action with basis checked, grouped by tool. Not-backed actions and third-party documents stay out, and so does a fix whose page or saved answer is a side of an open conflict: the review can mark it checked on a weak quote while what it changes is still disputed. Offer that fix on its own, naming the conflict and its two sides.
- **Remove old customer questionnaires' saved answers behind several conflicts.** A customer questionnaire that is completed or submitted (never one still in progress), dated before a cut-off (suggest two years; the person picks), whose saved answers are a side of two or more open conflicts. Find each conflict's sides with `knowledge_conflict_get` (or `conflict_get`), and status and dates with `questionnaires_list` (or `questionnaire_list`); say which date you used. Show each questionnaire's name, status, date and the conflicts behind it. Offer, for each: remove every saved answer from it (`knowledge_answer_bulk_delete` with `{"questionnaire_id": ...}`; its first call gives the count), or only the ones the review flagged (its `remove_saved_answers` or `remove_questionnaire_answers` action with that `questionnaire_id`). Deleting the questionnaire itself is not the fix: its saved answers stay in answers. Removing answers leaves the other side of each conflict standing. Count a conflict closed only when Evident no longer lists it as open.
- **Stop syncing pages the source marks archived.** Every tidy-up step that stops syncing a page held back as archived; optional, because answers already leave it out. Stopping the sync takes the page out of Evident until someone includes it again; the page stays at its source.
- **Archive exact copies.** For a page the review held back as a copy, archive the copy at its source and keep the original it names.
- **One source wins over another.** From the person ("the Security Policy wins over any FAQ page"): every not-backed disagreement between those sources is fixed on the losing side, after you have read both sides.

## Showing a batch

Start with one line, in plain words: the rule, how many changes, how many problems it fixes, and how many are confirmed, not confirmed, or the person's own call. Then every change, each in full, grouped by tool and page. For more than 15 changes, show them in parts of up to 15, each part approved on its own. Then ask: run all of them, drop or edit any, or skip the batch.

**A change to words on a page:**

- how sure: "Confirmed:" naming the source that settles it, or "Not confirmed:" with your recommendation and what you read;
- the page by its real title and place, with its link;
- why, in a line;
- **Now:** the current words, exactly as on the page (read the page first; if the words are gone, say the page changed since the review and leave the item out);
- **New:** the replacement words.

**A change to a whole page at its source** (archive, delete, move or merge): the basis, the page by title, place and link, why, what happens to the page, and where its content stays. Offer to archive rather than delete. Delete a page at its source only when the person asks for that exact deletion, and say whether the source keeps it in its trash; if it doesn't, or you can't tell, say the delete is permanent.

**In GitHub:** a change goes in as a pull request, unless the person asks for a commit to a named branch. Say which in the batch.

**No connector for the tool:** the change is shown the same way, marked "to make by hand". Say that the current words are the review's quote, not checked against the page.

**A file uploaded to Evident:** the person changes their own copy of the file. Replacing the file in Evident is two changes, each shown and approved: upload the new version (`references/knowledge.md` in the `evident` skill), then delete the old one, which is permanent.

**A change in Evident:** what it does, to what (by name), what it settles and what it leaves standing, and whether it can be undone ("Actions" below).

## Finding the source tool

From the page's link: `notion.so` or `notion.site` is Notion, `atlassian.net` is Confluence, `docs.google.com` or `drive.google.com` is Google Drive, `github.com` is GitHub. A page with no link can take its tool from another item naming the same page with the same place. Otherwise, a page with no link or another address (a company's own Confluence server, a website, Drata) is unknown: ask the person where the page lives. A connector that can only read counts as missing for changes, but can still be used for research.

## Actions

Each step in the review's instructions gives its exact call: use that. The table is what each kind of step does, and how to make it from a card action's `kind` and ids when the instructions don't give the call. If a tool is not in your tool list, call `capability_search` with what you want to do, then the run tool it names, with the tool's name and arguments.

| `kind` | How | Undo |
| --- | --- | --- |
| `fix_page` | Edit each of its `pages` at its source through the connector, as its fixes say; one fix can span pages in several tools (its `title` names them). A saved answer: `knowledge_answer_update` with `{"entry_id": its item_id, "answer_text": ...}` | The source's own history; a saved answer keeps its earlier versions |
| `stop_syncing` | For each of `synced_items`: read the selection of its `root_id`, leave the item out of it, and save it (below) | Include the item again |
| `remove_upload` | `knowledge_document_delete` (or `knowledge_base_remove`) with `{"target": {"kind": "document", "document_id": ...}}`. With older versions, that call only lists them: ask which to remove, then add the `scope` ("Documents" in the `evident` skill's `references/knowledge.md`) | None: permanent |
| `remove_questionnaire_answers` | Every saved answer the questionnaire had at review time, all of them flagged: delete each of its `pages` as for `remove_saved_answers`. Answers saved since stay, and so does the questionnaire | Each saved answer can be restored with `knowledge_answer_restore` |
| `remove_saved_answers` | `knowledge_answer_delete` with `{"entry_id": ...}`, once for the `item_id` of each of its `pages`, after the one yes to the batch | Each can be restored with `knowledge_answer_restore` |
| `answer_question` | Ask the person (SKILL.md, steps 5 and 6) | n/a |

Other Evident changes:

| Change | Tool | Undo |
| --- | --- | --- |
| Delete a whole questionnaire, only when the person asks | `questionnaires_delete` (or `questionnaire_delete`) with its ids. It fixes nothing: its saved answers stay in answers | Restorable from the dashboard for 30 days |
| Put a held-back page or saved answer back in answers | `knowledge_document_use_again` with `{"document_ids": [...]}` or `{"saved_answer_ids": [...]}` | None from here; later reviews won't hold it back again |
| Settle a conflict | `references/knowledge.md` in the `evident` skill: the person decides each one, and the decided ones go in one call | Depends on the choice |
| Fix a contradiction the review found in Evident only, when the person can't or won't edit the page | `knowledge_review_contradiction_open` with `{"review_id": the card's review_id, "fix_number": the fix's number}`. It opens the conflict card, or finds the one already there, and never settles it. Its `status`: `open` (settle that `conflict_id` as for any conflict, on the person's choice), `settled`, or `not_supported` / `not_a_conflict` / `unavailable` with a `reason` (for example, the page changed since the review). If the tool isn't offered, the fix stays at the source or on the by-hand list | Depends on the choice; the page still says the old thing |

- **Removals confirm in two calls.** A delete or bulk removal's first call changes nothing: it returns a summary and a `confirmation_nonce`. Put that summary in the batch you show. After the person's yes, call again with the same arguments plus that `confirmation_nonce`. If the host shows its own confirmation, the person answers there too.
- **Stopping a sync** changes the source's whole selection. First read it with `integrations_source_browse` (view `selection`, the action's `root_id`): its mode, includes, excludes, generation and owner generations. For each item: take out of `includes` an entry of type `file` with its `item_id` (keep an entry of type `folder`, such as a Notion page selected with its subpages, so only the page itself stops), and add `{"item_id": ..., "type": "file"}` to `excludes`. An include of type `file` keeps a page syncing whatever the excludes say, so excluding it alone stops nothing. Save the whole selection back with `integrations_source_selection_save`, `root_id`, `expected_generation` and `owner_generations` unchanged. Its confirmation says how many items the save stops syncing and whether it deletes their synced copies from the Knowledge Base: tell the person both. When the count is not the number of pages you meant to stop, don't confirm; fix the selection and save again. Show the pages that will stop syncing; nothing else changes.
- **Use again** is for when the person wants a held-back page or saved answer back in answers: name it, say later reviews won't hold it back again, and wait for a yes.

## Counting progress

- **An Evident change** (answers removed, an upload deleted, a sync stopped, a conflict settled) closes its problems at once, when the tool reports success. A conflict counts as closed only when Evident no longer lists it as open, so list the open conflicts again after the batch.
- **A fix at the source** is fixed when the page reads the new words on a second read, but it reaches Evident only at the source's next sync. Say so: "That closed 7 problems; 5 more are fixed at the source and close when Evident next syncs. 40 left." A conflict that depends on that page closes then too.
- **A question** is closed when the person answered it and its pages were changed.
- **A tidy-up step** (deleting or unsyncing what Evident already held back) closes no problem. Say what it removed instead: "Deleted 20 copied saved answers Evident had already set aside. Still 45 left."

Name what failed or was left out, and why.
