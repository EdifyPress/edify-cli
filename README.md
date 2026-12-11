# Use Edify with your AI agent

`edify` is Edify's command-line tool. It lets you, or an AI agent such as Claude Code or Cursor working for you, draft emails, check them, and send them (when your admin allows it), all from a terminal.

## Install

macOS or Linux:

```sh
curl -fsSL https://github.com/edifypress/edify-cli/releases/latest/download/install.sh | sh
```

That puts `edify` in `~/.local/bin` after checking the download against the release's checksums.

Windows: download the `.zip` for your computer from the [releases page](https://github.com/edifypress/edify-cli/releases) and put `edify.exe` somewhere on your PATH.

Check it works: `edify version`. If the installer said `~/.local/bin` isn't on your PATH, follow its one-line fix and open a new terminal first.

## Sign in

```sh
edify login --tenant <your organization>
```

Use the name in your Edify web address: for `grace.edify.contact` it's `grace`. Your browser opens to an Edify page, and an **admin** of your organization approves the sign-in there. The admin checks that the code on the page matches the one in your terminal, and chooses what this computer may do:

- **Read**: see campaigns, templates, lists and reports (always on).
- **Write drafts**: create and edit drafts and templates, and send tests to your test list.
- **Read subscribers**: see the people on your lists.
- **Send and schedule**: send or schedule mailings, up to a daily number of recipients the admin sets. Edify still refuses a send that its spam check flags, or that its mail server won't accept; a person can fix those or send from the web app.

Only approve a sign-in you (or someone you trust, at their own computer) just started. If someone sends you an approval link out of the blue, deny it.

The sign-in lasts 90 days. It's listed under **Settings → API tokens**, where an admin can revoke it at any time. On a computer without a browser, use `edify login --tenant <org> --no-browser` and open the link it prints on another device.

An admin can instead make an API token under Settings → API tokens and give it to the tool: `edify login --token-stdin` or the `EDIFY_TOKEN` environment variable.

## Tell your AI agent about it

```sh
edify agent-guide >> AGENTS.md   # or CLAUDE.md, or a skill file
```

This adds short instructions: the commands, how to check a mailing before sending, and the rule that the agent never sends without your go-ahead. `edify commands --json` lists every command for an agent to read.

## Useful commands

```sh
edify whoami                       # which organization and what this computer may do
edify campaigns list --status draft
edify campaigns send <id> --dry-run   # who it would go to and whether Edify would allow it; sends nothing
edify logout                       # forget the sign-in on this computer
```

Run `edify <command> --help` for details.
