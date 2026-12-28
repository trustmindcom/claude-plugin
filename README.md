# Evident for Claude

Ask Claude about your company's security, privacy, compliance and product ("do we encrypt at rest?", "are we SOC 2?") and it answers from your Evident workspace, with the source. Claude can also answer security questionnaires, RFIs and RFPs, fill vendor portals in your own browser, review and approve answers, manage knowledge and conflicts, and show you around the Evident app on screen.

On claude.ai and Claude Desktop, Claude shows its work in Evident's widgets: your open questionnaires, a questionnaire's status, answers to review, conflicts and inferred answers to decide one at a time, your documents and team, and a portal fill's progress. In Claude Code, which shows no widgets, it answers in text.

## Install

The plugin brings the Evident connector with it, so install the plugin, not just the connector. The step-by-step guides are on Evident's site, at https://evident.security/mcp/#setup:

- [For yourself, in Claude or Claude Code](https://evident.security/mcp/claude/)
- [For a Claude Team or Enterprise organization](https://evident.security/mcp/claude-teams/)
- [For yourself, in ChatGPT](https://evident.security/mcp/chatgpt/)
- [For a ChatGPT Business, Enterprise or Edu workspace](https://evident.security/mcp/chatgpt-workspace/)

Once Evident is connected, type `/evident:start` in Claude for a short first run.

## What's inside

- `.claude-plugin/` holds the Claude manifests. `.agents/plugins/marketplace.json` is the same marketplace in OpenAI's format, for ChatGPT and Codex; both point at this one plugin.
- `.mcp.json` connects the Evident MCP server at `https://mcp.evident.security/mcp`.
- `skills/evident` is one skill that Claude loads before its first Evident tool call: for questionnaire and review work (a file to fill in, how questionnaires are going, open questions, conflicts, approvals, a finished copy to save) and for any question about your company's own security, trust or product. Its `SKILL.md` holds the rules every task follows, including which widget to show for each request, and sends Claude to one short file in `references/` for each kind of work: one answer, a questionnaire file, a vendor portal, review, knowledge, connecting Vanta or Drata, setup, the tour of the app (`scripts/evident-guide.js`), and when to suggest a feature.
- `skills/fix-knowledge-base` is the "fix my knowledge base" skill. It sizes the job from Evident's latest knowledge review and open conflicts, checks that Claude can reach every tool the pages live in (Notion, Confluence, Google Drive, GitHub), researches what Evident couldn't settle, and offers the fixes that close the most problems first, in batches and with rules you set. It shows how sure Evident is about each item, and changes nothing until you approve the batch. `references/batches.md` holds its rules, batch formats and Evident actions.
- `commands/start.md` is the `/evident:start` first run.

## What the plugin sends to Evident

Claude talks to Evident only through Evident's tools, and sends only what a task needs:

- the questions you ask it to look up, as search text;
- files you ask it to upload: questionnaires (Word, Excel, CSV) and knowledge documents;
- on a vendor portal you fill in your own browser: the page address, and each question's text, field, choices and current value;
- answers you write, edit or approve, and the choices you make (resolving a conflict, assigning a question, changing a setting);
- which suggestions Claude offered and how you answered, whether you turned suggestions off, and how far a tour got.

## What Evident stores

- The files, questionnaires, answers and knowledge you send, in your organization's workspace, like anything added in the app.
- Who changed what and when: answer edits keep their author, and approvals, conflict resolutions and knowledge changes go in your organization's audit log. Ask Claude "what did you change today?" to see your own changes, with an undo where Evident has one.
- The words Claude uses in `capability_search`, and which capability it then runs, to improve how tools are matched.
- Usage events for each tool call: the tool name, whether it worked, and the ids of what it touched, plus the suggestion and tour progress above. They never carry text you wrote.

Evident never logs your conversation with Claude, your answers or your documents in these events.

## What it never does

- Press Submit on a portal. You submit.
- Pick a side in a knowledge conflict. You choose a side for each conflict, and can confirm the ones you've decided together.
- Write a price, discount or other commercial figure, or accept a contract term.
- Answer, fill or edit a questionnaire file on your computer. Claude reads it to identify its company, due date, products and instructions, then uploads it to Evident for answering.
- Look for answers or write them on its own. Evident writes the answers. Claude writes one only when you ask: your own answer as you gave it, or one built from sources you point it to outside Evident, saved only after you OK its exact text.
- Mix two clients' data, for service providers working for several companies. Claude reads across clients freely, but changes a client only in a chat that holds no other client's answers, documents or lookups; otherwise it suggests a new chat for that client. It changes several clients in one chat only when you ask for the same change in each, after listing every client and what will change, and waiting for your yes.
- Change a page in your Notion, Confluence, Google Drive or GitHub, or delete or stop syncing anything in Evident, without first showing every change in the batch and waiting for your yes. It names a permanent delete as permanent. It never edits a report, letter or certificate that an auditor, insurer or other third party issued.
- Fill a portal or change your knowledge (resolve a conflict, edit a saved answer, change a document's visibility, remove knowledge) without first saying what will change and waiting for your go ahead.

## Which Claude model

Some work needs a more capable model, and Claude says so before it starts:

- Quick questions and lookups work on any model.
- Anything that changes data, and whole questionnaires, need Sonnet or Opus.
- Filling a portal in your own browser needs Opus.
- Without browser controls, Claude helps you enable the built-in browser in Desktop Cowork or Claude in Chrome, then resume the same portal questionnaire. Claude never starts a fill in Evident's own browser.

## Suggestions and the tour

Claude suggests a feature rarely: only right after something you did, never one you declined, and never a paid feature you did not ask about. To stop suggestions, tell Claude "stop suggesting". To start them again, tell it "you can suggest things again". The setting is kept in Evident, not in Claude.

The on-screen tour runs only when you ask where something is or how to do it, or accept the one offer in `/evident:start`. "Stop suggesting" also stops that offer; if you decline it once, it is not offered again. It draws only on the Evident app, marks each bubble "Evident is showing this", and you can close it at any time. It never types your password. If the app asks you to sign in, Claude stops and waits for you.

## Keep a private copy up to date

If your organization keeps its own private copy of this plugin, [`.github/copy-evident-releases.yml`](.github/copy-evident-releases.yml) is a ready-made GitHub workflow that copies each new release into it once a day. The header of the file says how to set it up, and the [Claude Team and Enterprise guide](https://evident.security/mcp/claude-teams/) covers what to do in Claude.

## Uninstall

- In Claude Code, run `/plugin uninstall evident`. To also forget the marketplace, run `/plugin marketplace remove evident`.
- To disconnect Evident from claude.ai or the Claude desktop app, remove the Evident connector in Settings > Connectors.

Uninstalling removes the plugin from Claude. Your data in Evident stays in your workspace.

[Privacy policy](https://evident.security/privacy-policy/)
