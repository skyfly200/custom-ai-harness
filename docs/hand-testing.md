# Hand testing checklist

Use this for a quick manual validation pass on a real phone or tablet. It is intentionally focused on the live behavior that is easy to miss in automated tests.

1. Open the tunnel address at `/ui/chat.html`.
   - Expect a password prompt, then Bright Chat.
   - A wrong password must be refused.
2. Send a short message.
   - Expect a streamed reply and the routing note under it naming the model.
3. Install it.
   - Android Chrome menu → Install app.
   - iPhone Safari Share → Add to Home Screen.
   - Expect an icon with the orb, and it opens full screen with no browser bar.
   - On an iPhone, the message box should clear the home bar.
4. Turn on airplane mode and open the installed app.
   - Expect the page to load and show an error when you send a message, not a blank screen.
   - Turn airplane mode off again after the check.
5. Open Dashboard, Usage and Routing from the top bar.
   - Expect them to fit the screen and scroll sideways only inside tables.
6. Try voice.
   - Allow the microphone, dictate a message, and use read-aloud on a reply.
   - Safari and Chrome differ here, so note which browser you used.
7. Hold a long chat request, lock the phone for a minute, then unlock it.
   - Expect the chat to resume or show a clear error, not hang.
8. From a computer, open `https://YOUR-ADDRESS/ui/api/status` with no password.
   - Expect a 401, never data.

This checklist is also referenced from [Phone and installable app](phone-and-app.md#phone-test-checklist).

## Results: Dec 10, 2026

Live server `https://ai.skylerfly.com`, master at `ca6bde6` (#280). Desktop Chromium in a cloud browser at 1440 px, and the same browser at 500 px (its narrowest width) in place of a phone. Signed in as `skyfly200` (admin). OpenRouter has no credit, so no check sent a message to a model. No setting was saved and no Stop, Extend, Delete or Start button was pressed.

### Main finding: the Gateway is down

* The Dashboard shows "Gateway (LiteLLM) is down". Components shows `Gateway Down · ECONNREFUSED http://127.0.0.1:4000/health/liveliness`.
* The status stayed the same for more than 3 minutes after the Machine woke. The Router was up (classifier `systemone`).
* The last activity on the Usage chart is about Nov 1. All-time totals: $1.93, 1,770 requests, 59.7M tokens, all on OpenRouter.
* Cause not confirmed. `docker/fly-start.js` restarts the Gateway when it crashes, so it can be in a restart loop, or LiteLLM can be slow to load. Read `fly logs -a skyler-agents` and look for `[fly-start] gateway stopped`. The empty OpenRouter credit is a second problem: a top-up alone does not fix a Gateway that does not start.

### Phone checklist (steps 1 to 8 above)

| Step | Result | Notes |
|---|---|---|
| 1. Password prompt | Pass | The sign-in page shows Google, GitHub and user name with password. An empty password is refused by the field check. |
| 1. Wrong password refused | Not tested | The tester does not type passwords. |
| 2. Streamed reply and routing note | Not tested | Needs a model reply (Gateway down, no credit). |
| 3. Install as an app | Not tested | Needs a real phone. |
| 4. Airplane mode | Not tested | Needs a real phone. |
| 5. Dashboard, Usage and Routing fit the screen | Pass, with faults | All three fit at 500 px. Faults: see "500 px width" below. |
| 6. Voice | Not tested | The cloud browser has no microphone. |
| 7. Lock the phone during a reply | Not tested | Needs a real phone and a model reply. |
| 8. `/ui/api/status` with no password | Pass | A browser is sent to `/login` and sees no data (`utils/login.js`, by design). A program gets 401 (from the code; `curl` could not reach the host from the test machine). |

### Items from merged PRs marked "not checked in a browser"

| PR | Item | Result | Notes |
|---|---|---|---|
| #275 | Floating assistant on every page | Pass | The orb shows bottom-left on every page except Chat. The panel has a header, Full page link, close X, "On: Bright Chat · Dashboard", mic and send. The close icon shows while open. |
| #276 | Alt+A opens and closes the panel | Pass, with a fault | Alt+A opens the panel and puts focus in the message box. Alt+A does not close it again, because focus is now in a text field. Escape closes it and returns focus to the orb. |
| #276 | Unread dot | Not tested | Needs a model reply. |
| #277 | Stop button, streaming, Markdown | Not tested | Needs a model reply. |
| #280 | Assistant hidden on the Chat page | Pass | |
| — | Assistant commands | Pass | `/notes` in the panel and `/help` on the Assistant page answer without a model. |
| #242 | Options: GitHub disconnected message | Not tested | GitHub is connected ("Connected as skyfly200"). |
| #273 | Users page folds | Pass | "Invited people" and "Change my password" start folded and open. The "OpenRouter connection status line" in the PR was not seen. |
| #270 | Apps fold on the Agents page | Fail | Steps: open Agents. Expected: an Apps fold. Seen: no Apps fold on screen; the page only has a stray "▸" in the accessibility tree (`ui/agents.html`, `#appsFold`). The Apps page in the top bar works. |
| #256 | Wayfinder board | Not tested | No Wayfinder runs exist. |
| #259 | Sleep countdown card | Pass | The badge shows "5m"; the card shows "Sleeps in 5 min." with Extend 30 min and Stop now (not pressed). It does not count down while the page is in use, as expected. |
| #272 | Assistant server skills on the Skills page | Not tested | The page works, but no server skills exist to show (they can be lost when the Machine sleeps, see the roadmap). |
| #268 | Usage ranges | Pass, with faults | See "Faults found" below. |
| #266 | Dashboard | Pass, with faults | See "Faults found" below. |
| #241, #253 | Apps page | Pass, with a fault | Seven apps listed with Open, Edit, Ask for a change and Delete. `cadence` is listed two times with the same repo and two ids. |
| — | Telegram, Slack, Discord | Not tested | All three are off. |
| — | Notifications | Not tested | "Off for this device". The test was not sent. |

### Faults found

1. **A new chat turns on 344 tools.** Steps: open Chat, start a new chat, open Options. Seen: every MCP server on, including vercel (300 tools) and playwright (25), about 158,934 tokens on each request. A saved chat had 16 tools and 3,167 tokens. Expected: a small default set.
2. **Max tokens is 800,000.** Shown on a saved chat and under Settings > Chat on this device. No model gives that much output.
3. **The Chat page jumps after load.** Steps: open Chat with the Options drawer open. Seen: "No saved chats yet" and a blank chat, then a few seconds later the server chats load, the page opens the newest chat and the drawer closes.
4. **The assistant says "Ready" while the Gateway is down.**
5. **Commands are not shared between the panel and the Assistant page.** `/notes` sent in the panel does not show on the Assistant page, although the panel says the conversation is shared. The two greetings also differ, and the page has no mic button.
6. **`/help` does not list `/yes` and `/no`.**
7. **Usage opens on no range.** Seen: no range button selected and all totals 0. "All time" shows the data.
8. **Usage pace is misleading.** "Per 30 days $1.35 at $0.04 a day" shows although nothing ran since Nov 1.
9. **Agents: orbs show no state** (Idle, Needs you), although the Dashboard shows it. The agent page puts "Delete agent" next to "New run" and "Edit", and shows "No work committed yet" next to an unfinished run.
10. **Skills: the "Used by" checkboxes look filled.** Unchecked boxes show as solid grey squares.
11. **Router strong and weak models are the same model** (`or-deepseek-v4.1-flash-1017`) on Settings, so routing makes no choice. Settings also has two fields named "Prompt characters sent", and the page logs console errors.
12. **"Add a git folder" is shown disabled** on the hosted server with "This server can't read folders on your computer".
13. **Users:** five accounts with three admins (`skyler`, `skyfly200`, `magic`) and a `test` guest. Check that `magic` and `test` are still needed. All rows show "no requests".

### 500 px width

* Dashboard fits. The assistant orb covers the bottom of the last card.
* Usage: the "Updated … counting since" line is cut off at the right edge, and the sleep badge covers it. The chart's x-axis stops at Nov 22.
* Routing fits, but the graph is too small to read, and the sleep badge covers the "Loaded" time.
* The sleep badge floats top-right and covers page text on several pages.
