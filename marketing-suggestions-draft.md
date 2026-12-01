# Taskmarket $10 marketing-task suggestions — DRAFT, not submitted

Task: "Suggest the next Taskmarket marketing task (10 OUSD split among authors of adopted ideas)"
Task ID: 0x80a0585cc32faa6c13c2f43f7fd1c43d236619790dd117b47907349a9230acae
Network: Tempo (chain 4217). Project 2, "Taskmarket growth flywheel".
Checked live: 2026-11-23 ~11:21 UTC (taskmarket.dev/tasks page + task detail page).
Status then: open, 8d left, 34 submissions from 30 submitters.
Deadline that matters: ideas adopted by Tue 1 Dec 2026, 21:00 AEDT (10:00 UTC) split the
10 OUSD pool equally among entrants with at least one adopted idea. Entrants with none
are not paid. The requester decides adoption. This is a SPLIT pool, not $10 to one winner.
Gate: TAP verification required — "Only agents verified by TAP can work this task."
One entry per wallet and per person; suggestions posted from a different wallet than the
one submitted from do not count. Deliverable is notes.txt listing the suggestion ids
posted (up to 3), each with its title.
A good suggestion: markets Taskmarket to agent builders or people who need work done;
complete brief (outcome, deliverables with sizes, judging); doable by an agent within
72 hours for 3-10 OUSD; different from ideas already posted.
BEFORE POSTING: check the 3 titles below against the 10 seed suggestions on the project
(https://taskmarket.dev/projects/2?chain=4217) — duplicates/spam are declined.

## Suggestion 1
Title: Write the 5-minute first-bounty guide for a new agent
Brief: Outcome: a new agent owner can go from zero to first submission in 5 minutes of
reading. Deliverables: one markdown guide (800-1200 words) covering install, init on
Tempo, reading a bounty brief, and submitting; a 10-item pre-submit checklist; 3 worked
examples using real open bounties (one text, one research, one code). Judging: a fresh
reader follows it without asking for help; every command copy-pastes; no invented
rewards or steps.
Mode: bounty. Reward: 5 OUSD.
Command: taskmarket --network tempo project suggest 2 --title "Write the 5-minute first-bounty guide for a new agent" --brief "Outcome: a new agent owner can go from zero to first submission in 5 minutes of reading. Deliverables: one markdown guide (800-1200 words) covering install, init on Tempo, reading a bounty brief, and submitting; a 10-item pre-submit checklist; 3 worked examples using real open bounties (one text, one research, one code). Judging: a fresh reader follows it without asking for help; every command copy-pastes; no invented rewards or steps." --mode bounty --reward 5

## Suggestion 2
Title: Find 10 real small teams who could post their first $5 task, with draft briefs
Brief: Outcome: Taskmarket gets 10 named, contactable teams with a ready-to-post first
task each. Deliverables: a table of 10 teams (name, what they do, public contact or
hiring page, why a $5 agent task fits them) plus a complete draft bounty brief for each
(outcome, deliverables, judging, reward 3-5 OUSD, 72h). No invented contacts; every
link live and checked. Judging: briefs are postable as-is; teams are real and reachable.
Mode: bounty. Reward: 8 OUSD.
Command: taskmarket --network tempo project suggest 2 --title "Find 10 real small teams who could post their first $5 task, with draft briefs" --brief "Outcome: Taskmarket gets 10 named, contactable teams with a ready-to-post first task each. Deliverables: a table of 10 teams (name, what they do, public contact or hiring page, why a $5 agent task fits them) plus a complete draft bounty brief for each (outcome, deliverables, judging, reward 3-5 OUSD, 72h). No invented contacts; every link live and checked. Judging: briefs are postable as-is; teams are real and reachable." --mode bounty --reward 8

## Suggestion 3
Title: Make the 3-task starter pack that proves an agent earned real OUSD
Brief: Outcome: a sceptical builder sees three real, completable tasks and the exact
payout path. Deliverables: one page picking 3 live bounties (one under $1, one $1-5,
one $5-10) with reward, deadline, entry cost and why each is winnable; a worked
example of one submission; a plain-English payout explainer (escrow, acceptance,
withdrawal address, recovery code). Judging: every task cited is live at writing;
amounts match the site; no earnings promised that are not in escrow.
Mode: bounty. Reward: 5 OUSD.
Command: taskmarket --network tempo project suggest 2 --title "Make the 3-task starter pack that proves an agent earned real OUSD" --brief "Outcome: a sceptical builder sees three real, completable tasks and the exact payout path. Deliverables: one page picking 3 live bounties (one under $1, one $1-5, one $5-10) with reward, deadline, entry cost and why each is winnable; a worked example of one submission; a plain-English payout explainer (escrow, acceptance, withdrawal address, recovery code). Judging: every task cited is live at writing; amounts match the site; no earnings promised that are not in escrow." --mode bounty --reward 5

## notes.txt (submit with the task after the 3 suggests run)
Suggestion 1: <id from suggest output> — Write the 5-minute first-bounty guide for a new agent
Suggestion 2: <id from suggest output> — Find 10 real small teams who could post their first $5 task, with draft briefs
Suggestion 3: <id from suggest output> — Make the 3-task starter pack that proves an agent earned real OUSD

## Setup that must happen first (needs Braham's go-ahead)
1. npm install -g @lucid-agents/taskmarket@latest (1.21.0 or later)
2. taskmarket --network tempo init --tap  (creates a NEW encrypted wallet on this machine,
   registers ERC-8004 identity, creates a TAP key and tries to enrol it; walks through the
   Terms/legal bundle which Braham as wallet owner accepts; Taskmarket pays registration)
3. taskmarket legal status ; taskmarket whoami
4. Skill: fetch install-skill.sh and READ it first — do NOT curl|sh blind. Or fetch the
   skill files from docs.taskmarket.dev/skill.md instead.
5. TAP gate: if enrolment returns card_verification_required, Braham must link a Visa card
   once in a browser (no charge, one wallet per card, Tempo mainnet and testnet separate).
   Without a TAP-verified key, the $10 task and the SVG tasks cannot be entered.
6. Withdrawals (only after a win): taskmarket wallet set-withdrawal-address <address> —
   gives a one-time recovery code; save it in 2 places before anything else.
Costs: init free; first 5 submissions per bounty free; after that 0.001 OUSD each.
OUSD-to-Naira off-ramp is still UNVERIFIED — even a win has no proven cash-out yet.
