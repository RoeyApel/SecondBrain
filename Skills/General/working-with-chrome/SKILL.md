---
name: working-with-chrome
description: >-
  How to work in the user's real Chrome through Claude in Chrome (mcp__claude-in-chrome__* tools) - setting up tabs, where Claude may act, and what to do when the extension fails. Covers the user's main rule that all of Claude's work stays in one tab group named "claude" (reused if it exists, created if not) and never touches their other tabs. Use this skill before the first Chrome call of any task - browsing, researching, testing or debugging a site, filling a form, reading a page, or any request that mentions Chrome, "my browser" or the Chrome extension. Not for the built-in browser pane (mcp__Claude_Browser__*) or Playwright.
---

# Chrome: work only in the "claude" tab group

The user keeps their own tabs in Chrome and wants Claude's tabs kept apart, in one tab group titled **claude**. That way they can see at a glance what Claude opened, collapse or close it in one click, and trust that Claude never clicks, types or navigates in their own tabs.

Read the `chrome-browser` skill too if it is available; this skill adds the tab-group rule on top of it.

## How the extension's tab group works

Claude in Chrome already keeps the tabs it can use in its own tab group (the "MCP tab group"):

- `tabs_context_mcp` lists the tabs in that group. With `createIfEmpty: true` it reuses the group if it exists and creates it if it doesn't.
- `tabs_create_mcp` opens a new tab **inside** that group.
- No tool can rename, recolor or regroup tabs, and `javascript_tool` runs in the page, so it cannot reach Chrome's tab-group API either. Don't try to work around this.

So "the claude group" is the extension's group, and the job is to always go through it.

## Steps

1. **Load the tools in one ToolSearch call** (if they are deferred), at least:
   `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,mcp__claude-in-chrome__tabs_close_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_page`
   plus whatever the task needs (`find`, `form_input`, `get_page_text`, `javascript_tool`, `read_console_messages` ...).
2. **Find or create the group:** call `tabs_context_mcp` with `createIfEmpty: true`.
   - The group exists → use it; that is "add to it".
   - It didn't exist → the call creates it.
3. **Check the name.** If the result shows the group's title and it isn't `claude` (case doesn't matter), tell the user once: "Claude's tab group is titled `<title>`; right-click the group in Chrome → rename it to `claude`." Then continue in that group: it is still the only group Claude may use. If the title isn't shown, don't ask; just carry on.
4. **Open a new tab for the task** with `tabs_create_mcp`, then `navigate` it. Reuse a tab already in the group only when the user asks for that tab or it is the one this task already opened.
5. **Act only on tab IDs that `tabs_context_mcp` returned in this session.** Never use an ID from memory or an earlier session. If a tab is reported missing or invalid, call `tabs_context_mcp` again.
6. **Finish:** close the tabs you opened (`tabs_close_mcp`) unless the user wants them kept. Leave the group itself, and any tabs the user dragged into it, alone.

## Tabs outside the group

The user's other tabs are off-limits: don't navigate, click, type, read or close them. If the user asks Claude to work on a page that is open in one of their own tabs, open the same URL in a new tab in the claude group instead. If the task truly needs that exact tab (unsaved form state, say), ask the user to drag it into the claude group first, then call `tabs_context_mcp` again.

## When it doesn't work

If the extension isn't connected, `tabs_context_mcp` fails, or a new tab doesn't land in the group, stop and tell the user what happened. Don't fall back to working in an ungrouped tab or another window: that would break the one rule this skill exists for.
