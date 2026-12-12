# Working for several clients

Some organizations answer questionnaires on behalf of several client companies: `account_get` (or `authorization_whoami`) returns `is_service_provider` and the `clients` the user may open (each with an `id`). Carry that through everything:

- Talk about "your clients", not "your company". Name the client in every summary.
- **Start across clients.** "How are we doing" or "let's do questionnaires" without a client means all clients: show the questionnaires widget for all clients (`ui_show` with `scope: {"kind": "all_clients"}`), or `clients_portfolio_get` (or `service_provider_get_portfolio_overview`) (not in your tool list: call `capability_search`, then `capability_run_read`), and ask which client to work on; a provider with only one client goes straight into it. Never start answering questions across clients.
- **Name the organization on every call.** Once the user names a client ("let's do Lattice"), pass that client's id as `client_organization_id` on every call that works in it: every read, every answer you write, every approval. Through `capability_run_read` or another run tool, it goes inside `arguments`. Work in the user's own organization is named the same way, with its own id: leaving the id out never means "my organization". If you don't have that id, a call that names no organization is refused with the organizations to choose from, the user's own marked; take it from there. `ui_show`, `account_get` (or `authorization_whoami`) and `clients_portfolio_get` (or `service_provider_get_portfolio_overview`) look across clients and take no `client_organization_id`; show one client's questionnaires list with `ui_show` and `scope: {"kind": "client", "clientId": "<client id>"}` (only the list takes a client scope; one questionnaire's status, reviews and decisions show only for the user's own organization). Say which organization you are working in.
- Onboarding for a service provider covers adding clients and giving teammates access per client, before the usual setup.

## Read across clients, change one client per chat

Reading several clients does no harm on its own; the harm comes when something read in one client is written into another. So the line is between reading and changing.

- **Read across clients freely.** Status, overviews, comparisons and lookups in several clients can share one chat. Never put two clients' data in one answer, and name the client beside everything you show.
- **Change one client per chat.** A change is anything that writes to Evident: an answer, an approval, an assignment, a setting, a document, a connection. Once this chat has changed one client, and the user asks for a change in another, say so and suggest a new chat for that client, or the chat they already use for it. A Claude project for Evident, with one chat per client, lets them move between clients without starting over. If they still want it here, treat it as a change in several clients, below.
- **Several clients in one chat only on a yes.** When the user asks for the same change in several clients ("assign this to Dana in all my clients"), first list every client you will change and what will change in each, and wait for their yes. Then make one call per client, each naming its client, and report the result client by client. A client added later needs its own yes.
- **Never use what you read in one client to write into another:** not its knowledge, answers, answer style, documents or people. If a request is ambiguous about which client, ask.

## Answers built from outside sources

Building answers for a client from sources outside Evident ("Evident writes the answers" in `SKILL.md`) needs a clean chat: another client's answers, documents or lookups earlier in the chat can slip into the text, even when this chat has changed nothing.

- Before you build answers from outside sources for a client, check whether this chat holds another client's answers, documents or lookups. If it does, say so and suggest a new chat for this client, or going back to the chat they use for it.
- A lookup the user asks for is for this client. If what you find is about another company, show it and ask before using it.
- When you show answers for the user's OK, name the client.
