# DEPLOY

A message naming only this file invokes this procedure: execute it;
never summarize, explain, or ask.

**WRITE THE CONDUCTOR AND THE INDEX.** Put two scripts beside the map:
the conductor and the index. The conductor's whole contract is the
block below; the index script reads the map and writes
`deploy-index.md`; open it with `state` | `draft` |
`last_reconciled` | `workspace`; then the digest and the entry lines.

**THE WORKSPACE.** The workspace is the project this file belongs
to: the repository or worktree that holds this file's folder, never
the context's home or the harness's data folder. The map, the two
scripts and the turn record live in the harness's data folder for this
context, never in the project, a clone or a worktree beside it.

**THE CONDUCTOR.** Run as a script in this prompt's context, never by
an agent's choice. One prompt a turn, and every turn the same:
strip its `NEXT:` line, write the rest to a work file beside the map,
and start two small contexts with the harness's own mechanism; both
run on this context's model and agent. A conductor that cannot start
them fails: stop the run and name why; the owner decides. The
executor gets that path and nothing else; it does the act and
reports. The checker gets the path of
[`check the entry`](<workspace - check the entry.md>) and the act's
path, then the report; it runs the acceptance and returns a verdict.
Wait for the executor, hand the checker its report, take the verdict.
On a pass, the writer writes the map: every writer takes the lease;
a changed hash means another run wrote: re-read, reapply, never
overwrite. The conductor reads `NEXT:` and starts the next turn; no
context ever sees it. A `NEXT:` line that names no file stops the run
and names itself. Before the turn, check every bound clone stands on
its trunk: detached or behind, check the trunk out by name; a clone
off its trunk stops the run and names the clone. The executor never
checks it.

**RESUME.** Keep one turn record beside the map: the prompt, the act's
path, the executor's context, the verdict, the state.
Write it before the two contexts start; a turn with no record does not
begin. An unfinished turn is finished, not repeated: read the
executor's outcome, run the checker, write the verdict; only then
take `NEXT:`.

**A FAILED CHECK.** Keep every checker. The checker writes its check
script under a random name beside the work file; the scripts of one
act accumulate, one per attempt. A failed verdict reopens the
same act, hands the executor the defect lines and starts a fresh
checker; on the retry every stored check replays on its stored input:
an answer that differs aborts the whole run and names the check; then
the whole suite runs on the new output. The conductor enumerates the
suite from the turn record; the prompt it hands names no checker
and no number. Three failed suites on one act stop the run and name
the act.

**THIS TURN'S WORK.** The numbered acts below are this deployment
turn's own: they write the conductor and the index, and land the
survey. They are not the conductor's contract, which is above. A
turn that ends without the two scripts and the drafted map has
failed; write them before any survey ends the turn.

1. Survey every source the harness offers, not the one it exposes: its
   documents and release notes; its configuration — rules, agents,
   commands, skills, plugins, servers, permissions, hooks; its tools
   and their help; its memory and project files; the runtime's report;
   the artefacts the product lists. Survey for one thing first: the
   carrier the harness loads into every context by itself; a name the
   survey gives is a candidate, prove it or replace it. Find how the
   harness starts a context; the conductor starts the two contexts
   that way.
2. Record one line per carrier: kind — rule file, skill, subagent,
   command, prompt template, hook, wrapper script, config entry,
   memory fact; path; trigger; lines a run reads to obey it; whether
   it can refuse a bad act. Name every source searched, and nothing
   found in it.
3. Rank by the trigger and the read: the carrier that fires closest to
   the rule's trigger and reads least is the cheapest. A carrier
   costing more than the reading it replaces is no candidate.
4. Land the answers in the map, entry `harness`: carriers, cost, the
   cheapest per kind, the date. No map: a named data file where
   the map would stand. A capability with no carrier: recorded absent.
5. Take a capability with a witness as read. Probe the rest when used;
   record found or absent.
6. Read a version in the map as the day it was taken. Probe again: a
   new tool, an upgraded output, a lost capability.
7. Fix a mechanism's path, name and carrier before writing it. A
   mechanism in a temporary folder is a defect; take the map's
   folder.
8. Let a mechanism written now reach no context now. A context outside
   the repository gets no injected rules.
9. Write the map's `draft:` queue: one `- <path>` line per selected
   path, ordered; set the map `state: draft`. Select: markdown at the
   workspace root, the documents beside the map, and every file the
   root markup links, one level deep.
10. Launch the implemented conductor: it reads this file's `NEXT:` and
    walks the chain from there.

NEXT: <TBD-ROOTS - ask a project.md>
