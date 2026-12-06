# Reception Panel for Claude

Run your Reception Panel agency by chatting with Claude: set up your agency from your invite, add a client from its website, pick a voice, get a phone number, send the words to the business owner to approve, run the go-live check, and see what needs your attention today.

## Install (once)

In Claude Code, type:

```
/plugin marketplace add Ozer-Digital/reception-panel
/plugin install reception-panel@reception-panel
```

## Use

New to Reception Panel? Start with `signup`.

```
/reception-panel:reception-panel signup
/reception-panel:reception-panel add-client
/reception-panel:reception-panel status
```

- `signup` takes you from nothing to a live agency: buying Reception Panel, your invite, your agency's name and address, and connecting Claude to it.
- `add-client` adds a client from its website or a few lines, picks a voice, gets a phone number, sends the words to the owner to approve, runs the go-live check, and gives you the call forwarding steps.
- `status` tells you what needs your attention today.

## What you need

Claude Code. The skill takes you through buying Reception Panel (you pay on its own checkout page, never in the chat) and everything after. No keys and no other accounts.

## What it will never do without asking you first

Buy a phone number, add a client beyond your plan, delete anything, or email a business owner. It never asks you to paste a password or a key into the chat: you connect by pressing Allow on a page from your own agency.
