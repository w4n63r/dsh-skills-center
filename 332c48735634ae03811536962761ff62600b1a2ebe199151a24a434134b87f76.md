---
name: phone-tasks
description: Use when handing a multi-step job on the user's iPhone or Android phone to Lusor's autonomous phone agent (lusor_agent, lusor_agent_status, lusor_agent_reply, lusor_stop), installing free apps from the App Store or Play Store, or combining agent runs with direct screen checks.
---

# Phone agent tasks with Lusor

Use `lusor_agent` when a job spans multiple screens or requires judgment (navigating apps, searching, checking orders, changing settings, or installing a free app from the App Store or Google Play). Use `lusor_phone_action` only for one or two exact taps, fills, swipes, or keystrokes.

## Workflow

1. **Find an online, idle phone.** Call `lusor_list_phones`. If no phone is paired yet, switch to `phone-setup`. If an existing phone is offline, paused, or unavailable, call `lusor_check_connection` (read-only) to diagnose it and do not re-pair it. If the target phone is busy, wait for its active task or ask the user before calling `lusor_stop`.
2. **Write a self-contained prompt.** Name the app, the exact goal, any stopping boundary (for example "stop before confirming payment"), and what information to report back. Pass a JSON `schema` when structured output is helpful.
3. **Start and wait cleanly.** Call `lusor_agent({ phone_id, prompt, wait_seconds: 50 })`. Leave `record` omitted so runs stay recorded unless the user explicitly asks to turn recording off.
4. **Poll by `id` until terminal.** While status is `queued` or `running`, call `lusor_agent_status({ id, wait_seconds: 50 })`. Never call `lusor_agent` again for the same job. If `lusor_agent` reported `status: "started"` without an `id`, call `lusor_agent_status` with no `id` to locate the task among recent runs.
5. **Handle `awaiting_human` safely.**
   - Show the agent's question to the user.
   - For ordinary choices or confirmations, pass their answer with `lusor_agent_reply({ id, answer })` and keep polling `lusor_agent_status`.
   - For passwords, passcodes, payment details, or 2FA codes, tell the user to answer inside the Lusor app instead of typing secrets into chat.
6. **Report the outcome.** Share the final answer, structured `data`, and recording link when present. If the run failed or hit a credit limit, explain the error clearly and stop.
