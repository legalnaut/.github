<p align="center">
  <a href="https://legalnaut.com/"><img src="logo.svg" alt="Legalnaut" width="360"></a>
</p>

<h3 align="center">A case intelligence workspace for litigation teams and their customers.</h3>

<p align="center">Every fact and contradiction anchored to the document it came from.</p>

<p align="center">
  <a href="https://legalnaut.com/">Website</a> ·
  <a href="https://legalnaut.com/features">Features</a> ·
  <a href="https://legalnaut.com/mcp-server">MCP server</a> ·
  <a href="https://legalnaut.com/demo">Live demo</a> ·
  <a href="https://legalnaut.com/pricing">Pricing</a> ·
  <a href="https://legalnaut.com/security">Security</a> ·
  <a href="https://legalnaut.github.io/">Overview</a> ·
  <a href="https://legalnaut.com/changelog">Changelog</a> ·
  <a href="https://legalnaut.com/blog">Blog</a>
</p>

---

Legalnaut reads a whole litigation case file and turns it into a chronology, a map of contradictions, a proof chart and a dossier for every witness. Each line cites the document, the page and the quotation it came from, and one click opens that page with the passage highlighted.

You upload one archive: a ZIP of the file, a mailbox export (.mbox, .pst, .eml, .msg) or a folder of scans. About 100 documents are read, dated and cross-checked in a few minutes.

### What it does with a case file

- **Reads every page once.** OCR on scanned bundles to the last page, transcripts of hearings and voice messages, chat screenshots turned into conversations, DKIM checks on e-mail and EXIF checks on photographs.
- **Builds the chronology.** Dated events from every document on one timeline, a profile for every person, and correspondence statistics counted from the mail headers.
- **Finds where accounts disagree.** Statements are split into claims and each claim is checked against the rest of the file. A conflicting pair stays a suggestion until a lawyer confirms it.
- **Shows what you can prove.** A proof chart sets each issue beside the exhibits that carry it and marks the gaps. Bundles, chronologies and statements of facts export with fixed exhibit numbers.
- **Prepares the hearing.** Witness dossiers, examination outlines and deadlines computed from the provision and the date they run from.
- **Answers with citations.** The AI assistant searches and reads the file before it answers. Every answer and every draft passes a citation check against the records. When it wants to save a note or file something into a dossier, you approve it first.
- **Keeps the client in the loop.** Invite the client into the matter. They see what they may read, get one e-mail a morning when documents arrive, and never see documents marked sensitive. To send a single document outside the matter, share a link with a six-digit code that expires.

The interface runs in English, Polish, German, French, Spanish, Italian, Portuguese, Dutch and Ukrainian, with unlimited users on every plan and a 7-day trial with no card.

### Who it is for

Litigation teams in [commercial litigation](https://legalnaut.com/for/commercial-litigation), [criminal defence](https://legalnaut.com/for/criminal-defence), [in-house legal](https://legalnaut.com/for/in-house-legal), [solo practice](https://legalnaut.com/for/solo-practice) and [cross-border disputes](https://legalnaut.com/for/cross-border-disputes). If you are weighing it against a chat assistant, read [Legalnaut vs uploading your case file to ChatGPT](https://legalnaut.com/compare/general-ai-assistants).

### Use Legalnaut from your AI assistant

Legalnaut runs a remote MCP server. Add it to Claude, ChatGPT, Claude Code, Cursor, VS Code with GitHub Copilot or another MCP client, sign in, and the assistant can search and read your case file and cite the document and page.

```
https://legalnaut.com/mcp
```

In Claude and ChatGPT, install Legalnaut from the official listing: [Claude connector directory](https://claude.ai/directory/connectors/legalnaut) · [ChatGPT directory](https://chatgpt.com/plugins/plugin_asdk_app_6b02c3c36b408191b208f013e05673cd). If the directory route does not work for your plan, add the address above as a custom connector.

In Claude Code:

```bash
claude mcp add --transport http legalnaut https://legalnaut.com/mcp
```

- Sign-in uses OAuth 2.1. Clients without OAuth can send a personal key as a bearer token.
- 22 read tools, 5 change tools and 8 ready workflows, such as summarise the matter, prepare a witness or list proof-chart gaps.
- Connections are read only unless you allow changes. The assistant never deletes anything and cannot reach settings, the team or billing.
- The assistant works within your role in each matter, and every call goes into the matter's audit log.
- Included in every plan and the trial. Questions use no pages.
- Listed in the Claude connector directory, the ChatGPT directory and the official MCP Registry as `com.legalnaut/legalnaut`.

Setup for each assistant: [legalnaut.github.io/mcp](https://legalnaut.github.io/mcp/) · [MCP server overview](https://legalnaut.com/mcp-server) · [full setup guide](https://legalnaut.com/docs/mcp)

<p>
  <a href="https://www.youtube.com/@Legalnaut">YouTube</a> ·
  <a href="https://x.com/legalnaut_com">X</a> ·
  <a href="https://vimeo.com/legalnaut">Vimeo</a>
</p>
