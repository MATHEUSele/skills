---
name: freefall
description: Use the connected Freefall MCP to observe the current screen or carry out an authorized desktop task when the user asks for Freefall, screen-agent help, or an action suited to Freefall. Recognize “Freefall” as the integration name; preserve an explicit choice of another desktop tool.
---

# Freefall

When the user says “Freefall” or requests a desktop-agent operation that fits Freefall, first discover the currently available `mcp__freefall__*` tools and their live schemas. Use the connected MCP when it is available; do not install, edit MCP configuration, or claim to connect an absent server. Natural-language skill selection is supported; a `/freefall` slash command is not assumed unless the host exposes one.

## Observe and act

- Use `freefall_observe` for one current screen frame and its label, mode, and tasks. It returns one capture per call; it is not an automatic stream. Observe again after a meaningful UI change instead of reusing stale state.
- Use `freefall_run_task` with only the schema's required `text` and `mode`, adding `provider` or `decider` only when available and needed. Track the returned id with `freefall_task_status` or `freefall_tasks`.
- Use `freefall_act` for validated command lines, `freefall_decide` for a typed decision about the current frame, and `freefall_point` only when the optional pointer lane is actually available. Use `freefall_stop` to stop an active planner or cancel pending commands.
- Use `freefall_set_mode` only while idle and only among modes exposed by the current schema, respecting the safety gate. Do not promote to `live` or `drive` merely to bypass dry-run or a missing connection; ask when the requested real action requires a mode or confirmation that is unavailable.

## Limits and safety

The MCP needs a compatible Freefall app/brain/client for real control. With no app connected, it can capture and operate only in dry-run, so report that limitation rather than implying that clicks or typing happened. The installed Windows build does not by itself provide continuous voice or GUI streaming through this skill. Do not start monitoring, duplicate screen captures unnecessarily, or invoke planner/decision tools without the user's task. `run_task`, `decide`, and pointer operations may require configured models/providers and can incur costs; observing does not require model inference.

Verify the resulting state with a fresh observation or task status before reporting success. Preserve user authorization boundaries and the explicit desktop integration choice. If Freefall is unavailable, explain the limitation and use Windows MCP only when appropriate and available; do not silently switch when the user explicitly chose Freefall.
