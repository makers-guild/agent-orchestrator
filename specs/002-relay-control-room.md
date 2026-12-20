# Spec 002: Relay Control Room (run Relay from the browser)
Status: Approved by the owner (2026-12-20). Revision 5 records decisions the owner has made and waits for a review of its wording.
Revision 5 (2026-12-20): records the owner’s decisions of 2026-12-20. A finished run ends in a pull request on GitHub, and Relay neither merges into the target branch nor pushes to it. The live page shows swimlanes only. Tasks link to the requirements they cover. The plan editor changes titles and descriptions and deletes tasks, and every other change goes through the Planner. Model and effort are set in `relay.config.json` and have no controls in the app. Tokens are shown beside every cost. Adds AC-162 to AC-169 and Q54 to Q57. Removes AC-77, AC-121 to AC-128, AC-130, AC-134, AC-138 and AC-145 to AC-149. Amends US-20, US-28, US-32, US-34, the other criteria these changes touch, NFR-10 to NFR-13, NFR-20, sections 1, 6, 7 and 9, the table below, and Q33, Q39, Q41, Q42, Q44, Q45, Q47 to Q49 and Q52. A removed ID is not used again.
Revision 4 (2026-12-20): records that the owner accepted the proposed answer to every open question. Resolves Q34, Q37 to Q41 and Q44 to Q50. Adds AC-159 to AC-161 and amends AC-54, AC-65, AC-90, AC-95, AC-97, AC-98, AC-108, AC-120, AC-130, AC-133, sections 6, 7 and 9, and the table below (D39).
Revision 3 (2026-12-20): records what the owner agreed after trying the prototype. The task story opens beside the swimlanes, the live page has 2 views, and the coverage map becomes the Requirements page. Decisions of a run started in the terminal can also be taken in the app. Adds AC-155 to AC-158 and Q53, resolves Q35, Q36 and Q53, and amends US-23, AC-43, AC-45, AC-47, AC-68 to AC-70, AC-77, AC-154, NFR-13 and section 6.
Revision 2 (2026-12-20): records the owner's decisions of 2026-12-20. The plan is edited in the browser. Gate 2 has a Merge button, and a separate Push button follows it. The spec enters through the browser (upload or paste), with a spec helper as a stretch. The operator can choose Claude or Codex, the model and the effort for each agent. Runs in the same folder no longer share branches. Adds US-30 to US-34, AC-81 to AC-154, NFR-19 to NFR-22 and Q42 to Q52, and amends AC-43, AC-45 to AC-48, AC-52, AC-57, AC-62 to AC-64, AC-66, AC-67, AC-80, NFR-10 to NFR-13, NFR-18, sections 1, 6 and 7, and Q33, Q35, Q38, Q41.
Revision 1 (2026-12-17): first draft.

Spec 001 stays the source of truth for US-1 to US-14, AC-1 to AC-41 and NFR-1 to NFR-9, except for the items in the table below. This spec adds to spec 001 and, for those items, replaces it once the owner approves this spec. Spec 001 itself is not edited, so until then its text and this table differ on purpose. Its IDs continue the numbering of spec 001 (US-15 onwards, AC-42 onwards, NFR-10 onwards, Q33 onwards), so an ID names one thing across both files. Each criterion is written as a list item starting `AC-n`, so Relay can build this spec itself (D18).

## What this spec changes in spec 001
| Item in spec 001 | Old rule | New rule | Where |
|---|---|---|---|
| AC-11 | Answers go to `.relay/answers.md`. The question limit comes from config. A question is text only | Answers go to `.relay/runs/<run-id>/answers.md`. The limit is also set in the app. A question also has a recommended answer and a reason | AC-52, AC-101, AC-112, AC-150 to AC-153 |
| AC-13 | The plan is written to `.relay/plan/` and edited as a file | The plan is written to `.relay/runs/<run-id>/plan/` and edited in the app | AC-57, AC-112 |
| AC-16, D62 | A task's branch is `relay/task-<id>` | The branch is `relay/<run-id>/task-<id>` | AC-110 |
| AC-19 | The approved task merges into `relay/integration` | It merges into `relay/<run-id>/integration`, in a worktree of its own | AC-110, AC-111 |
| AC-20, D50, Q17 | Gate 2 shows the merge command, and that is all it offers | After Gate 2 is approved the operator can open a pull request from the app. The command stays as a secondary choice. Relay still never merges into the target branch | AC-63, AC-120, AC-129, AC-162 to AC-165 |
| AC-21, D39, section 7 "Pushing to remotes" | Relay never pushes, and pushing is out of scope | The engine and every agent still never push. Relay's own code pushes the run's integration branch, and only after the operator presses "Open a pull request" and confirms | AC-131 to AC-140, AC-162 |
| AC-23, section 6 | The Planner can write only `.relay/plan/`. The Integrator merges "in the main repo" | The plan folder is inside the run folder. The Integrator works in the run's integration worktree | AC-111, AC-112 |
| AC-24, D35 | Every call has a dollar and a turn cap | A Codex call has no dollar or turn cap. A time limit applies in their place | AC-107, AC-108 |
| AC-30, AC-31, D3, section 6 "Default model" | The model comes from the agent file and can be overridden by file | The `agents` key in `relay.config.json` sets provider, model and effort per role and overrides the agent file. The app has a control for the provider only. The defaults are unchanged | AC-99, AC-100 |
| AC-33 | The FakeRunner and the 2 Claude runners emit the same event types | The Codex runner does too | AC-109 |
| AC-34, D1, D42 | The default runner is the ClaudeCodeRunner | It stays the default for every role. A role can be set to Codex | AC-99 |
| AC-35, D71 | The dashboard server is read-only | In live mode it accepts requests that change things, with the token of NFR-12. Replay stays read-only | NFR-12, NFR-14 |
| AC-37 | A task board has 7 columns, and each card shows its round count | There is no task board, live or in a replay. The swimlanes show every task, and the task story shows its rounds | AC-70, AC-154 |
| D39, D63 | The integration branch lives in the target's checkout. Merges run there | It lives in its own worktree. Relay never switches the operator's checkout | AC-111, AC-114 |
| D39 | Git hooks are off for Relay's Git commands | They stay off for the engine's and the agents' commits. The target's own `pre-push` hook runs when Relay pushes for a pull request | AC-159 |
| D41 | Claude variables are removed from the agent environment | This covers Claude calls. The Codex runner needs its own rule, written after Q46 | Q46 |
| D43 | Resume keeps the run's settings and allows uncommitted changes on `relay/integration` | Resume also keeps the provider, model and effort. A run started before this change resumes with its old branch names | AC-102, AC-117 |
| D59 | Worktrees are in `.relay/worktrees/<task-id>` | They are in `.relay/worktrees/<run-id>/task-<id>` and `.relay/worktrees/<run-id>/integration` | AC-111 |
| NFR-3, D17 | The event types are those listed | `pull_request_opened` is added | NFR-13, Q42 |
| NFR-4 | Limits come from allow-lists, deny rules and hooks | A provider other than Claude also needs its own sandbox, because a failed Codex hook lets the tool run | NFR-19, Q46 |
| NFR-5 | Cost is an estimated API-equivalent dollar figure | A Codex call shows tokens and "cost not known", never $0 | AC-107, NFR-21 |
| Section 7 "Non-Claude models" | Out of scope | Codex is in scope. Antigravity stays out of scope | Section 7 |

## 1. Problem
Relay's dashboard shows a run but cannot steer it. Starting a run, answering the Analyst, approving or editing the plan, handling a stuck task, raising a budget cap, reviewing the result, sending it to GitHub and resuming a paused run all happen in a terminal, and editing the plan means opening a JSON file in an editor while a prompt waits. The spec must be a file on disk, named with a terminal flag, and the model of each agent is chosen in an agent file. The operator has to watch 2 windows and type exact replies.

Two runs in the same folder also collide today, because both use the branches `relay/integration` and `relay/task-<id>`, and no lock stops 2 processes driving the same run.

The dashboard also leaves questions about a run unanswered. It does not show which acceptance criteria are covered and done, how one task got to where it is, what the rework cost, or when the run will finish. The swimlanes use one colour for every block, so a pass and a fail look alike until you find a small glyph.

Control Room turns the dashboard into the place where the operator runs Relay. The operator types 1 command, and every other action happens in the browser: giving the spec (upload, paste, or with a helper), choosing Claude or Codex for each agent, editing the plan, and, after the final review, opening a pull request. The code is then read and merged on GitHub. Each run has its own branches and worktrees, so 2 runs in the same repo do not collide. Replay viewers get the same views, without the controls.

## 2. Users
- **Primary: the operator (the owner).** Starts, steers and reviews runs from the browser.
- **Secondary: viewers.** Watch a recorded run on the public replay site. They see every view in this spec except the controls.

## 3. User stories
**Running Relay from the browser**
- US-15: As an operator, I want to type 1 command and do everything else in the browser, so that I never switch back to the terminal during a run.
- US-16: As an operator, I want a home page that lists my runs and lets me start, resume and open them, so that I don't need run IDs or CLI flags.
- US-17: As an operator, I want to answer the Analyst's questions in the browser, so that answering feels like a conversation and not a prompt.
- US-18: As an operator, I want to see, edit and approve the plan as a visual task graph that checks itself as I edit, so that I can fix the plan before any code is written without touching JSON (Gate 1).
- US-19: As an operator, I want to handle a task that needs me, and a budget pause, from a panel that shows what led to it, so that I can decide with the facts in front of me.
- US-20: As an operator, I want to review the finished run in the browser, task by task with the full diff, so that I can decide whether to open a pull request, and open it from the same page (Gate 2).
- US-21: As an operator, I want to be told when the run is waiting for me, even when the tab is in the background, so that a run never sits idle without my knowing.
- US-22: As an operator, I want to edit the target's Relay settings in a checked form, so that I don't hand-edit `relay.config.json`.

**Understanding a run (operator and viewer)**
- US-23: As an operator or viewer, I want a Requirements page that shows every acceptance criterion of the spec and how far it has got, so that I can see at a glance what is done and what is missing.
- US-24: As an operator or viewer, I want to open one task and read its whole story, round by round, so that I can see why it was sent back and what changed.
- US-25: As an operator, I want a forecast of the remaining cost and time while a run is going, so that I can decide early whether the budget is enough.
- US-26: As an operator or viewer, I want the key moments of a run marked and linkable, so that I can jump to a rejection or a gate and share a link to it.
- US-27: As an operator or viewer, I want a summary of what the second opinions caught and what the rework cost, so that I can judge whether the Tester and Reviewer pay for themselves.
- US-28: As an operator or viewer, I want swimlanes that show role and outcome at a glance, so that I can read a run without clicking every block.
- US-29: As an operator, I want a command palette and keyboard shortcuts, so that I can move around the app without the mouse.

**Starting, choosing agents and delivering (added in revision 2)**
- US-30: As an operator, I want to give the spec by uploading a file or pasting text in the browser, so that I never put a file in the repo or type a path to start a run.
- US-31 (stretch): As an operator, I want an agent to help me write the spec from my idea in plain words, so that I can start from an idea and not from a finished document.
- US-32: As an operator, I want to choose, for each agent, whether Claude or Codex runs it, and set the number of questions and parallel tasks, so that I control quality, speed and cost from the browser.
- US-33: As an operator, I want each run to have its own branches, worktrees and files, so that 2 runs in the same repo do not collide.
- US-34: As an operator, I want to open a pull request for the finished run from the browser and get its link, so that I read and merge the code on GitHub, I need no Git command, and nothing is sent to a remote without my say.

## 4. Acceptance criteria
"The app" is the dashboard served by `relay ui`. "Live mode" is the app talking to that server. "Replay mode" is the static site of AC-41. Unless a criterion says otherwise, a view that only reads events works in both modes.

**One command (US-15)**
- AC-42 (US-15): Given Relay is installed, when I run `relay ui` with no other arguments, then the server starts and opens the app's home page in my default browser. No other command is needed for any action in this spec.
- AC-43 (US-15): Given the app is open, when I stop the server (Ctrl+C or closing the terminal), then every run in progress that the app drives stops where it is, exactly as Ctrl+C does for `relay run`, and `relay ui` can resume it later (AC-6).
- AC-44 (US-15): Given the browser tab is closed while a run waits for a decision, when I open the app again, then the same decision is waiting, with nothing lost.
- AC-45 (US-15): Given `relay run`, `relay resume` and `relay ui <run-id>`, then they behave as spec 001 describes, except for the run's branch, worktree and folder names (AC-110 to AC-112). A run started in the terminal is shown in the app, and its decisions can be taken in either place (AC-157).
- AC-157 (US-15): Given a run started in the terminal waits for a decision (an Analyst question, Gate 1, a task that needs a human, a budget pause or Gate 2), then the app offers the same decision as for a run it started, and the terminal keeps its own prompt open. The first answer counts. The other place then shows what was decided and accepts no 2nd answer. The terminal process still drives the run (AC-115), and stopping the app does not stop it.
- AC-158 (US-15): Given a run started in the terminal waits for a decision and its terminal process has ended, then the app says so and offers "Resume" (AC-49) in place of the decision, so no answer is sent to a run that nothing is driving.

**Home and runs (US-16)**
- AC-46 (US-16): Given the home page, then it lists the runs of every repo opened before, newest first, each with its repo, spec, status (running, waiting for you, paused, finished), outcome, estimated cost, elapsed time and tasks done out of the total.
- AC-47 (US-16): Given the "New run" form, when I type or paste the path of a repo, or pick one used before, and give a spec (AC-84), then the app shows preflight checks before the start button is enabled: the folder is a Git repo with no uncommitted changes (AC-25), the spec defines criteria as `AC-n` items (D18, AC-85), the test, lint and build commands exist, and every provider chosen for a role is installed and signed in (AC-103). Each failed check says how to fix it.
- AC-48 (US-16): Given the "New run" form, then it shows the settings the run will use (runner, provider per role, `maxQuestions`, `maxParallel`, budget caps) from the target's config, lets me change them for this run, and offers a "Demo run" option that uses the FakeRunner with no API calls (AC-34). The run records the settings it starts with (AC-102).
- AC-49 (US-16): Given a paused or interrupted run, when I press "Resume" on it, then it continues as `relay resume <run-id>` would, including the budget question of D56 when the pause was a budget pause.
- AC-50 (US-16): Given a run in progress, when I press "Stop", then the app asks me to confirm, and the run stops where it is and can be resumed, as with Ctrl+C.

**Analyst questions (US-17)**
- AC-51 (US-17): Given the Analyst has questions, then the app shows them one at a time as a conversation, with "Question n of N", and an empty answer cannot be sent (AC-11).
- AC-52 (US-17): Given I have answered every question, then the answers are saved to the run's `answers.md` (AC-112) exactly as they are from the terminal, and planning starts.
- AC-150 (US-17): Given the Analyst asks a question, then it also gives a recommended answer and a reason of 1 or 2 sentences, and the app shows both under the question, labelled as a recommendation. If the Analyst has no basis for one, it says so and the app shows "No recommendation" with what it would need to know.
- AC-151 (US-17): Given a question with a recommendation, then I can press "Use this answer", edit it first, or write my own. No answer is chosen or sent until I act, also when I leave the question waiting.
- AC-152 (US-17): Given I have answered, then `answers.md` and the events hold the answer I gave, and whether it was the recommendation, an edited version or my own. The Planner gets only my answers, never a recommendation I did not use.
- AC-153 (US-17): Given a run in the terminal, then the recommendation and its reason are printed under the question, and an empty reply is still refused (AC-11). A log written before this change, with questions and no recommendations, still replays (NFR-22).

**Plan editor and Gate 1 (US-18)**
- AC-53 (US-18): Given the plan is at Gate 1, then the app shows the task graph as cards connected by dependency arrows, laid out left to right in dependency order, and `PLAN.md` beside it.
- AC-54 (US-18): Given the plan editor, then I can change a task's title and description, and delete a task. Deleting a task also removes it from the tasks that were to start after it. The editor has no control for the requirements a task covers, its size or its dependencies, and no button that adds a task: I ask the Planner for those changes in words (AC-141). A task's ID cannot be changed.
- AC-55 (US-18): Given I edit the plan, or accept a change from the Planner, then it is checked with the same rules the engine uses (AC-2, AC-12): cycles, uncovered criteria, duplicate IDs, size L and the schema. Each problem is shown on the task or arrow it concerns, and "Approve" is disabled while any problem remains. When a deletion leaves a criterion uncovered, the message names the criterion and offers undo (AC-81) and a request to the Planner (AC-141).
- AC-56 (US-18): Given the plan editor, then a coverage strip lists every criterion of the spec and the tasks that cover it, and an uncovered criterion is marked. Clicking a criterion shows its wording and the titles of those tasks.
- AC-168 (US-18): Given the plan is at Gate 1, when I select a task, then the app lists the requirements it covers, each with its wording and its ID, and I cannot edit that list. In an approved plan, selecting a task opens its story, which has the same list (AC-167).
- AC-57 (US-18): Given I have edited the plan, when I press "Approve", then the edited graph is written to the run's `plan/tasks.json` (AC-112) and taken through the reload path of D15, so the run records `plan_accepted` with source `reload`, the same as an edit made in a text editor.
- AC-58 (US-18): Given I have edited the plan, then I can see what changed from the Planner's version and reset to it.
- AC-59 (US-18): Given the plan is at Gate 1, when I press "Reject" and confirm, then the run ends as in AC-14.

**Needs human, budget and Gate 2 (US-19, US-20)**
- AC-60 (US-19): Given a task reaches Needs human, then the app shows its story (AC-70) and the options of D10: retry with a note, skip or stop. "Retry" is offered only when the engine offers it, and the note cannot be empty.
- AC-61 (US-19): Given a budget pause, then the app shows which cap was reached, what has been spent and the forecast of AC-72, and the options of D56: continue (when allowed), raise the cap or stop. A raised cap must be above the floor the terminal enforces.
- AC-62 (US-20): Given the run reaches Gate 2, then the app shows the final summary, a card per task with its status, rounds and cost, the tasks that need a human or were blocked (D11), the result of the last build and test, and the full diff of the run's integration branch against the branch the run started from (AC-118), grouped by file.
- AC-63 (US-20): Given Gate 2, when I approve or reject, then the decision is recorded as from the terminal. After an approval the page offers "Open a pull request" (AC-120) and shows the merge command with a "Copy" button as a secondary choice (AC-129). A rejection offers neither.

**Being told (US-21)**
- AC-64 (US-21): Given a run is waiting for me, then a "Your turn" bar is shown on every page of the app with which run and what is waiting and a link to it, and the tab title starts with a marker. The home page marks every run that is waiting.
- AC-65 (US-21): Given I have allowed browser notifications, when the run starts waiting for me or finishes, then a browser notification is shown, also when the tab is in the background, and the app plays no sound. If I have not allowed them, the app asks once and works without them.

**Settings (US-22)**
- AC-66 (US-22): Given a repo on the home page, when I open its settings, then the app shows `relay.config.json` as a form with the defaults filled in, including the provider of each role (AC-97, AC-100), and checks every change against the config schema before saving.
- AC-67 (US-22): Given a run in progress in that repo, then the settings can be viewed but not saved, so a run never changes settings while it works. A saved change applies only to runs started after it (AC-102).

**Requirements page (US-23)**
- AC-68 (US-23): Given a run, then the Requirements page shows every criterion from `run_started` as a row with its wording, its stage in words and its ID. For a run recorded without the wording, the row shows the titles of the covering tasks in its place (Q53). The app calls a criterion a "requirement". The stage is that of the covering task that is furthest behind, or "Partly done" when some of its tasks are done and the rest have not started. A requirement is done when every task that covers it is merged. The rows are in 4 groups, in this order: "Needs attention" (a task needs a human, was skipped or is blocked, or no task covers it), "In progress", "Not started" and "Done". "Done" is collapsed while any other group has rows. A line at the top gives the counts, for example "2 of 5 done, 1 needs attention", and a strip of squares, 1 per requirement, shows each stage by colour and glyph.
- AC-69 (US-23): Given I click a row, then it opens to list the tasks that cover that requirement with their status, and clicking a task opens its story. Before the plan is approved, it opens the task in the plan. Clicking a square opens its row and scrolls to it.

**Task story (US-24)**
- AC-70 (US-24): Given I click a block or a task name in the swimlanes, or a task anywhere else in a run whose plan is approved, then the task story opens: a timeline of every round with each agent call, the verdicts and their numbered points, rejection reasons, notes from the operator, the merge into the integration branch, and each attempt's diff. The story opens beside the swimlanes, in view without scrolling the page, or over them on a narrow window. A close button and Esc close it. Clicking the questions and plan row, or a block in it, shows what the Analyst and the Planner did.
- AC-167 (US-24): Given a task story, then it lists the requirements the task covers, each with its wording and its ID, and clicking one opens that requirement on the Requirements page (AC-68). With AC-69, I can go from a requirement to its tasks and from a task to its requirements. For a run recorded without the wording (Q53), the list shows the IDs.

**Forecast (US-25)**
- AC-71 (US-25): Given at least 1 task is done, then the meters show an estimated cost and time to finish, worked out from the done tasks and the tasks left, and labelled as an estimate (NFR-5).
- AC-72 (US-25): Given the forecast is above the run cap, then the cost meter says so before the cap is reached.
- AC-166 (US-25): Given the app shows the cost of a call, a task, an agent or a run, then it shows the tokens used beside it, input and output added together, from the token counts the events already hold. A forecast shows no tokens.

**Moments and links (US-26)**
- AC-73 (US-26): Given a run, then rejections, gates, operator decisions, guard blocks, pauses and merges into the integration branch are marked on the replay scrubber, and "next moment" and "previous moment" jump between them. There is no separate list of moments.
- AC-74 (US-26): Given I have a block selected at a point in a replay, then the address bar holds a link that opens the replay at that point with that block selected.

**Insights (US-27)**
- AC-75 (US-27): Given a finished run, then an insights view lists each Tester failure and Reviewer request for changes with its points and task, and shows the estimated cost and time of rework (all rounds after the first) as a share of the run.

**Visual design (US-28)**
- AC-76 (US-28): Given the swimlanes, then each role has its own colour, each finished block shows its outcome by shape and colour, and each block shows a short label (task ID and what the agent did) when there is room.
- AC-78 (US-28): Given a task is selected, then its blocks and arrows stay highlighted in the swimlanes and the other tasks are dimmed.
- AC-154 (US-28): Given a run with many tasks, then the swimlanes group lanes by task: each task is 1 row that expands to a row per agent. Lane names stay visible while scrolling sideways, handoffs are drawn as arrows, and a rejection arrow differs from a forward one by shape as well as colour. The swimlanes are the only view of the agents' work, in a live run and in a replay.
- AC-155 (US-28): Given the live page, then a section under the swimlanes named "What happened so far" lists the events of the run in plain words, newest first. It is collapsed until I open it.
- AC-156 (US-28): Given a run is live, when new events arrive, then an open task story stays open on the same task, and a click that is in progress still takes effect.

**Keyboard (US-29)**
- AC-79 (US-29): Given the app, when I press Ctrl+K (Cmd+K on macOS), then a command palette opens that finds runs, tasks, criteria, moments and the actions available now.
- AC-80 (US-29): Given an action that ends, approves or sends something (approve, reject, stop, skip, open a pull request), then neither a shortcut nor the palette performs it without a confirmation step.

**Plan editor, more (US-18)**
- AC-81 (US-18): Given the plan editor, when I press undo or redo (button or Ctrl+Z, Ctrl+Y; Cmd on macOS), then the last change is reverted or re-applied, one change per step, back to the Planner's version.
- AC-82 (US-18): Given I have unsaved edits to the plan, when I close the tab and open the app again, then the same edits are back and marked as unsaved. Approving or resetting clears them.
- AC-83 (US-18): Given the plan editor, then each task card leads with its title and description in plain words, shows its ID in a secondary position, and no page shows raw JSON.
- AC-141 (US-18): Given the plan is at Gate 1, when I write a change in plain words (for example "split this task in 2") and send it, then the Planner is called with the current plan, including my unsaved edits, and my instruction. An empty instruction cannot be sent.
- AC-142 (US-18): Given the Planner answers, then the app shows its plan as a change against the current one (as in AC-58), and nothing is applied until I press "Accept". "Discard" leaves the plan as it was, and an accepted change can be undone (AC-81).
- AC-143 (US-18): Given the Planner's answer breaks a plan rule (AC-55), then the app shows the problems and does not offer "Accept". The current plan stays as it was.
- AC-144 (US-18): Given such a Planner call, then it is recorded and counted in the run's cost, and the per-call and run caps apply to it (AC-24). "Approve" is disabled while the call is in progress.

**Spec by upload or paste (US-30)**
- AC-84 (US-30): Given the "New run" form, then I can give the spec by pasting text, by uploading a `.md` or `.txt` file (a button, or drag and drop), or by choosing a file already in the repo, and the text appears in an editable box.
- AC-85 (US-30): Given spec text in the box, then the app lists the criteria it finds (each `AC-n` item, with its ID and first words) and updates the list as I type, using the rule of D18.
- AC-86 (US-30): Given the text has no `AC-n` criteria, then "Start" is disabled, the box says why, and the app offers to turn the text into criteria with the spec helper when the helper is available (AC-90).
- AC-87 (US-30): Given a file or pasted text larger than 1 MB, or a file that is not `.md` or `.txt`, then the app refuses it with a message that names the limit, and nothing is saved.
- AC-88 (US-30): Given I start a run from text I pasted or uploaded, then the text is saved as a file under `.relay/specs/` in the target and the run copies it as it copies a spec from the repo (D40). `git status` of the target shows no change (D38).
- AC-89 (US-30): Given I edit the text before I start, then the run gets the text as it is when I press "Start", and a file I uploaded or chose in the repo is not changed on disk.

**Spec helper (US-31, stretch)**
- AC-90 (US-31): Given the "New run" form, when I choose "Describe it" and write my idea in plain words, then the helper asks short questions one at a time, each answered in the browser, and an empty answer cannot be sent. I can skip a question, and the helper then drafts the spec without that answer.
- AC-91 (US-31): Given the helper is running, then it can read the repo and edit nothing: a write attempt is blocked by the tool allow-list or the guard (AC-23, NFR-4) and logged, and the target is unchanged afterwards.
- AC-92 (US-31): Given I have answered its questions, then the helper drafts a spec with a Problem, numbered `AC-n` criteria and an Out of scope list, and the draft appears in the editable box of AC-84 with the live criteria list of AC-85.
- AC-93 (US-31): Given a draft, when I ask for a change in words (for example "make it simpler"), then the helper returns a revised draft, and I can still edit the text by hand.
- AC-94 (US-31): Given a draft, then no run exists and nothing is written to the repo until I press "Use this spec" and then "Start".
- AC-95 (US-31): Given the helper works, then its estimated cost so far is shown, and a call that reaches the per-call cap stops with a message and keeps the draft so far. The cost is shown on the "New run" form and is not counted in any run's cost.
- AC-96 (US-31): Given the helper is unavailable or fails, then pasting, uploading and choosing a file still work and a run can still start.

**Claude or Codex (US-32)**
- AC-97 (US-32): Given the settings form or the "New run" form, then each role (Analyst, Planner, Builder, Tester, Reviewer, Integrator) has 1 control, the provider (Claude or Codex). Model and effort have no control in the app. They are set per role under the `agents` key of `relay.config.json` (AC-100). Once the spec helper exists (US-31, stretch), it is a 7th role under that key. It runs on Claude, with sonnet by default, and has no control in the form.
- AC-98 (US-32): Given the form, when I use the control that sets every role at once, then each role takes that provider, except a role that is not supported for it (AC-106), which keeps its value and is named in a message.
- AC-99 (US-32): Given no `agents` key in the config, then every role runs on Claude with the models of spec 001 section 6, and a run behaves as before.
- AC-100 (US-32): Given I save the form, then the provider of each role is written to `relay.config.json` under an `agents` key. I can add a model and an effort there by hand (for example `{"agents":{"reviewer":{"provider":"codex","model":"<codex model>","effort":"high"}}}`). The key overrides the `model` of the agent file for that role, and the config schema rejects an unknown role, an unknown provider or an unknown key (D30). Saving the form keeps a model and effort set by hand, except for a role whose provider I change: its model and effort are removed, because they belong to the old provider, and the form says so.
- AC-101 (US-32): Given the form sets `maxQuestions` (at least 0) and `maxParallel` (at least 1), then a run uses them: with `maxQuestions` 3 and an Analyst scripted to ask 7, 3 questions are asked and the rest are dropped and logged (D21); with `maxParallel` 1, never more than 1 task is in progress (D12).
- AC-102 (US-32): Given a run starts, then the provider, model, effort, `maxQuestions` and `maxParallel` it starts with are recorded in the run, a later change to the config does not affect it, and `relay resume` uses the recorded values (D43).
- AC-103 (US-32): Given a provider, then the form offers it only if its command-line tool is installed and signed in on this computer. Otherwise it is greyed out and says how to fix it.
- AC-104 (US-32): Given a role is set (in the config file, for example) to a provider whose tool is missing or signed out, when I start or resume a run, then Relay refuses, names the role and the provider, says how to fix it, and changes nothing.
- AC-105 (US-32): Given a role is set to a provider, when the run starts, then Relay shows before the first call that the provider's limits hold for that role: a test write is blocked for a read-only role, and a test `git push` is blocked for a writing role. If either cannot be shown, the run is refused and names the role and provider. For Claude, the checks of D41 and D47 are this proof.
- AC-106 (US-32): Given a role that is not yet supported for Codex, then the provider list says so next to that role, and Codex cannot be chosen for it. Support is added in this order: Reviewer, Analyst and Planner first, then Builder, Tester and Integrator.
- AC-107 (US-32): Given a Codex call reports tokens and no dollar cost, then the app shows the tokens and "cost not known", never $0, the run cap counts only the costs that are known, and the cost meter says that Codex calls are not counted.
- AC-108 (US-32): Given a Codex call runs longer than its time limit (20 minutes by default, set in the config like the other limits), then Relay stops it and pauses the run as for any failed call (D32), in place of the turn and dollar caps that Codex does not offer.
- AC-109 (US-32): Given recorded Codex output, then the Codex runner emits the same sequence of normalised event types as the FakeRunner does for the same scripted interaction (extends AC-33). The recording is made from real calls once Q46 is answered.

**Separate runs (US-33)**
- AC-110 (US-33): Given a run with ID `<run-id>` starts, then it creates only the branches `relay/<run-id>/integration` and `relay/<run-id>/task-<id>`, and AC-26 holds for them.
- AC-111 (US-33): Given a run starts its tasks, then each task has its worktree at `.relay/worktrees/<run-id>/task-<id>`, and the integration branch has its own worktree at `.relay/worktrees/<run-id>/integration`, where every integration merge and check runs. No other run uses them.
- AC-112 (US-33): Given a run, then its plan, `PLAN.md`, answers and spec copy are in its run folder `.relay/runs/<run-id>/` (`plan/`, `answers.md`, `spec.md`), and no run reads or writes another run's.
- AC-113 (US-33): Given 2 runs on the same repo at the same time, then neither run's events, branches, worktrees or files change because of the other, and each finishes with its own result (checked with the FakeRunner and local Git).
- AC-114 (US-33): Given any run, then the operator's checkout keeps its branch, its HEAD and its files from start to finish, also when a pull request is opened. This is checked by comparing before and after.
- AC-115 (US-33): Given a run is driven by 1 process, when a 2nd process tries to drive the same run (resume, the app or the terminal), then it is refused with a message that names the process holding it, and nothing changes.
- AC-116 (US-33): Given the lock of a run names a process that no longer exists, when I resume the run, then Relay clears the lock and continues.
- AC-117 (US-33): Given a run started before this change (branches `relay/integration` and `relay/task-<id>`, worktrees in `.relay/worktrees/<task-id>`, plan in `.relay/plan/`), when I resume it, then it continues with those names, nothing is renamed, and its pull request (AC-162) uses those names.
- AC-118 (US-33): Given a run starts, then it records the branch and the commit it started from. The Gate 2 diffs and the pull request use that branch as the target.
- AC-119 (US-33): Given 2 runs that changed the same code, then each has its own branch and its own pull request, and opening one changes nothing in the other. When the first is merged on GitHub and the second then conflicts with it, GitHub shows the conflict and it is resolved there.

**Pull request (US-34)**
- AC-120 (US-34): Given Gate 2 is approved and the run has no pull request, then the page offers "Open a pull request", whether the app or the terminal started the run, as long as no other process is driving it (AC-115). Given Gate 2 is rejected or still waiting, then it does not. Relay never merges into the target branch, and AC-26 holds.
- AC-131 (US-34): Given the repo has no remote, then "Open a pull request" is not offered, the page says there is no remote, and the merge command of AC-129 is shown.
- AC-164 (US-34): Given the remote is not on GitHub, the target branch is not on the remote, or the GitHub command-line tool (`gh`) is not installed or not signed in, then "Open a pull request" cannot be pressed, the page says which of these it is and how to fix it, nothing is sent, and the merge command of AC-129 is shown. For `gh`, the page gives the 2 steps (install it, then run `gh auth login`) and a "Check again" button that looks again without restarting the app or the run.
- AC-169 (US-34): Given the "New run" form, then the preflight checks (AC-47) say that a pull request needs `gh`, and whether it is installed and signed in. If it is not, the check is a warning with the same 2 steps, and the run can still start. The Review page also says beside the button that a pull request needs `gh`.
- AC-161 (US-34): Given I press "Open a pull request", then the remote is the upstream remote of the target branch, else `origin`, else the only remote. If there are several and none of these applies, the confirmation asks me to choose one, and I cannot confirm until I have.
- AC-133 (US-34): Given the remote is known (AC-161), then a confirmation shows the remote's name and address with any credentials removed, the run's integration branch, the target branch, the title of the pull request and the list of commits it will hold, and "Cancel" changes nothing.
- AC-162 (US-34): Given I confirm, then Relay pushes the run's integration branch to the remote and uses `gh` to open a pull request from it into the target branch. The title is the spec's title. The description lists the tasks, the requirements each one covers, any task that was skipped or blocked, and the result of the last build and test.
- AC-163 (US-34): Given the pull request is open, then the page shows its link, which opens the pull request on GitHub in a new tab, and "Open a pull request" is no longer offered. The link is still there when I open the run again later.
- AC-165 (US-34): Given the branch was pushed and the pull request could not be opened, then the app says that the branch was sent and the pull request was not opened, shows the message from `gh`, and offers to try again. Given a pull request for that branch already exists, then Relay shows its link and opens no 2nd one.
- AC-132 (US-34): Given Gate 2 is approved, then nothing is sent to any remote until I press "Open a pull request" and confirm. The config schema has no setting that pushes or opens a pull request automatically (D30).
- AC-135 (US-34): Given any push, then Relay never uses a force option and never a refspec that forces.
- AC-136 (US-34): Given Git or `gh` cannot sign in without a prompt, then the action fails with their message and how to sign in, and Relay never asks for, reads or stores a password or token.
- AC-137 (US-34): Given a push, then it sends only the run's integration branch. It sends no tags, no task branch and not the target branch.
- AC-139 (US-34): Given an agent of any provider tries by itself to run `git push` (AC-5) or to open a pull request with `gh`, then it is blocked and logged. This does not affect the button: when I press "Open a pull request" and confirm, Relay's own code pushes the branch and opens the pull request (AC-162), and no agent is called.
- AC-140 (US-34): Given a pull request was opened, then the run records the remote, the branch, the commit sent and the pull request's address (Q42). A rebuild of `run.json` from the events equals the saved one (AC-27).
- AC-159 (US-34): Given the target has its own `pre-push` hook, when I confirm, then the hook runs. If it rejects the push, then nothing is sent, no pull request is opened, the app shows the hook's output, and Relay does not retry until I press "Open a pull request" again. The hooks stay off for the engine's and the agents' commits (D39).
- AC-160 (US-34): Given the run started from a detached HEAD (the repo was not on a branch), or the branch it started from no longer exists, then the run can start and reach Gate 2, the preflight checks warn about a detached HEAD, "Open a pull request" is not offered, the page says why, and the merge command of AC-129 is still shown.
- AC-129 (US-34): Given Gate 2 is approved, then the merge command for the run's branch names is shown with a "Copy" button as a secondary choice, and copying it changes nothing.

## 5. Non-functional requirements
- NFR-10 **The engine is unchanged in its decisions:** the app is a second implementation of the `Operator` interface. Every decision taken in the app records the same events as the same decision taken in the terminal, so resume, replay and reports cannot tell them apart. NFR-1 still holds. Opening a pull request is an action of Relay's own code after Gate 2, not a decision of the engine (Q42).
- NFR-11 **Testability:** every criterion in this spec is tested with the FakeRunner and without the network (AC-9). Server tests use a local port only. The browser operator is tested against the engine with scripted decisions. Pull request tests use local Git repos only, with a local bare repo as the remote and a stand-in for `gh`, in the Git test group (D36). The Codex and spec helper criteria are tested with recorded output and scripted replies, never with a call to Codex or Claude.
- NFR-12 **Security:** the server listens on 127.0.0.1 only and keeps the Host checks of D71. Every request that changes something needs a token that `relay ui` puts in the address it opens, and is refused without it, or with a cross-site Origin. Transcripts and repo files outside the run folder are not served, except the spec and plan the operator is editing and the files the "New run" form checks. Uploaded and pasted text is limited to 1 MB. A request to open a pull request also needs the confirmation step of AC-133, and a request for the address of a remote never returns its credentials.
- NFR-13 **Events are the only source for the views:** the Requirements page, task story, forecast, moments, insights and highlighting are worked out from `events.jsonl` with the shared model, so they work in replay mode with no server. The only new event type is `pull_request_opened` (Q42), and `run_started` gains an optional field with the wording of each criterion (Q53). The provider, model and effort of each role are read from the run's recorded settings (AC-102).
- NFR-14 **Replay stays read-only:** the static site has no controls, no settings, no forms and no calls to a server.
- NFR-15 **Accessibility:** every control works with the keyboard and has a visible focus. Colour is never the only signal: outcomes also use a shape or a word. Text meets WCAG AA contrast in the light and dark themes. Motion is turned off when the system asks for reduced motion.
- NFR-16 **Layout:** the app works from 375px wide to wide screens. On narrow screens the views stack, and the swimlanes scroll sideways inside their own frame.
- NFR-17 **Platform:** as NFR-8. The repo and spec fields accept Windows paths with spaces.
- NFR-18 **Dependencies:** no new runtime dependency without the owner's agreement. The graph layout and the charts are drawn with SVG by hand, as the swimlanes are now. Uploading a file needs no library: the browser reads it and sends the text.
- NFR-19 **A provider runs a role only when its limits are proven:** a role runs on a provider only if the preflight of AC-105 shows the role's limits hold. A hook alone is not enough for a provider whose tools run when the hook fails, so such a provider also needs a sandbox that enforces the limit.
- NFR-20 **Pull request safety:** Relay never moves the target branch, on this computer or on a remote. It pushes only the run's integration branch, from a confirmed click, and never forces a push. It uses the operator's own Git and `gh` sign-in without reading or storing credentials. Only the operator's click opens a pull request. An agent cannot push or open one by itself (AC-139).
- NFR-21 **Costs are not invented:** when a provider reports no dollar cost, the app shows what it knows (tokens, time) and says the cost is not known. A figure the app cannot know is never shown as $0.
- NFR-22 **Old runs keep working:** an `events.jsonl`, `run.json` and report written before this revision still replay, rebuild and resume (AC-27, AC-117). A new field is optional when read.

## 6. Design direction
This section guides the visual design. It is not a list of criteria.

**Concept: a control room.** The page reads like a calm operations screen: the run's state is visible at all times, and attention colour appears only when something needs the operator.

**Layout**
- A left rail with the pages: Home, Run, Plan, Requirements, Insights, Settings. The Plan page matters most at Gate 1, and Insights after the run. "New run" is a button on Home that opens a page with the spec box (paste, upload, "Describe it"), the criteria found, the agent settings and the preflight checks.
- A top bar with the run's name, a status pill (running, waiting for you, paused, finished) and the meters: cost against the cap with the forecast as a faint extension of the bar, elapsed time with an estimated finish, and tasks done out of the total.
- The "Your turn" bar sits at the bottom of every page and slides up when a decision is waiting. It holds the decision itself for short ones (a question, a needs-human choice) and links to the Plan or Review page for long ones.
- The Review page, after Gate 2 is approved, ends with a delivery panel with 1 button, "Open a pull request". It opens a confirmation that names what will be sent and where. Afterwards the panel shows the link to the pull request as its main element. The copyable merge command is a small link under it.
- The agent settings are a table of 6 rows, 1 per role, with a provider switch, and 1 row above it that sets every role at once. A provider that is not installed or not supported for that role is greyed out, with the reason in words.

**Colour**
- One hue per role, used for lane labels and block borders: Analyst, Planner, Builder, Tester, Reviewer, Integrator. All are mid-saturation, so they read in both themes.
- Outcome colours are kept separate from role colours: green for pass and approve, red for fail, rejection arrows and problems, and amber only for "waiting for you". Amber appears nowhere else, so it always means the operator.
- Neutral greys carry everything else. The dark theme is the default and the light theme matches it.

**Type**
- A sans-serif for text and a monospace for IDs (T06, AC-12), costs and durations, so IDs line up and stand out in prose.

**Signature views**
- **Requirements page:** headed "What you asked for". The strip of squares fills in as the run goes, from dashed outline (not started) to solid (done), and the grouped rows sit under it. In a replay the strip is the clearest picture of progress, and the best candidate for the README image.
- **Plan graph:** task cards in columns by dependency depth, with curved arrows. Problems show as a red outline on the card or arrow with the message under it. Each card leads with plain words, and the ID is small and secondary. Undo, redo and the box for asking the Planner sit above the graph. The graph is the only view of the plan.
- **Task story:** a vertical timeline. Each round is a row of role-coloured steps, and a rejection is a red step with its points opened underneath. It sits to the right of the swimlanes and starts with the requirements the task covers, in words.

**Motion**
- New blocks grow from their start, handoff arrows draw from source to target, and the squares of the Requirements page fill when their stage changes. Each animation lasts under 300ms and is skipped with reduced motion.

**Empty and waiting states**
- Every view says what it will show and when, for example "The Planner links each requirement to a task when it writes the plan."

## 7. Out of scope
- Merging into the target branch or pushing to it, resolving a conflict with the target branch, automatic pushes or pull requests, a force push, and pushing tags or task branches.
- Following a pull request after it is opened (its reviews, its checks, whether it was merged), and hosts other than GitHub.
- A view for reading code beyond the diffs of AC-62 and AC-70. GitHub does that.
- A task board or list of agents, and controls for model and effort.
- Antigravity (`agy`) or any provider other than Claude and Codex. A runner for it is future work.
- Changing limits or the plan in the middle of a run, other than the budget question of D56.
- Editing agent files (`agents/*.md`) in the app.
- Comparing runs with each other.
- Access from another device (Q34).
- A desktop app or installer. The 1 command is `relay ui`.
- Everything listed in spec 001 section 7, except pushing to remotes and non-Claude models, which this spec changes (see the table at the top).

## 8. Questions
**Resolved (owner, 2026-12-20)**
- The plan is edited in the browser, with no JSON and no terminal (AC-53 to AC-59, AC-81 to AC-83, AC-141 to AC-144).
- Q33. **What follows Gate 2.** The operator opens a pull request from the app, and the code is merged on GitHub. Relay never merges into the target branch, as D50 says. This replaces the Merge and Push buttons of revisions 2 to 4 (US-34).
- The spec enters through the browser, by upload or paste (US-30). An agent that helps write the spec is a stretch (US-31).
- The operator can choose Claude or Codex for each agent, and set the number of questions and parallel tasks in the browser (US-32). Leaving Antigravity for later is a proposal (section 7).
- Runs in the same folder must not collide (US-33).
- Each Analyst question comes with a recommended answer and a reason, and the operator decides (AC-150 to AC-153).
- Q42. **How a pull request is recorded.** 1 new event type, `pull_request_opened` (remote, branch, commit, address), is appended after `run_finished`, and `run.json` is rebuilt from it (AC-140). Older logs do not have it and replay unchanged (NFR-22).
- Q43. **Asking the Planner for plan changes in words.** It is in scope (AC-141 to AC-144).
- Q51. **What keeps runs apart.** The run ID (for example `20261220-110222-1907`) names the branches and worktrees, not a GUID, because each run already has one and a person can read it. Each run also has its own plan and answers (AC-110 to AC-112).
- Q52. **A conflict with the target branch.** It shows on the pull request and is resolved on GitHub. Relay does not resolve it (AC-119).
- Q53. **Where the wording of a requirement comes from.** `run_started` also records the wording of each criterion, as an optional field, so a replay with no server can show it. A run recorded before this change shows the titles of the tasks that cover each ID (AC-68, NFR-13, NFR-22).
- Q35. **Runs started in the terminal.** Their decisions can be taken in the terminal or in the app, and the first answer counts (AC-157, AC-158). The app passes its answer to the terminal process through a file in the run folder. That file can be created only once, so 2 answers cannot both be accepted.
- Q36. **Choosing the repo in the "New run" form.** The operator types or pastes the folder's path, and the preflight checks run as they type. Repos used before are listed (AC-47). A browser cannot hand a local folder path to the server.
- Q34. **Reaching the app from another device.** Not possible. The server listens on localhost only, with the token of NFR-12.
- Q37. **The command.** `relay ui`, which exists already (D70), with no arguments opens the home page (AC-42). Bare `relay` keeps its current help output.
- Q38. **Where a run started in the app lives.** Inside the `relay ui` server process, so stopping the server pauses every run the app drives (AC-43). Several runs can live in the same process (AC-113).
- Q39. **Plan editor scope.** As AC-54: title, description and deleting a task. The Planner makes every other change, from a request in words (AC-141). A task's ID is fixed, so links stay valid.
- Q40. **Notifications.** Browser notifications only, with no sound (AC-65).
- Q41. **New event types.** None for the views of US-23 to US-29, which can be worked out from the existing events. Opening a pull request adds 1 (Q42).
- Q44. **The target's own Git hooks.** They stay off for the engine's and the agents' commits, as in D39. The `pre-push` hook runs when Relay pushes for a pull request, because that push is the operator's action in the operator's repo (AC-159).
- Q45. **The spec helper's cost and role.** It is a 7th role under the `agents` key (Claude, sonnet by default), with no control in the form. Its cost is shown on the "New run" form, limited by the per-call cap and not counted in any run's cost (AC-95, AC-97).
- Q46. **Codex facts to check with real calls.** A short spike makes real Codex calls, saves the output as fixtures, and updates this spec and D41 before any Codex role is built. The owner has agreed to the spike, and it has not been run. Until then these facts are not known to hold, and no criterion depends on them (AC-109). Known from `codex exec --help` (codex-cli 0.163.0, checked 2026-12-20): it offers `--json`, `--output-schema`, `--sandbox read-only|workspace-write` and `--model`, and lists no turn cap or dollar cap. Its hook documentation says a `PreToolUse` hook that crashes or times out lets the tool run. To check: (a) which events `--json` emits for tool use and token counts, and whether it reports a dollar cost; (b) that the read-only sandbox stops a write by any route, including a shell redirect; (c) how effort is set and which values exist; (d) that a hook or the sandbox blocks `git push` and an edit outside the worktree, on macOS, Linux and Windows; (e) how to tell that the tool is signed in with a ChatGPT account and not an API key, and what the environment must hold; (f) whether Codex reads the target's `CLAUDE.md` or needs another file, for AC-32; (g) whether the result matches `--output-schema` reliably.
- Q47. **No target branch** (a detached HEAD at the start, or a branch that is gone). The run can start. A pull request is not offered and the page says why, and the copyable command remains (AC-160).
- Q48. **A pull request for a run that the terminal started.** It works on any run whose Gate 2 is approved and whose lock is free, whichever side started it (AC-120).
- Q49. **Which remote to push to.** The upstream remote of the target branch, else `origin`, else the operator chooses in the confirmation (AC-161). Only the run's integration branch is sent (AC-137).
- Q50. **The time limit of a Codex call.** 20 minutes, set in the config like the other limits (AC-108). The number is a guess until Q46 shows how long real calls take.
- Q54. **The views of a run.** Swimlanes only. The task board of spec 001 (AC-37) and the list of agents are removed, because a 2nd view of the same work is harder to read and can confuse people (AC-154).
- Q55. **Model and effort.** They are set in `relay.config.json` and have no controls in the app (AC-97, AC-100).
- Q56. **How tasks and requirements link.** Both ways: a requirement lists its tasks (AC-69) and a task lists its requirements in words (AC-167, AC-168). A requirement can still need several tasks, and a task can cover several requirements.
- Q57. **How Relay opens a pull request.** With the GitHub command-line tool, `gh`, and the operator's own sign-in to it. It is not a runtime dependency: without it every other part of a run works, and the page shows the merge command (AC-164).

**Open**
- None.

## 9. Order of work
This is the proposed order. Each step can be used on its own, and `docs/PLAN.md` is written after the owner approves this spec.
1. **Separate runs (US-33, AC-110 to AC-119).** First, because it changes where every run keeps its branches, worktrees and files, and every later step builds on it.
2. **The browser-run flow:** spec intake (US-30, AC-84 to AC-89), the Analyst's recommendations (AC-150 to AC-153), the plan editor additions (AC-81 to AC-83, AC-141 to AC-144) and the pull request (US-34, AC-120, AC-129, AC-131 to AC-140, AC-159 to AC-165, AC-169).
3. **The agent settings (US-32, AC-97 to AC-102 and AC-104).** The forms and the `agents` config key, with Claude only.
4. **Codex for read-only roles (US-32, AC-103 and AC-105 to AC-109):** Reviewer, Analyst and Planner. Needs the real calls of Q46 first.
5. **Codex for writing roles:** Builder, Tester and Integrator, after the proof of AC-105 holds for a writing role.
6. **The spec helper (US-31, AC-90 to AC-96), stretch.** Everything above works without it.
