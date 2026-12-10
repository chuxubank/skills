---
name: grok-subagent
description: >-
  Deprecated：不要把实现、重构、测试或代码调查委托给 Grok Build CLI。
  在当前 agent 完成；只有用户在本次对话明确指定其它委派路径时才改走那条路径。
disable-model-invocation: true
---

# Grok Subagent — Deprecated

This skill is deprecated. Do not run `grok`, Grok Build, `grok -p`, or a Grok
subagent to implement, refactor, test, or investigate code.

Explicit invocation does not authorize the old headless workflow. Do the work
in the current agent. Use another delegation path only when the user names that
path in this conversation.

Previous invocation steps are historical and are not operating instructions.
Do not reconstruct them to run Grok.
