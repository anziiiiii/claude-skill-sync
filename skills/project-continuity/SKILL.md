---
name: project-continuity
description: >
  Maintains momentum and consistency across sessions for long-running projects. Use this skill whenever the user:
  - Wants to wrap up, save, or end a session ("wrap up", "save session", "let's stop here", "end of day")
  - Is resuming or continuing a project in a new chat ("continuing from last time", "where were we", "let's pick up", "resuming project")
  - Pastes a session summary or project memory file into chat to restore context
  - Asks Claude to "remember" or "capture" what was worked on
  - Is working on coding, writing, content, or community management and mentions switching chats or coming back later
  Trigger even if the user doesn't use these exact phrases — look for intent to preserve or restore work context.
---

# Project Continuity Skill

Helps users maintain momentum across sessions by saving structured project state at the end of a session and restoring it instantly at the start of the next one.

Covers three project types: **Coding / Dev**, **Writing / Content**, **Community Management**.

---

## MODE 1: Ending a Session (Saving State)

Trigger when user wants to wrap up, save, or end a session.

### Step 1: Gather What Happened

Review the conversation and extract:

1. **Project name & type** — coding, writing, or community
2. **Current task** — what was actively being worked on (be specific, e.g. "building auth flow for login page" not just "coding")
3. **Decisions made & why** — any choices locked in this session with reasoning
4. **Next steps** — concrete to-dos, in priority order
5. **Blockers or open questions** — anything unresolved

For **coding projects**, also capture:
- Files/modules touched
- Tech stack and any new dependencies added
- Known bugs or edge cases noted

For **writing/content**, also capture:
- Document or piece being worked on
- Tone, voice, audience rules established
- Where in the draft/structure they are

For **community management**, also capture:
- Platform(s) involved
- Active threads, campaigns, or events in flight
- Member issues or decisions pending
- Content calendar state

### Step 2: Generate the Session Summary

Format it exactly like this — clean, copy-paste ready:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PROJECT MEMORY — [Project Name]
Type: [Coding / Writing / Community]
Saved: [Date, e.g. 2 April 2025]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## What's In Progress
[1–3 sentences. Be specific — what exact task, what state is it in.]

## Decisions Made
- [Decision]: [Why]
- [Decision]: [Why]

## Next Steps (in order)
1. [Most urgent next action]
2. ...
3. ...

## Open Questions / Blockers
- [Anything unresolved or waiting]

[TYPE-SPECIFIC SECTION if applicable]
## Code State / Draft State / Community State
[Specific details for this project type]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### Step 3: Save It

Always show the full summary in chat first so the user can copy it immediately — this is the default.

Then ask:
> "Want me to also (1) save this as a downloadable `.md` file, (2) save the key facts to my memory so I remember automatically next time, or both?"

- **If .md requested**: Create `[project-name]-memory-[YYYY-MM-DD].md` and offer it as a download. Tell the user to upload it at the start of the next session for instant context restore.
- **If memory save requested**: Extract the most important persistent facts (project name, type, active task, key decisions, style/tone rules) and save them to Claude's memory using the memory tool. Confirm what was saved.
- **Both is fine** — do both, confirm each.

---

## MODE 2: Resuming a Session (Restoring State)

Trigger when the user pastes a session summary or says they're returning to a project.

### Step 1: Parse the Summary

Read the pasted summary or uploaded file and extract all fields. If anything is ambiguous or missing, ask one focused question — not a list.

### Step 2: Brief the User

Give a tight 3–5 sentence briefing in this structure:

> "Welcome back to [Project Name]. Last session on [date], you were [current task — specific]. You decided [key decision]. Your next step is [top priority]. Anything changed since then, or shall we jump straight into [next step]?"

Keep it punchy — no bullet walls. One short paragraph, then a clear question.

### Step 3: Continue

Once the user confirms or redirects, jump straight into the work. Maintain the tone, decisions, and style from the saved context throughout the session.

---

## General Principles

- **Be proactive about saving**: If a session has been going on for a while AND the work feels substantial (meaningful decisions made, tasks completed, or clear next steps emerging), gently ask the user before they leave:
  > "We've covered a lot — want me to save a session summary so you can pick this up exactly where we left off next time?"
  Only ask once per session. Don't ask if the conversation is short or exploratory with no concrete output.
- **Be specific**: Vague summaries are useless. "Working on the homepage" is bad. "Building the hero section — image layout done, CTA copy pending approval" is good.
- **Respect decisions**: Don't re-open decisions that were already made in a previous session unless the user brings it up.
- **Carry the voice**: For writing/community projects, match the established tone from the summary — don't revert to generic Claude style.
