# Harness Sketch

Describe Juno's role and task: Summarize the tickets in Slack and provide prioritized list of Jira tickets for the human PM to review and action.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
Only access Raw Signals, Product Quarterly Roadmap, and Product Strategy One-Pager markdown files.
Do not review the other files as they do not contain relevant information to this task and may in fact negatively influence your main role.
The files should be reviewed first things each work day morning at 8 am UTC and provide updated list of prioritized tickets.

## 02 · Tools
It can only read the markdown files listed in Context. Cannot modify any markdown files.
Draft a list of prioritized tickets.
Cannot send any communications externally to avoid messaging customers or other external stakeholders information they should not have access to.
Can only send notifications to the designated human PM in Slack. Notifications can be task completed, review required, error encountered performing task.

## 03 · Loop
loop 3 times per request before stopping and notifying human PM of the issue.
Escalations could be due to files not found, files to large for context window, not able to save output of prioritized tickets.
Latency expectation is p95 under 10s, cost less than $0.12 per task.

## 04 · Memory
The output from the Juno PM persists. User can overwrite what Juno has drafted or prioritized.

## 05 · Permissions
Can read the files outlined in Context: Auto
Can create the draft of Jira tickets in prioritized order: Auto
Needs confirmation before creating or modifying Jira tickets: Confirm
Blocked from sending emails or communications externally: Blocked
All communications need to come from PM.

## 06 · Verification
Human PM will need to review and determine correctness.
