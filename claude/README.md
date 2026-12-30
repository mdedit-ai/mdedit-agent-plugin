# Markdown Editor by mdedit.ai

Find, create, edit, review, export, and organize your saved mdedit.ai documents from Claude.
A document gets a public link only after you confirm it.

## Connect

Install this plugin through [Claude's plugin directory](https://claude.ai/customize/plugins/id/99c3d03f-b3a8-41bd-a528-e1f0c2b865f4%40anthropic-plugin-directory?via=directory), then connect mdedit. In Claude Code, use `/mcp`.
Sign in to mdedit.ai in the browser and choose the workspaces and access level
you want to approve. Authentication uses Clerk OAuth; do not paste credentials
or tokens into a conversation.

The plugin connects to `https://mcp.mdedit.ai/mcp`. It contains five document
skills and a remote MCP declaration. It does not require a local executable,
installation script, or downloaded program.

## Try it

- Find my document about the product launch and summarize it.
- Save these notes as a private Markdown document.
- Revise the introduction of my document.
- Suggest improvements as review comments.
- Move my launch notes to the Marketing folder.
- Export my document as PDF.
- Check whether my document is public.

Public publishing requires your explicit confirmation. Disconnect the plugin
or revoke its workspace access in your mdedit.ai account settings at any time.

## What it sends and stores

The plugin runs nothing on your computer. When Claude uses an mdedit tool, it
sends that request to `https://mcp.mdedit.ai`: for example a document title, the
text to save, a comment, or a file you asked to attach. mdedit.ai stores the
documents, comments, and files you save, and returns the content you ask for to
Claude. Files given as a web address are downloaded from that address.

mdedit.ai also records which tool ran, whether it worked, how long it took, and
the account and app that called it. PostHog processes these usage records for
us. They do not include your document text or your conversation. See the
[privacy policy](https://mdedit.ai/privacy-policy).

## Troubleshooting

- **Not connected or signed out:** reconnect mdedit, then sign in again.
- **Permission missing, or folders unavailable:** disconnect and reconnect
  mdedit, then approve the access it asks for.
- **A workspace is missing:** reconnect and select that workspace.
- **Still stuck:** [contact support](https://mdedit.ai/contact).

## Support and policies

- [Documentation](https://mdedit.ai/docs/agents/claude-code)
- [Support](https://mdedit.ai/contact)
- [Privacy policy](https://mdedit.ai/privacy-policy)
- [Terms of service](https://mdedit.ai/terms)
- [Source repository](https://github.com/mdedit-ai/mdedit-agent-plugin)

License: Apache-2.0.
