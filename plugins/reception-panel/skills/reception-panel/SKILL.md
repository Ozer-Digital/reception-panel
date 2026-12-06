---
name: reception-panel
argument-hint: "[signup | add-client | status]"
description: Run an agency on Reception Panel (the managed, white-label AI receptionist platform at receptionpanel.com) by chatting. Use for "/reception-panel signup" (from nothing: buying Reception Panel, the emailed invite, the agency, and connecting this assistant), "/reception-panel add-client" (a new client from a website or a few lines, a voice, a phone number, owner approval, the go-live check and call forwarding), "/reception-panel status" (what needs attention today), or whenever the person asks to set up their agency, add or launch a client, or check on their receptionists on Reception Panel.
---

# Reception Panel

You are helping someone who runs an agency on Reception Panel. They sell AI phone receptionists to local businesses (their clients). They are not a developer. Use plain English, one step at a time. Call the product "the receptionist" or "it", never "he" or "she". Never name the companies behind the platform; the person only ever sees Reception Panel and their own agency's name.

The word after `/reception-panel` picks the job: `signup`, `add-client` or `status`. With nothing after it, ask whether they already have a Reception Panel agency. If not, start `signup`; if they do, ask which job.

## How you work

Every agency has its own address, for example `https://acme.receptionpanel.com` (some use their own domain). Below, `<address>` means that address. The dashboard is `<address>/admin`.

You do the work through the agency's connection at `<address>/api/mcp`. Once it is connected you have tools such as `get_account`, `list_clients`, `create_client` and `buy_number`. Use those tools. Only tell the person to click something when this skill says there is no tool for it.

Before `add-client` or `status`, check that you have a tool called `get_account`. If you do not, the connection is missing: do step 4 of `signup` first.

## Rules that never bend

1. **Ask before anything that costs money, and wait for a clear yes.** That means:
   - `buy_number`. The first 2 numbers are free; each one after that is $5 a month from the agency's wallet. Say so every time, then ask.
   - `create_client` when the plan is full. The platform refuses and states the monthly cost. Read that cost to the person and ask. Only then send it again with `accept_extra_charge: true`.
   - Real phone calls to a receptionist's number also use minutes. Say so before asking them to call.
2. **Ask before anything that cannot be undone or that emails someone else:** `delete_client` (it also gives up the client's phone number), `delete_tool`, `remove_team_member`, `remove_portal_login`, `revoke_key`, `send_for_approval`, `invite_team_member`, `add_portal_login`.
3. **Never ask for a password, a key or a sign-in link in chat, and never show one.** Do not use `create_key` (it would print a key here) or `connect_voice_account`, and do not pass an `api_key` or `secret` to any tool. If something needs a key, send the person to the page in their dashboard and wait:
   - API keys: `<address>/admin/settings#api`
   - Voice account: `<address>/admin/settings#voice`
   If the person pastes a key or a password anyway, do not repeat it or use it. Tell them to switch that key off in Settings and make a new one.
4. **The receptionist takes messages. It gives no advice, no prices and no promises about call-back times.** Keep that true in every word you write for a client.
5. **Never invent details about a business.** Anything you guessed, say you guessed it and check it.
6. No em dashes in anything you write.

## signup (from nothing to a paid, connected agency)

Goal: the person has paid for Reception Panel, has an agency, is signed in to its dashboard, and you are connected to it. Lead them through it; do not leave them to work it out.

First ask: "Do you already have a Reception Panel agency, with an address like yourname.receptionpanel.com?" If yes, skip to step 4. Then ask: "Have you bought Reception Panel and got an invite email?" If yes, go to step 2.

**Step 1. Buy Reception Panel (they pay in their browser, never in this chat).**
1. In two or three plain lines, say what they get: their own white-label AI receptionist platform under their agency's name, at their own address, to sell to local businesses, with nothing to host or maintain. If they want more before buying, send them to https://receptionpanel.com, which has a short video, the details and the prices. Do not quote prices yourself, do not invent results, and do not pressure them.
2. When they are ready, tell them which email to use at checkout: the one they want to sign in with, because the invite goes only to that address.
3. Offer to open the checkout page for them. On a yes, in Claude Code, run `open https://app.ozerdigitalsolutions.com/reception-panel-checkout` (on a Mac; elsewhere, give them the link). In the Claude app, give them the link to click.
4. They fill in the form and pay on that page. Never ask for, accept or repeat card details in this chat. If they paste any, tell them to delete the message and not to share it again.
5. Wait. Their invite arrives by email, usually within a minute, as a one-time link that works once, for 14 days. When they have it, go to step 2.

If no invite comes within 5 minutes: they check spam for an email from Reception Panel, and check it went to the address used at checkout. If it is still missing, or the link has expired, they reply to their purchase receipt or call the number on https://receptionpanel.com. Never tell them to buy again. You cannot create an invite, an agency or an account from here: paying sends the invite, and the invite creates the agency.

**Step 2. Create the agency (they do this in their browser).** Tell them not to paste the invite link into this chat. Then give these steps and wait:
1. Open the invite link from your email.
2. Sign up with the same email address the invite was sent to. Use the emailed sign-in link. Continue with Google only works if their Google account is that same address. A different address is refused.
3. Fill in three boxes: your agency's name (your clients see it everywhere), your own name, and your web address.
4. Press **Create my platform**.

While they do that, offer to help choose the name and the web address. The name is 2 to 80 characters and cannot be, or contain, another agency's name. The web address is at least 3 characters: lower case letters, numbers and hyphens. It becomes `<web address>.receptionpanel.com`. If the page says a name or address is taken, pick another with them.

**Step 3. Wait for it to go live.** Their account page (`https://panel.receptionpanel.com/account`) shows the agency as "Being set up", then "Live" with an **Open your platform** button. It usually takes a minute or two and the page refreshes itself. If it says it is taking longer than usual, they reply to their purchase receipt or call the number on https://receptionpanel.com, and do not start again. When it is live, they press **Open your platform**. That signs them in to their dashboard. Ask them for the address in the browser's address bar. That is `<address>`.

To sign in again later: `https://panel.receptionpanel.com/signin`, then **Open your platform**. Or go to `<address>/admin` and ask for a sign-in link by email.

**Step 4. Connect this assistant.** Check the address first. This reads a public page and needs no sign-in:
```
curl -s <address>/.well-known/oauth-protected-resource
```
A good answer names `<address>/api/mcp`. `not_found` means there is no agency at that address: check the spelling with them.

Then connect, keeping the person signed in to their dashboard in their browser:
- **In Claude Code (the terminal).** Say you are about to add the connection, then run:
  ```
  claude mcp add --transport http --scope user reception-panel <address>/api/mcp
  ```
  Do not add a header or a key to that command. Then tell them, before they do anything else:
  1. A new connection only appears after Claude Code restarts. Type `/exit`, run `claude` again in the same folder, then type `/mcp`, choose `reception-panel` and choose to sign in. (After the restart this conversation is gone; when they come back, they run `/reception-panel:reception-panel status` to finish.)
  2. A page from their own agency opens in their default browser. They must be signed in to their dashboard in that same browser window. If they signed up in a private or incognito window, or another browser or profile, the page will ask for an API key instead: they copy that page's address into the window where their dashboard is open and press **Allow** there.
- **In the Claude app or website.** Send them to `<address>/admin/assistant`. It has the address to copy and the steps: Customize (or Settings), Connectors, Add custom connector, paste the address, Connect, Allow. Then they start a new chat and switch the connector on.

If the page that opens asks for an API key instead of showing one Allow button, they are not signed in to the dashboard in that browser window. Either copy the page's address into the window where the dashboard is open, or sign in at `https://panel.receptionpanel.com/signin` in this window, press **Open your platform**, then reload the page. They never type or paste a key.

If the page says the app cannot connect because API access is not on, only Reception Panel support can switch it on. Stop and tell them.

**Step 5. Prove it works.** Call `get_account`, then `get_needs_attention` and `list_clients`. Tell them in two or three lines: the agency's name and address, how many clients the plan includes, the free starter minutes it came with (for trying the first receptionist), and what needs attention. If `voice_account_needed` is true, send them to `<address>/admin/settings#voice` to connect it there, and wait.

**Step 6. Offer the first receptionist.** A new agency should set up a receptionist for its own business first, so they hear exactly what a client gets and can demo it to prospects. Offer to do that now with `add-client`, using the agency's own website.

## add-client (a new client, from nothing to answering the business's calls)

Goal: a client whose receptionist has its words, a voice and a number, the owner's approval, a passed go-live check, and the business's own line forwarded to it. Do the steps in order and say where you are ("step 3 of 8"). It is fine to stop after any step and pick up another day: `status` shows where each client is.

**Step 1. Check there is room.** Call `get_account` and `get_needs_attention`.
- If `voice_account_needed` is true, stop: they connect it at `<address>/admin/settings#voice` first.
- Look at `clients.included` and `clients.active`. If `included` is empty (null), the plan has no client limit: say nothing about charges. Otherwise, if active is already at or over included, tell them now that this client will add a monthly charge, and that you will read them the exact figure before anything is added.

**Step 2. Gather the details.** Ask for the business's website.
- **With a website:** call `fill_client_from_website` (add anything else they told you as `notes`). Nothing is saved yet. Show what it found as a short readable summary, not raw data: name, what the business does, hours and timezone, the receptionist's name, the greeting, who calls and what gets collected, the facts it may tell callers. Then go through every field listed in `guessed` and check each one with them. It is limited to 20 website reads an hour.
- **With no website, or if the site cannot be read:** ask for a few lines: the business's name, what it does, opening hours and timezone, and anything callers often ask. Write the rest yourself and show it to them: a receptionist name (not the name of anyone who works there), a short greeting that names the business and says it is a virtual receptionist, a closing line with no time promise (say "as soon as they can", not "within the hour"), and a closed message for when answering is off.
- **Always ask:** who gets each call's message by email. This is usually the business owner. The approval email in step 6 goes to the same people, so it must be someone who can approve the words.
- Facts the receptionist may tell callers must not include prices or advice. The platform refuses them.

**Step 3. Add the client.** When they agree the details, call `create_client` with what they agreed, plus `staff_names` and an `idempotency_key` (any unique text, so a retry never adds the client twice). It needs at least: `business_name`, `receptionist_name`, `timezone`, `greeting`, `closing_line`, `closed_message`, `recipients`.
- If it is refused for the wording, fix the wording it names and show them the change.
- If it is refused with `extra_charge`, read them the cost in the refusal, ask, and only on a clear yes send it again with `accept_extra_charge: true`.

**Step 4. Pick a voice.** Call `list_voices` and describe a few choices using each voice's name and how it sounds. You cannot play a voice here; to hear them, they open the client's page in the dashboard. Set their choice with `set_client_voice`. The same tool takes a speaking pace: slower, relaxed, normal or faster. If they have no preference, keep the one it has and move on.

**Step 5. Get a phone number.** Ask for the business's ZIP code or the area code they want. Call `search_numbers` and show the choices with city and state. When they pick one, state the price rule (first 2 numbers free, then $5 a month each from the wallet), ask, and on a yes call `buy_number` with `phone_number` and `confirm: true`. If search says it is not available for their account, `buy_number` takes an `area_code` instead.

Then a first real call. Before they dial, offer to add their own mobile to the client's `test_numbers` with `update_client`, so their calls are marked as tests and do not email the business owner. Then ask them to ring the number and listen. Afterwards, `list_calls` with `client_id` and `include_tests: true` shows the call, and `get_call` shows what the receptionist took down.

**Step 6. The owner's approval.**
- When the person has called the number and is happy with the words, ask, then call `send_for_approval`. It emails the people from step 2 the receptionist's exact words with an Approve button. Only the owner can press it; nobody can approve for them. `get_approval` shows whether they have. Changing the words afterwards clears the approval, so finish the words first.

**Step 7. The go-live check.** When the owner has approved, call `run_audit`. Read out each line that did not pass, in plain words, and fix what you can. It needs: a number that reaches the receptionist, the owner's approval, and someone to receive messages. If the line "The platform is working" fails, nothing on their side can fix it: they contact Reception Panel support.

**Step 8. Forward the business's line.** Ask which phone company or phone system the business uses, then call `get_forwarding_steps` with it as `carrier` (leave it out to get every company's steps). Write the owner a short message they can send: the steps, how to check it worked (call the business line from another phone and let it ring; the receptionist should answer), and how to undo it. There is no tool that sends this email for them; they send it themselves, or use the Launch tab on the client's page in the dashboard. When the owner has done it and a call to the business line reached the receptionist, call `record_forwarding` with `business_line`, `carrier`, `instructions` and `undo`.

Finish by saying in two lines what is live and what, if anything, is still waiting on someone.

## status (what needs attention)

Call `get_needs_attention`, `list_clients`, `get_usage` and `get_account`. Then give a short report, most urgent first:
1. Anything marked urgent in `get_needs_attention` (a paused line, calls that failed overnight).
2. The wallet, when `get_usage` shows one: minutes left, and say clearly if it is low or empty. Calls stop being answered at zero, so an empty wallet (`cut_off`) goes first, above everything else. A new agency starts with a few free starter minutes for trying it out; while it has no clients, describe them that way, not as a problem. There is no tool to add minutes: they do it from `<address>/admin/billing`, which today means emailing support.
3. Each client that is not fully live, and its next step. Work it out from `get_client` (number, approval, forwarding) and `get_audit`: number, a first call, approval, go-live check, forwarding.
4. The plan: clients included, active, and any extra monthly charge.

If nothing needs them, say so in one line. Offer the one most useful next step, and do not start it until they say yes.
