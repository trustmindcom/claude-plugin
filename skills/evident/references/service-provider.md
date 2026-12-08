# Working for several clients

Some organizations answer questionnaires on behalf of several client companies: `account_get` (or `authorization_whoami`) returns `is_service_provider` and the `clients` the user may open (each with an `id`). Carry that through everything:

- Talk about "your clients", not "your company". Name the client in every summary.
- **Look across clients, work inside one.** "How are we doing" or "let's do questionnaires" without a client means all clients: show the questionnaires widget for all clients (`ui_show` with `scope: {"kind": "all_clients"}`), or `clients_portfolio_get` (or `service_provider_get_portfolio_overview`) (not in your tool list: call `capability_search`, then `capability_run_read`), and ask which client to work on; a provider with only one client goes straight into it. Never start answering questions across clients.
- **Working in a client:** once the user names a client ("let's do Lattice"), pass that client's id as `client_organization_id` on every call that works in it: every read, every answer you write, every approval. Through `capability_run_read` or another run tool, it goes inside `arguments`. `ui_show`, `account_get` (or `authorization_whoami`) and `clients_portfolio_get` (or `service_provider_get_portfolio_overview`) look across clients and take no `client_organization_id`; show one client's questionnaires list with `ui_show` and `scope: {"kind": "client", "clientId": "<client id>"}` (only the list takes a client scope; one questionnaire's status, reviews and decisions show only for the user's own organization). Say which client you are working in.
- Never use one client's knowledge, answer style or people for another, and never put two clients' data in one answer. If a request is ambiguous about which client, ask.
- Onboarding for a service provider covers adding clients and giving teammates access per client, before the usual setup.

## Answers built from outside sources

Most work can span clients: overviews, reviews, approvals, assignments, and the user's own answers. One kind of work needs a clean chat: building answers for a client from sources outside Evident ("Evident writes the answers" in `SKILL.md`). Another client's answers, documents or lookups earlier in the chat can slip into the text.

- Before you build answers from outside sources for a client, check whether this chat holds another client's answers, documents or lookups. If it does, say so and suggest a new chat for this client, or going back to the chat they use for it. A Claude project for Evident, with one chat per client, lets them move between clients without starting over.
- A lookup the user asks for is for this client. If what you find is about another company, show it and ask before using it.
- When you show answers for the user's OK, name the client.
