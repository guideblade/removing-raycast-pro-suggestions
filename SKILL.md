---
name: removing-raycast-pro-suggestions
description: Hides Pro-badged commands from Raycast launcher search on Windows. Use when the user asks to remove Raycast Pro suggestions, hide paid commands or upgrade results, or clean up remaining Pro badges after a previous pass.
---

# Removing Raycast Pro Suggestions

Use the available Windows computer-use tools to change Raycast settings and inspect the live launcher. Apply changes only when the user asks to hide Pro items. Hide commands through Raycast's controls and preserve their data and unrelated settings.

## Remove known items first

Read [the known-items checklist](assets/known-items.md). Start with extension switches, then individual command checkboxes and the fallback list. Check the current state before changing a control. Skip entries already off or absent in this version. When only one command in an extension is in scope, uncheck its row and leave the extension enabled.

In Raycast, **Ctrl+,** opens Settings. Use **Settings → Shortcuts → Search by name or alias** to find an individual command. Match its name and extension before unchecking it, then verify the checkbox. Remove a fallback using the minus button on its row in **Settings → Launcher → Fallback Commands**.

## Scan, remove, and repeat

1. **Scan.** Open Raycast's main launcher, return to Root Search, clear the query, and scroll to the top. Scroll the results from top to bottom in overlapping steps. Inspect the actual **Pro** badge on each row and record the command name and extension for every match. Keep scrolling until you reach the end and confirm further scrolling exposes no new rows. A clean first screen, a search for the word “Pro,” and a pass through Settings do not establish that the launcher is clean.
2. **Remove.** Disable each item found in that pass. From the selected launcher result, use **Ctrl+K → Disable Command** if available. Otherwise use its exact row in **Settings → Shortcuts** and uncheck it. If it is also a fallback command, remove it there. Verify each change. For example, if **Create Note** shows a Pro badge, uncheck **Create Note** under **Raycast Notes**.
3. **Repeat.** Reopen the launcher and start a fresh scan at the top after each round of removals. Finish only when one complete top-to-bottom scroll finds zero Pro-badged results.

If tool input closes the launcher or fails to advance the list, reopen it, obtain a fresh launcher target, and retry the scan. If the launcher remains viewable only as an overlay and cannot receive scrolling, ask the user to scroll it while you inspect successive views, or ask for overlapping screenshots. Continue from the last verified position if you can establish it. A pass with missing sections or a badge that cannot be removed is incomplete. Report verified changes and the exact blocker instead of claiming the launcher is clear.

When done, summarize the commands hidden and the result of the final scroll pass. If the user also asks about Pro labels or trial prompts inside Settings, describe any that the app still displays.
