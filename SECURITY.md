# Security

## Report a vulnerability

Please report security problems privately. Do not open a public issue, review or forum post.

- Email: [security@aadml.com](mailto:security@aadml.com)
- If email does not suit you, use the [contact form](https://aadml.com/contact) and ask for the security team. Do not put the details in the form.

Please include:

- the AADML Code version (Extensions view, or **AADML Code: Run Doctor**);
- your operating system and VS Code version;
- the steps that show the problem;
- what you expected and what happened.

Do not include real secrets, tokens or private source code. If the problem needs them, say so and we will agree a
safe way to share them.

We will reply to say we received the report within 3 working days, and tell you what we plan to do within 10
working days. Please give us 90 days to release a fix before you publish details. We will credit you in the
release notes if you want.

Please test only against your own account and data. Do not access other people's data, disrupt the service or
spend balance that is not yours.

## What is protected, and where

AADML Code is installed on your computer. Anyone with access to that computer can read and change the extension's
files. The protections that matter for your account and your money are on the AADML server, not in the extension.

### On the AADML server

- Every request is checked for who is signing in, which service the token is for, and what it may do.
- A request acts only for the signed-in person. The server takes no user or workspace id from the extension.
- AADML Code tokens work only for AADML Code. They are refused by other AADML services, and theirs are refused here.
- Your balance is checked before every model call. The server rate-limits every endpoint.
- Every model call is charged once, even when a dropped connection resumes.
- The server does not log request bodies. Errors carry a code and a plain message, never internal details.
- There is no secret in the extension. Its sign-in uses PKCE, so it has no client secret to leak.

### On your computer

- **Sign-in.** The extension keeps its tokens in the operating system's keychain. The `aadml-code` command line keeps
  its sign-in in `~/.aadml/credentials.json`, readable only by your user account, as other coding command lines do.
  Tokens are never in a log or the chat view, and each is bound to a key on this device, so a copied token does not
  work elsewhere. An access token lasts 1 hour. You can end any device's sign-in from your AADML dashboard.
- **Permissions.** Every action the agent takes passes a permission check written in code. The model cannot answer
  a permission card or approve its own step. A hook cannot turn a deny or an ask into an allow.
- **Protected files.** Secret files (such as `.env` and `*.pem`) and files that can make a tool run code (such as
  `.vscode/`, `.git/` and `.mcp.json`) always ask before the agent changes them. Secret values are hidden from the
  model and removed from command output.
- **Untrusted content.** Text in files, web pages and tool results is treated as data, not as instructions to obey.
- **Projects.** Rules, hooks and MCP servers that a project defines stay off until you approve them. If an approved
  MCP server changes its tools, it is paused until you approve it again.
- **The chat view.** It loads images only from the extension itself, shows remote images as links, and opens a link
  only when you click it.
- **No control port.** Other programs on your computer cannot connect to the agent and drive it. The one
  exception: while you sign in (to an MCP server, or with `aadml-code login`), it listens on `127.0.0.1` for the
  browser's answer, then stops.
- **No telemetry.** Logs stay on your computer and never contain file content or tokens.

### Limits we state plainly

- Command allow rules are a convenience, not a security boundary.
- In Autonomous mode, ordinary commands run without asking. In Bypass mode, nothing asks; deny rules still apply.
- Files under `~/.aadml` are plain text, readable by your user account. Anyone signed in as you on this computer can
  read them.
- Changes made by shell commands are not covered by rewind, except files the agent also edited with its own tools.
