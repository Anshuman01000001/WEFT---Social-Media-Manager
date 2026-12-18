---
type: project
status: active
tags:
  - project
aliases:
  - Client brief
  - Requirements
---
# Project brief

Back to [[00 Home]]

## The problem
The client runs a clothing/style brand. He has to produce a large volume of creative content to build awareness and community, and he switches between several workflows within a few hours. The app must:
- make **switching between workflows** easy and engaging
- feel **firm** about the next step to do, but **flexible** about multitasking

## Requirements
1. **Workflows**: create, edit and delete at any time. They repeat every *X hours or days* and start automatically on their schedule. See [[Data model#Workflows]] and [[Time zones]].
2. **Steps**: each has an estimated duration. The workflow's total time is the sum of its steps. Steps move forward automatically, and a step that runs past its time is marked **overdue**. A step can be completed early. A later step can only be finished after the previous one. See [[Status from timestamps]] and [[Open questions]].
3. **Reward** (extra): a visual reward for finishing a step at least 15% earlier than its deadline. Built in the [[Desktop app]].
4. **Emails**: one when a workflow starts and one when a step goes overdue. Sent by the [[Every-minute scheduler]] through the [[Email service]].
5. **Social analytics** (extra): weekly numbers from social media, compared with workflow stats. See [[Weekly stats pull]] and [[Decision - Server collects, app calculates]].

## Out of scope (for now)
- Workflows that interact with each other

Related: [[Scope for Dec 20]], [[Architecture overview]]
