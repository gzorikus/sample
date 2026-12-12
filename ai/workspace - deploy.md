# Task: deploy a workspace

## 1. Goal and context

A deploy is one execution of this algorithm: the run walks a chain of
prompt files and publishes what they produce into one registry - the
map. A run that fails and is retried in the same context is still the
same deploy - one deployment.

A conductor program drives the run. For each prompt file - a visitor -
it starts two helper agents in parallel: an executor, which does what
the prompt asks, and a checker, which writes an acceptance script from
the prompt's text alone. The conductor waits for both, reads their
reports, runs the accumulated acceptance scripts, and writes the
accepted result into the map. The chain unfolds through the visitors'
`## next` links and the prompt files the executor returns.

Words used below, each defined once:

- the run - one execution of this deploy, from its start to its final
  report.
- the visitor - one prompt file of the chain, or one the executor
  returns; the instruction of an installed harness carrier - it names
  the requests the carrier serves and has no scripts.
- the chain - this file's `## next` heading and the visitors after it:
  each visitor's next names the next, a visitor without next ends it.
- the executor - the helper context that executes the visitor's
  prompt (the tasks it sets).
- the checker - the helper context that writes an acceptance script
  from the visitor's text alone, in parallel with the executor; it
  never sees the executor's report.
- the conductor - the program that drives the run: it launches
  contexts, waits, parses reports, runs acceptance scripts and writes
  the map through the CLI. It decomposes many linked prompts into
  smaller parts; where contexts form a tree it sits at the middle
  level - attempt contexts get their own envelopes and keep laying out
  work as usual.
- the envelope - the instruction packet that launches one helper
  context for a trial.
- the trial - one attempt of a visit: one executor and one checker run
  in parallel and yield one acceptance script.
- the visit - all the work on one visitor, until its section is
  accepted.
- the verdict - the collective PASS or FAIL of the accumulated
  acceptance scripts.
- the remark - one line of feedback put into the next executor
  envelope; it consumes the trial.
- the log - one line in the conductor's log file; it consumes nothing.
- the map - deployment-map.html, the single source of truth and the
  center of workspace setup: everything published is derived from it
  and written into it - the path and the chosen way of publishing
  each artifact.
- the index - deployment-index.md, the map's table of contents,
  rebuilt by the CLI.
- the plan - plan.md, the list of visitors still to visit, one line
  each.
- the CLI - the command-line program deployment-map-update, the map's
  only writer.
- a request - one unit of work a visitor names; each request becomes a
  subsection of its visitor's section.
- the carrier - one way the harness loads instructions (a file type, a
  command, a plugin - whatever the product understands).
- the artifact - a published carrier, identified by its path in the
  map.
- the runtime agent - the top-level role at runtime, when the
  published artifacts serve user requests.
- a role - the part an agent plays (the executor and the checker are
  the deploy's two roles; the runtime agent is the runtime's top-level
  role).
- the model - the language model the harness runs (an LLM, large
  language model); matching two texts by meaning is its semantic
  match.

## 2. Inputs

What the run is given before it starts.

### 2.1 the workspace and the corpus

- the workspace: the run's working directory is the workspace root -
  not this file's folder, not a repository working tree; one or more
  repos' clones and their worktrees live INSIDE the root, never at it.
- the corpus: this file's folder is the corpus root - the visitor
  paths in the plan resolve against it; the corpus may be delivered
  from anywhere (a link too) and is NOT part of the workspace.

### 2.2 the harness and the context

- the harness - the agent product this run is executed by; it runs the
  model with tools.
- the context - one instance of the harness running the model; the
  unit agents run in.
- the run language - asked once at the start of the run, kept, and
  put into every envelope (4.1); children read it from the envelope.
- the tag - the name of this harness and machine together; it is
  deterministic; the machine is never named separately from the tag -
  it exists only inside the tag.

### 2.3 the map and the index

- the map lives at the workspace root (the names are the interface);
  deployment-map.html is one self-contained interactive HTML file: no
  external fonts, scripts or images.
- the map's state: state, last_reconciled, plan count, workspace root,
  child wait limit (the run's own limit on waiting for a child,
  recorded here when the run chooses it).
- one anchored section per visitor - a prompt file from the corpus or
  one returned dynamically by the executor; the executor names the
  section in its answer; the section's requests (one subsection each)
  always belong to that visitor. The section is the whole formed
  section in the visitor's compressed language; the map is the single
  source of truth.
- the section's requests are separate subsections (`### <request>`),
  anchors in their own right; each = the request's text + its contract
  in free form (no formal fields) + its script if present (always
  included when present).
- the section-level subsections: the checkers and the reusable
  scripts, carried by the executor's answer as explicit arrays (the
  requests, the checkers, the scripts) - nothing is parsed from prose;
  each reusable script = name + description (+ the implementation if
  present - LAZY, the runtime agent's, like the request's script); the
  name is the identity; a contract doc, if any, sits in its own body.
- the artifact table is a subsection of each visitor section (3.2).
- the index: deployment-index.md - the map's state first; then a link
  to the map file; then one line per section with its anchor and
  status; rebuilt by the CLI after every map change.

### 2.4 the CLI

- the CLI = deployment-map-update, the PREPARED deploy script, written
  once by this deploy and durable; it lives at the workspace root
  beside the map and the index, shared across deploys; conductors and
  harness artifacts reference it.
- commands are called at different times: write section, write
  artifact rows, add-carrier-by-tag for publication on the last step.
- the conductor reuses it on every changed section, the runtime agent
  for a request's subsection; it writes the request subsections, the
  section-level checkers/scripts and the artifact rows by heading, and
  rebuilds the index.
- it is the SINGLE WRITER with an optimistic lock: the first proposal
  is saved, the latecomer is answered "your implementation has been
  replaced"; the map and the index are written only under its write
  lock, which keeps two writers from interleaving.
- the commands the conductor calls, each printing to stdout:
  - read-tag --tag <tag> -> the adapter JSON object (2.5); exit 4 when
    the section is absent.
  - read-state -> one JSON object: {"state": "...", "last_reconciled":
    "...", "plan_count": <int>, "workspace": "...",
    "child_wait_limit": <int>}; called once at the start; its JSON
    feeds every envelope and the wait limit.
  - read-section --visitor <path> -> {"heading": "...", "content":
    "..."}; exit 4 when the visitor has no section yet.
  - write-section --visitor <path> --heading <heading> --file
    <section file> -> writes the section anchored to the visitor, in
    place or appended; rebuilds the index; exit 3 when another writer
    wrote first ("your implementation has been replaced").
  - write-artifact-rows --visitor <path> --file <rows JSON> -> appends
    the rows the section lacks; exit 3 as above.
  - clear-sections --tag <tag> --keep <file> -> removes every visitor
    section of this tag whose heading is not one line of the file;
    rebuilds the index.
- exit 0 is success; 4 and 3 are handled where named; any other
  non-zero exit stops the run (unavailable) naming the command and its
  message. An unparseable read-state or read-tag output stops it the
  same way.
- every call runs with cwd = the workspace root and a 600-second
  timeout; a timeout stops the run (unavailable) naming the command.

### 2.5 the tag root section and the adapter

- the tag root section is the map's record of this harness and
  machine, one per tag, separate from the visitor sections; it holds
  the adapter JSON object, printed by read-tag - each entry a template
  - a list of the command and its arguments (argv), one string each:

    {"tag", "model", "settings", "cwd", "launch", "return", "progress",
     "set-model", "revive", "cancel", "wake"}

- launch, return and progress are required; the rest optional. A
  template runs as a program with its arguments, never through a
  shell, cwd (the working directory) = the workspace root; before
  that, {prompt}, {cwd}, {model}, {settings}, {id} and {seconds} in
  each element are replaced by their values.
- launch {prompt} {cwd} {model} {settings}: starts one fresh context
  from the prompt file; the last line of its stdout is the context id;
  an empty id stops the run (unavailable).
- return {id}: prints the context's final report, exit 0 when it
  finished; exit 2 while it runs.
- progress {id}: one JSON line {"state": "...", "output_bytes":
  <int>}; state is running | waiting-for-user | done | failed.
- set-model {id} {model}, revive {id}, cancel {id}: act on the
  context; exit 0 on success.
- wake {seconds}: sleeps; without it the conductor sleeps itself;
  every sleep goes through wake when it exists; the 15-second poll
  interval is the only sleep.
- every call has a 120-second timeout; a timeout, a non-zero exit
  (return's 2 while running is expected) or unparseable output stops
  the run (unavailable) naming the template.
- the launch is the exact call that starts one fresh context from one
  prompt file (the prompt path, the context's cwd - this workspace -,
  the model and its settings); the return is how a child's final
  report is taken; the isolation is a new context of the same
  workspace, not this run - all outputs of the survey, stored in the
  tag root section.
- the tag table - a subsection of the tag root section: a table of the
  tag's publications, one row per machine where the publication
  exists; a machine with another OS has no row for its publication
  until an executor at runtime adds one.

### 2.6 the plan

- plan.md lives in the deployment directory: one line per visitor, in
  visit order, head first:

    <path> | <status> | <trials> | <model> | <mode>

- path = the visitor file's absolute path; status = pending |
  in-progress | done; trials = trials started for this visit, 0-3,
  never decreasing (while in-progress every started trial failed);
  model = a model id, or empty = the run's model from the adapter;
  mode = unscripted | scripted: <artifact path>.
- the next visit is the first line whose status is not done; a done
  line stays; the plan is empty when every line is done.
- the deploy seeds the plan: one line per link under this file's
  `## next`, in order. The conductor never invents the first line: no
  plan file stops the run (unavailable). An empty plan completes at
  once (the report, done).
- the plan is read whole and written whole (every line joined by LF,
  one LF at the end) to a temporary file replaced over it; lines the
  conductor does not change keep their text byte for byte. Reading and
  its edge cases: 5.1.
- the mode is carried, never acted on: executing a scripted request is
  the runtime agent's.

### 2.7 the deployment directory

- deployments/<UTC-timestamp>-<deploy-token>/ - one directory per
  deployment, ordered by name, kept forever; the token is minted by
  this deploy (a random 6-8 hex - hexadecimal digits); no harness or
  context id appears in any path. It holds the plan (2.6), the
  conductor script and the checker-scripts.
- the conductor script - written once by this deploy, named freely (no
  permanent name); the conductor's path is remembered in this run's
  context and it is launched from it.
- the checker-scripts - written per trial by the checker, never at
  step 3: a uniquely named acceptance script for that trial, its path
  durable in this directory.

### 2.8 availability

- an implementation is available on a machine when the publication its
  tag names exists there and the implementation passes a probe (it
  runs).
- no machine is identified anywhere: the tag and the probe are the
  only discriminators.
- at most one available; zero with a tag = not ready on this machine;
  more than one = STOP.

## 3. Outputs

What the run writes, and the exact shapes of what it writes and
parses.

### 3.1 the section in the map

- when a visit succeeds, its section is written into the map through
  the CLI (4.9): the whole formed section - the heading and the body -
  plus the request subsections, the section-level checkers/scripts and
  the artifact table rows.
- an accepted section is complete when: its section is in the map with
  its requests and its section-level subsections; no request has more
  than one available artifact (zero with a tag here = not ready on
  this machine - logged, not a stop; a corpus-file row is never an
  available artifact - it is a trial defect remark, not a stop; an
  unscripted request has no artifact rows); the requests and the
  checks converge; and every accumulated (hash-matched) check of the
  visit PASSes.
- a request's local scriptedness is exactly one available artifact;
  more than one = STOP: an invariant violation - halt and name the
  request and the extra artifacts.
- the publication: the preparation and installation of the artifacts
  into the harness - one act of the deploy, not the deploy itself; it
  works under one tag, the tag is a mandatory CLI parameter embedded
  in every artifact, and the real path to the published artifact is
  written via the CLI (2.8). When a changed section's artifacts are
  published, go through every running context in the workspace; each
  one that has access to a republished artifact is told to reread
  exactly that artifact if it has already used it. No context rereads
  the repository or the map on a redeploy; a context with access to
  none of the republished artifacts gets no notice.

### 3.2 the artifact table and the artifact rows

- the artifact table - a subsection of each visitor section - a table:
  PATH | CARRIER | OPTIONAL REQUEST (the carrier is the artifact type
  in the harness; empty request = one artifact for all the requests;
  then one row).
- the artifact rows are filled AFTER the map is composed, via the CLI,
  by the deploy prompt, after the survey (the deploy prompt chooses
  the artifacts' placement - scripts/ or the artifact's layout; the
  roles and the possible hierarchical workspaces are the roles'
  matter, 4.12).
- fill only missing rows: rows from a previous deploy and rows the
  executor returned are already in place. The conductor's row check
  stays (4.6).
- the CLI has commands to ADD THE CARRIERS BY TAG - the deploy's
  artifact prompt calls them BEFORE saving the published artifacts for
  a visitor section.
- the artifact is not a request subsection; the tag inside it and its
  published path are the publication's.
- the section-level scripts live in scripts/ (2.3, the workspace's
  scripts folder next to the map: every script NOT published within a
  harness artifact - the section-level reusable scripts; the names are
  unique across scripts/, a prefix by section/request keeps them
  apart); the run's own scripts - the conductor script and the
  checker-scripts - live in the deployment directory, never in
  scripts/.
- per-request implementations and subsections are the runtime agent's:
  a request lands in an artifact, the runtime agent executes it and,
  post factum, writes its script into the request's script subsection
  and its artifact's path into the section's artifact table; reuse -
  deploy and runtime - is purely linguistic, the LLM's semantic match,
  no declared dependency graph.
- the run control (also called map control in the notes on what is
  free, 6.6) is the runtime mechanism that executes a scripted
  request: it takes the request's entered parameters and launches the
  request's one available implementation - how it does that is free.

### 3.3 the plan state

- the plan line of the current visit is rewritten as the visit
  progresses: trials += 1 and in-progress when a trial starts (4.6),
  done when the visit succeeds (4.9); next links are appended (4.10);
  the file is rewritten whole (2.6).

### 3.4 the envelopes

- the envelope is the prompt that launches one child context for a
  trial. The executor's carries the visitor's text, the last accepted
  section, the map state, the language and the deploy name (the only
  place the executor's branch name is carried); on a retry the
  checker's remarks are added. The checker's carries the visitor's
  text, its hash and the check instructions.
- files: <deployment directory>/executor-<hash>-t<trial>.md and
  checker-<hash>-t<trial>.md, one pair per trial; both take the
  visit's model.
- the templates below are wrapped to this file's width: every logical
  line is one line in the written file. The envelope repeats nothing
  already guaranteed by existing artifacts; each carries its own
  role's report format, and the conductor parses a report by its
  envelope's format, never from prose.
- the executor may ask the user a question when the answer is in
  neither the repository nor the convention; the checker never asks.
  The survey finds the harness details; the deploy writes them into
  the envelope at runtime.

The executor envelope, exactly:

    # Executor envelope
    language: <language>
    deploy name: <deploy name>
    visitor: <path>
    model: <model>
    ## Visitor text
    <text>
    ## Previous accepted section
    <heading and content, or: none>
    ## Map state
    <the read-state JSON, one line>
    ## Checker remarks
    <one line per remark, or: none>
    ## Read limit
    Read only the files the visitor's tasks name. Never read the map,
    the other contexts or their artifacts.
    ## Task
    Execute the visitor's prompt. Its trailing ## next heading and links
    are stripped; never modify the visitor file.
    ## Report
    Return exactly one JSON object in the executor's report format,
    defined below. Nothing else.

The checker envelope, exactly:

    # Checker envelope
    language: <language>
    visitor: <path>
    model: <model>
    visitor hash: <hash>
    checker script: <deployment directory>/check-<hash>-t<trial>.py
    ## Visitor text
    <text>
    ## Read limit
    Read nothing else: no repository, no map, no executor report.
    ## Task
    Write the acceptance script at the checker script path from the
    visitor's text alone: Python 3.8+, standard library only, UTF-8; it
    receives the workspace root as argv[1] and the rendered section on
    stdin; it prints one line per entry - PASS | <imperative> | <detail>
    or FAIL | <imperative> | <detail> - and exits 0 only when every
    entry PASSes. Never run it. Never ask the user; the executor asks
    the questions the visitor commands.
    ## Report
    Return exactly one JSON object in the checker's report format,
    defined below. Nothing else.

### 3.5 the executor's report

- exactly one JSON object, every key mandatory, no other key:

  {"section_heading": "## ...", "action": "reuse" | "changed",
   "section": "the whole section content",
   "requests": [{"text": "...", "contract": "...", "script": "..."}],
   "checkers": [{"name": "...", "description": "..."}],
   "reusable_scripts": [{"name": "...", "description": "..."}],
   "artifact_rows": [{"path": "...", "carrier": "...",
    "request": "..."}], "extra_visitors": ["..."]}

- an empty string means absent; an empty list means none; every path
  is absolute (a relative one resolves against the workspace root).
- section is the body after the heading line; section_heading starts
  with "## " and is never repeated in section; the rendered section is
  section_heading, one LF, section; an empty section with action
  changed is a report defect.
- the conductor extracts it: strip the text; if it starts with a line
  of three backticks (a language tag may follow), drop that line and
  the final line when it starts the same way; json.loads; anything
  else is a report defect.

### 3.6 the checker's report

- exactly one JSON object, every key mandatory, no other key:

  {"checker_script": "<path>",
   "entries": [{"imperative": "...", "hash": "...",
    "assertions": ["..."]}], "answer": "pass" | "fail"}

- one trial = one checker-script under the visitor's hash: the checker
  returns a single check - a durable path in the deployment directory
  pointing at a uniquely named acceptance script for that trial - and
  its answer.
- checker_script resolves against the workspace root when relative;
  the conductor checks it is under the deployment directory, that its
  file name carries the visitor hash, that the file exists, and that
  every entry's hash equals the visitor hash; the checker never runs
  it. The answer is logged only: the verdict comes from the
  checker-scripts, never from it.
- the entries = the check's assertions - one per imperative of the
  visitor, each quoting it, carrying the visitor prompt hash and
  asserting over the rendered section and the workspace.
- the conductor parses the checker's report by the structure its
  envelope defines - the list of check entries and their shape - never
  from prose.

### 3.7 the log

- the log is <deployment directory>/conductor.log - appended UTF-8,
  one line: UTC timestamp, one space, message - never the report.
- messages: `not ready: <request text>`, `reuse: <visitor path>`; a
  divergence remark names the request text or the entry imperative it
  misses.

### 3.8 the report and the final message

- when the plan empties or the run stops:
  <deployment directory>/report.md, printed too:

    state: done | stopped
    stopping: <reason or ->
    visits done: <n>
    visits pending: <path, ...>
    failed trials:
    - <visitor> trial <n>: <remark>
    map: <path>
    index: <path>
    plan: <path>

- stopping is `-` when the plan emptied, else
  `<name>: <named subject>` - the stop reason's name from the four
  (4.11) and what it names; exit 0 when the plan emptied, 1 when
  stopped.
- visits done counts the done lines; visits pending lists the other
  paths, comma-separated, `-` when none; a plan that never read counts
  no visits (`visits done: 0`, `visits pending: -`).
- failed trials lists every failed trial of this deploy in order, one
  line each, after the `failed trials:` header, or one line `-` when
  none; several remarks of one trial are joined by "; ". The final
  report lists every failed trial with its remark: a report defect
  (the expected element or part that is missing), "hang" (a child
  that waited past the wait limit), or an invariant violation.
- on checker-disagreement the report adds, after the failed trials and
  before map, index and plan, one group per disagreeing imperative:
  imperative: <text> / verdict: <PASS|FAIL>, response:
  <the script's line>, script: <path> - one line per script. On
  invariant it adds: request: <text> / extra artifacts: <path, ...>.
- on a check failure, the answers of all the checkers and the paths of
  their checker-scripts.
- the final message to the user: when the plan empties or the run
  stops, one final message - the state, the visits done and pending,
  the stopping file, check or mechanism, and the paths of the map, the
  index and this deployment's plan.

## 4. Algorithm logic (step by step)

### 4.1 the run

Execute; do not summarize, explain or ask; a stop names the file, the
check or the mechanism that stopped it.

the run, in order:

1. Ask the user once for the run language; keep the answer and put it
   into every envelope. Children read it from the envelope.
2. Stay in the workspace root.
3. Run the survey (4.2).
4. Workspace: create the map (or draft back the existing one - keep
   its state and sections, never clobber), the index, the CLI. A
   redeploy keeps the live contexts and their work in flight (open
   pull requests, its child contexts, notes). The conductor starts a
   context for a role only when none is alive.
5. This deployment: create the deployment directory and this
   deployment's conductor script; the conductor ensures the tag's root
   section (creates it if absent - it belongs to the tag, not to this
   deploy).
6. Before the conductor starts: if the product keeps context-level
   durable memory that survives compression, save this run's tag
   section from the map into it without loss, using the product's
   built-in means; then launch the conductor in this run's context. It
   walks the plan; the chain unfolds via the visitors' `## next` links
   and the executor's returned prompt files. This run writes no
   per-request scripts. While it runs, this run supervises itself:
   wake by the cheapest means from the survey and check the spawned
   contexts; a script can help (statuses), never replace supervision.
   Spawned contexts work on this run's model: when it is spent or hung
   this run cannot work either; when it is fixed, on waking put this
   run's current configuration on the spawned contexts that hung or
   are falling - preferably all current ones - and revive them if
   possible without an extra round trip.
7. After the map is composed, fill the artifact rows via the CLI (the
   add-carrier-by-tag commands first).

### 4.2 the survey

- once, before the map. Study the harness without assuming any product
  (the framing is product-neutral; the tag root section names the
  harness it found):
  - carrier description first: every carrier type the product
    understands, how and when each is loaded, described once in full.
    Workspace granularity is the minimum required - if the product
    does not provide it, stop and report to the user; prefer the most
    granular carriers; no separate backup carrier is described.
  - the child contexts, in ladder order (visible first): visible
    hierarchy (tree nodes under the running context; each child is a
    full context that can spawn its own children and its result comes
    back to the running context - preferred); invisible hierarchy
    (throwaway workers, one errand each, not shown as tree nodes -
    fine when the product gives the needed delegation depth); plain
    root contexts of the same workspace (hierarchy shows in names -
    the full ancestor prefix); else, if no way to create contexts can
    be found, stop and ask the user - no silent rollback to a
    monolith (one agent doing everything).
  - for each kind: how it is spawned; how configuration (model,
    settings, role) is passed - not dropped but stated explicitly, the
    same as the spawning context's, taken from the run that launched
    the conductor at each start, not hardcoded, not left to implicit
    inheritance; how its result comes back; the limits on width and
    depth.
  - signs that a context is spent or hung; how to put another model on
    a context, preferably without an extra round trip; how to watch
    over spawned contexts; cheap sleep and wake; whether the product
    keeps context-level durable memory that survives compression.
- everything studied becomes the tag root section for this deploy's
  harness + machine (the tag): the launch, the return, the model with
  its settings, the context's cwd; the conductor ensures it in step 4
  - it is the tag's, shared by every deploy on it.
- if the harness's mechanisms cannot be figured out, stop at once and
  report to the user - the file and the failure.
- the clean-context bias is allowed: a fresh context of the same
  workspace may see the published artifact; optimality over purity - a
  contaminated section is caught by the fresh checker and redone.

### 4.3 the conductor program

- the conductor is a PROGRAM, not a context: the deploy writes its
  code once per deployment from this description, then runs it; the
  code executes every step below - nothing by hand, nothing left to a
  model's judgment.
- Python 3.8+ (its own interpreter, sys.executable), standard library
  only; every file read and written as UTF-8; every child process gets
  PYTHONIOENCODING=utf-8 and UTF-8 text on stdin.
- an unspecified name, message or detail: take the simplest consistent
  choice; it never changes a stated outcome.
- place: <workspace>/deployments/<deploy-name>/conductor.py, never in
  the repository. The deploy name is <UTC-timestamp>-<deploy-token>:
  the start as YYYYMMDDTHHMMSSZ and 6-8 random lowercase hex, minted
  once per deploy; no harness or context id in any path.
- invoked as: python conductor.py --workspace <workspace root>
  --corpus <corpus root> --deploy <deploy name> --language <language>
  --tag <tag>. All five are required; a missing one prints one line,
  `missing required argument: --<name>`, and exits 2. The language is
  the run's, from the run's prompt, never asked; the tag names this
  harness and machine, minted by the survey.

### 4.4 the conductor's inputs and reads

- the map: <workspace>/deployment-map.html - read and written ONLY
  through the CLI; the index, <workspace>/deployment-index.md, is the
  CLI's, never the conductor's.
- the CLI: python <workspace>/deployment-map-update.py, never called
  with --force: the map is never reinitialized.
- the deployment directory: <workspace>/deployments/<deploy-name>/ -
  holds the plan, the envelopes, the reports and the checker-scripts.
- the plan: <deployment directory>/plan.md.
- the tag root section: read by the CLI's read-tag command.
- the visitor file: the plan line's path; the plan stores absolute
  paths, and every relative link resolves against the folder of the
  file that carries it.
- it reads only: the plan; the current visitor file; checker-scripts
  under <workspace>/deployments/ whose file name carries the current
  visitor hash; its own deployment directory; the map and the index
  through the CLI alone.
- it never reads: the repository or its history (it runs no git),
  another visitor's file, another context's artifacts, the harness's
  documents, the map as a file.
- which checker-scripts to run is decided from file names alone (no
  file reads); running a chosen script is not a read for the choice;
  checker-scripts of past deployments stay in their deployment
  directories forever: <workspace>/deployments/*/check-<hash>-*.py.

### 4.5 the visitor hash

- one function computes the visitor's text and hash (a fingerprint, 64
  hex characters); every trial of every visit calls it:
  1. read the visitor file as UTF-8 text;
  2. cut the text at the last line whose stripped form is exactly
     `## next`: that line and everything after it are removed; no such
     line: keep the whole text;
  3. replace every CR LF pair and every CR by LF;
  4. strip trailing spaces, tabs and newlines from the end;
  5. the result is the text handed to the executor and the checker;
     encode it as UTF-8 and take SHA-256; the hash is 64 lowercase hex
     characters.
- the visitor file is never modified.

### 4.6 the visit and the trial

- the next visit is the first plan line whose status is not done
  (2.6).
- one trial = one attempt of a visit: the executor and the checker run
  in parallel; it yields one checker-script under the visitor's hash.
  A visit runs at most three trials, no override; a next line with
  three trials (in-progress or pending) stops the run (trial-limit); a
  done line may keep three. The loop:
  1. trials += 1; the plan line becomes in-progress with this count;
  2. write both envelopes; launch both contexts (executor first, then
     checker);
  3. wait for both (4.7);
  4. parse both reports by their own formats; a report defect -
     `<role> report defect: <the element>` - consumes the trial;
  5. check the artifact rows: a request is scripted when its script
     field is not empty; a corpus-file row (a path under the corpus
     root) is never an available artifact - a remark, not a stop; a
     row belongs to the request whose text equals its request field,
     and a row with an empty request belongs to every scripted
     request; per request count the rows whose path exists: more than
     one - STOP invariant, naming the first such request in plan order
     with its extra artifacts (its available artifacts after the first
     in row order); zero - log not ready, not a stop; a row on an
     unscripted request, or naming no request, is a remark;
  6. convergence: every request text matches at least one entry
     imperative and every entry matches at least one request text by
     match(); a miss is a divergence - a remark;
  7. with no defect and no divergence: run every accumulated
     hash-matched checker-script (4.8); all PASS - write the section
     (4.9), mark the visit done and append its next links (4.10).
- match(a, b): normalize both (Unicode NFKC, lowercase, whitespace
  runs to one space, strip) and answer true when a equals b or one
  contains the other.
- a remark is one line put into the next executor envelope and
  consumes the trial; a log is a line in the conductor's log only and
  consumes nothing. "Not ready" and "reuse" are logs; a report defect,
  a divergence, a checker-script defect, an unresolved FAIL, a hang
  and every row remark are remarks. The log's format and messages:
  3.7.
- a failed trial (a report defect, a divergence, an unresolved FAIL, a
  hang or any remark) consumes one trial; three failed trials stop the
  run (trial-limit). On a failed trial cancel every context of the
  trial still running when cancel exists; a non-zero cancel exit goes
  into the remark, never a stop.
- an extra visitor resolves against the corpus root and is appended as
  a plan line like a next path; a missing file stops the run when
  visited (unavailable).

### 4.7 the wait

- poll both contexts every 15 seconds, the first poll right after the
  launch; one poll asks progress for both. A context is finished when
  progress reports done or failed; its return is then called once and
  must exit 0 (exit 2 stops the run, unavailable: the adapter
  disagreed). Any other state is polled again.
- the wait limit is the map state's child_wait_limit in seconds;
  absent or 0: 1200. The conductor only reads it; the run writes it.
- progress: the progress state changed, or output_bytes grew.
  waiting-for-user is not hung: its time does not count into the
  limit. Token counters update only at the end of a step and are not a
  progress sign.
- no progress for the wait limit: the context is hung. Run set-model
  with the adapter's model if it exists, then revive if it exists;
  when either ran, wait one more limit. Still no progress, or neither
  exists: the trial fails with the remark hang; cancel the context
  when cancel exists; a non-zero cancel exit goes into the remark,
  never a stop. A hang is a remark on a failed trial; the retry starts
  from the plan line's trial count.
- launch gets {model} = the plan line's model or, when empty, the
  adapter's model; {settings} = the adapter's settings; {cwd} = the
  adapter's cwd.
- the conductor dictates no turn count - only the return's contract.

### 4.8 the verdict

- the conductor runs every accumulated hash-matched checker-script,
  sorted by path: python <script> <workspace root>, the rendered
  section on stdin, UTF-8, cwd = the workspace root, a 600-second
  timeout per script.
- it parses the script's non-blank lines; a line that does not parse,
  an exit code other than 0 or 1, a timeout, or no line at all is a
  trial defect naming the script. A line splits on " | " into at most
  three fields - verdict, imperative, detail; the detail keeps any
  further " | " and may be empty, the verdict and the imperative
  never. The exit code never changes the verdict: exit 1 with every
  line PASS is all PASS. No accumulated script at all is a trial
  defect: the verdict never passes vacuously.
- one script printing both PASS and FAIL for one imperative is a trial
  defect (the script contradicts itself), judged before disagreement.
- a request/entry mismatch (both derived from the visitor prompt) is a
  remark for the next trial: the checker's remark goes into the
  executor's next envelope; the visit is repeated, at most three
  trials unless the user says otherwise; it stops the run only by the
  trial limit.
- an agreed trial is checked by ALL accumulated hash-matched
  checker-scripts; disagreement - one normalized imperative with PASS
  in one script and FAIL in another - STOPS the run (checker-
  disagreement) with every verdict, response and script path in the
  report (the checker's model is unusable).
- any other FAIL without disagreement: the trial failed; the FAIL
  lines go into the next executor envelope. Different fail reasons
  across trials are normal; checks accumulate across trials. All PASS:
  the visit succeeds and the section is written (4.9).

### 4.9 the section write

- all PASS: python deployment-map-update.py write-artifact-rows
  --visitor <path> --file <rows JSON>, then write-section --visitor
  <path> --heading <heading> --file <section file>. The rows JSON is
  the executor's artifact_rows array as JSON with indent 2 and one
  trailing LF, saved as
  <deployment directory>/rows-<hash>-t<trial>.json; the section file
  holds the executor's section field, saved as
  <deployment directory>/section-<hash>-t<trial>.md.
- action reuse: log it, write nothing; the visit still ends by its
  checks.
- exit 3 from the CLI (a lock): re-read with read-section and repeat
  the write once; exit 4 there means no section yet - retry the same
  write. A second 3 stops the run (unavailable) naming the CLI.
- any other non-zero exit: stop the run (unavailable) naming the
  command and its message.
- checks of every trial are appended to the section - all trials: on a
  successful visit the section write gets paths to the checker-scripts
  of ALL its trials; each trial's checker-script lives forever in the
  deployment directory with the visitor prompt hash in its filename.

### 4.10 the next links

- under the visitor text's trailing `## next` heading every markdown
  link - [text](<target>) or [text](target) - is one next path: the
  text between the first "(" and the last ")", surrounding <> removed,
  resolved against the visitor file's folder.
- each is appended to the plan's tail in document order: pending | 0 |
  {blank} | unscripted - the model field blank (the run's model),
  never the word `empty`; an existing path is skipped.
- the executor's extra visitors are inserted at the plan's head in
  their given order, on a successful visit only, in the same step as
  its next links; an existing path is skipped: the first new entry
  becomes the next visit.

### 4.11 the stop

- exactly four conditions stop the run; each writes the final report
  and exits 1:
  1. trial-limit: three failed trials of one visit;
  2. checker-disagreement: two checker-scripts disagree on one
     imperative;
  3. invariant: more than one available artifact for one request;
  4. unavailable: a required input, template, call or write is missing
     or fails.
- the stopping line names: trial-limit - the visitor path;
  checker-disagreement - the imperative; invariant - <request>:
  <extra artifact paths>; unavailable - the file, the command or the
  mechanism:
  - the plan file absent: the plan path; a plan line:
    `<plan path> line <n>: <the line>` (a blank line: `blank line`);
  - read-tag exiting 4: `tag root section: <tag>`; a missing adapter
    template: `adapter template: <name>`; an adapter call:
    `adapter <name>: exited <code>` or `adapter <name>: timed out`;
  - progress output: `progress: unparseable output`; launch:
    `launch: empty context id`; return exiting 2:
    `return: the adapter disagreed`;
  - a CLI call: `<command>: <message>` or `<command>: timed out`; a
    second write lock: `<command>: <message>`.
- the survey's stops (the harness cannot be understood, no context
  mechanism) happen before the conductor starts; they are not
  conductor stops. After a stop the conductor repairs nothing and
  starts nothing; a new run is started by the user.

### 4.12 the roles and the runtime agent

- the role split - the number of runtime agents and their visibility -
  is the MODEL's call, not the map's: detect the need from the map
  (the repo docs' roles, the requests); no split or not seen - fine,
  stay monolithic. Contexts are spawned and arranged as the survey's
  child contexts (4.2).
- the runtime agent is always the top-level role - it stays so even in
  tree-shaped workspaces; the roles and requests below it are
  discovered from it and its requests.
- the role criterion: read a role as the nature of the knowledge a
  change carries - never a person, context or folder; roles and
  requests below the runtime agent are taken from that knowledge.
- a runtime turn reads only its own artifact and the workspace's
  scripts - never the whole map (it is huge; the token cost is
  forbidden); the cross-section reuse is the dynamic per-step semantic
  loading: the user's request picks an artifact, each step's own words
  match an intermediate artifact's contract, the loader (the harness's
  mechanism) loads it.

## 5. Edge cases

Every special case the algorithm handles, and exactly how.

### 5.1 the plan

- a trailing blank line is dropped - an empty plan is legal; any other
  blank line stops the run (unavailable) naming the line.
- a line splits on " | " into exactly five fields, each stripped; any
  other count stops the run (unavailable) naming the line.
- a status outside the three, or a trial count that is not an integer
  0-3, stops the run (unavailable) naming the line.
- a UTF-8 BOM (the byte order mark, an invisible prefix) at the plan's
  start is ignored when reading and never written.
- a next path already present is not appended again: the chain is a
  cycle and the plan must end. Two paths are the same when their
  os.path.normcase(os.path.abspath(...)) forms are equal.
- a done line keeps its trials (a `done | 3` line stays byte for
  byte); only lines the conductor changes are rewritten.
- a visitor file that cannot be read (missing) stops the run when
  visited, naming its path (unavailable); its plan line had already
  turned in-progress with trial 1.
- an empty plan completes at once (the report, done).

### 5.2 the adapter's failures

- the tag root section is absent (read-tag exits 4): stop
  `tag root section: <tag>`, no adapter call; a required adapter
  template is missing: stop `adapter template: <name>`, no call.
- an adapter call exits non-zero: stop `adapter <name>: exited <code>`
  (the code is named even when the output is also unparseable);
  progress output that cannot be parsed from a call that exited 0:
  stop `progress: unparseable output`; an adapter timeout (120
  seconds): stop `adapter <name>: timed out`; a launch printing an
  empty context id: stop `launch: empty context id`; a return exiting
  2 when the context finished: stop `return: the adapter disagreed`.
- no wake template: the conductor sleeps itself - one real 15-second
  sleep per poll interval; the adapter log has no wake call.

### 5.3 the checks

- a check replays ONLY while the current visitor prompt hash matches
  the one it carries; a mismatch means stale: ignored, not deleted;
  the checker writes fresh checks; the stale entries stay in their
  deployment directory as audit; within one visit (one hash) checks
  accumulate for regression safety; across deployments only
  hash-matched ones replay.
- a malformed script, a self-contradicting one, the exit code,
  disagreement and FAIL handling: 4.8.
- a remark consumes the trial; a log consumes nothing; several remarks
  of one trial are joined by "; " in the report.

### 5.4 the artifact rows

- a corpus-file row (a path under the corpus root, the visitor's
  prompt file included) is never an available artifact: a remark, not
  a stop.
- zero existing rows for a scripted request: log
  `not ready: <request text>`, not a stop.
- more than one existing row for one request: STOP invariant, naming
  the first such request in plan order with its extra artifacts (its
  available artifacts after the first in row order); the report adds
  `request: <text>` and `extra artifacts: <path, ...>`.
- a row on an unscripted request, or a row naming no request: a
  remark.
- action reuse: log `reuse: <visitor path>`, write nothing; the visit
  still ends by its checks.

### 5.5 the trial limit and a finished plan

- a next line with three trials (in-progress or pending) stops the run
  (trial-limit); a done line may keep three.
- three failed trials of one visit stop the run (trial-limit); the
  plan line stays in-progress with 3.
- when the plan empties, before the report: clear every section no
  visitor returned in this deploy - python deployment-map-update.py
  clear-sections --tag <tag> --keep <file>. The keep file is
  <deployment directory>/keep-sections.txt: the section_heading of
  every successful visit, reuse included, deduplicated, in success
  order, one per line; empty when no visit succeeded. The call runs
  also when the plan was empty from the start. Only this harness's
  sections are cleared; clear-sections failing stops the run
  (unavailable) - the report then says stopped.

## 6. Constraints (what NOT to do)

### 6.1 the read limit

The context is limited so it does not bloat; conductor scripts read
what they need - visitor files for hash, hash-matching
checker-scripts. The agent does NOT get blanket read-all.

- Read or list allowed:
  - in the workspace - only the files this run creates and names (the
    map, the index, the plan, the deployment directory, the
    checker-scripts) - NOT the published artifacts of other contexts;
  - in the corpus - only the current visitor's file;
  - in the harness - its documents and configuration only while the
    survey runs.
- The envelope says exactly what may be read and what may not; going
  past it is a trial defect.
- Every other file: no read, no list, no search, by any means.
- A file longer than about 150 lines: never read whole - search and
  slices only; a slice is a numbered line range taken by number.
- A file you need but this list omits stops the run and names itself.

### 6.2 the conductor never

- modifies a visitor file, writes the map directly, runs git, asks the
  user, reads a child's internals instead of its report, launches two
  visits at once, appends a path already in the plan, or continues
  after a stop.

### 6.3 the executor

The executor works in the repository in its own branch, one branch per
deployment; answers to questions put to the user land in the
repository, in the branch of the deployment; the branch name follows
the repository's own branch rules - see
[`write history`](<TBD-ROOTS - write history.md>). It is explicitly
instructed:

- evaluate reuse first; a compatible previous section is not
  rewritten;
- execute the requests the visitor names;
- write NO per-request scripts;
- never write a per-request implementation during the deploy;
- never delete an implementation or an artifact row;
- when an obvious reuse between requests exists, register a
  section-level script in scripts/ under a unique name and return its
  catalog entry (name + description; the implementation may be absent
  - the runtime agent's, lazy) - the only section-level scripts a run
  registers.

### 6.4 the checker

The checker's whole essence - every checker-script implements exactly
this:

- writes its check from the visitor's prompt alone, in parallel with
  the executor's execution; it never sees the executor's report;
- never runs its checker-script; never asks the user - the executor
  asks the questions the visitor commands;
- does not know answers in advance: it accounts for every answer to
  the questions the visitor commands and branches by them instead of
  assuming one; checking proceeds from the answer given and recorded
  in the repository, in the branch of the deployment;
- entries verify the section's language and outcome - that nothing is
  missed across all its requests - never the executor's method;
- the check is structured data: a list of entries, each quoting one
  imperative of the visitor, carrying the hash, and carrying
  assertions over the workspace: a path exists or is absent; a file's
  text contains, does not contain, equals or matches a regular
  expression; a command exits with an expected code, or its output
  contains a text;
- the checker-script prints, per entry, PASS or FAIL with the quoted
  imperative and, on FAIL, the failed assertion and the observed
  value; it exits 0 only when every entry PASSes;
- the checker-script carries the visitor prompt hash and receives the
  rendered section as a whole; its assertions run over that rendered
  section and the workspace;
- convergence: the visitor forms the requests; the checker enumerates
  the same requests in its checks; both derive them from the visitor's
  prompt; they must converge in the requests and in the language.

### 6.5 the deploy

- this run writes no per-request scripts; per-request implementations
  are the runtime agent's.
- never call the CLI with --force (4.4); never write the map or the
  index outside its write lock (2.4); never reread the repository or
  the map on a redeploy (3.1); a stop is final - nothing repaired,
  nothing started, a new run is started by the user (4.11).

### 6.6 what is free

- the language, structure, style and names of this deployment's
  scripts (the conductor, the checker-scripts) and of the CLI are
  yours;
- the exact JSON field names of the executor's and the checker's
  reports are yours to fix;
- how the children are started and waited for is the harness's
  mechanism;
- how a user request is matched to a section by its language is yours;
- how the run control (map control) launches a scripted query is yours
  - the launcher is one option, never a requirement.

## 7. Examples and tests (Definition of Done)

The fixed set: the runner builds each scenario's fixtures (its files
and stand-ins), runs the conductor and records one binary verdict
(pass or fail); unless a scenario states otherwise it expects exit 0
and the visit done in one trial.

A failing scenario is a defect of this description: fix it, generate
the conductor again and run the whole set again; at most two runs
after the first. The runner and its fixtures live outside the
repository; this file holds the set only.

The baseline, shared unless a scenario says otherwise:

- a workspace <ws>: the CLI stub (a stand-in for the CLI, the map kept
  as one JSON file; the stub writes deployment-map.html and
  deployment-index.md), the adapter stub, and the adapter object in
  the tag root section: model `stub-model`, settings `stub-settings`,
  cwd = <ws>, launch =
  `python adapter.py launch {prompt} {cwd} {model} {settings}`, return
  = `python adapter.py return {id}`, progress =
  `python adapter.py progress {id}`, wake =
  `python adapter.py wake {seconds}`;
- a corpus <corpus> with the visitor files;
- the deployment <ws>/deployments/<deploy>, its plan holding one line:
  `<v1> | pending | 0 |  | unscripted`;
- the child stubs: one scripted progress sequence and one report per
  context id; the wake stub sleeps a fraction of a second, so the
  15-second interval is not spent;
- the baseline visitor v1.md has no `## next`;
- the baseline answers are valid: one request `do the thing`, no
  artifact rows, one check entry `do the thing`, and the checker
  writes check-<hash>-t1.py printing `PASS | do the thing | ok`.

The scenarios, one record each:

- **G01** a missing argument: per case one of the five absent; exit 2,
  `missing required argument: --<name>`, no adapter call.
- **G02** the tag root section is absent: stop
  `unavailable: tag root section: tag-1`, no adapter call.
- **G03** a missing adapter template: no launch; stop
  `unavailable: adapter template: launch`, no adapter call.
- **G04** a failing adapter call: (a) progress exits 3; (b) progress
  prints `not json`; stop `unavailable: adapter progress: exited 3` /
  `unavailable: progress: unparseable output`.
- **G05** an adapter timeout: launch sleeps 200 seconds (this takes
  120 seconds); stop `unavailable: adapter launch: timed out`.
- **G06** no wake template: one real 15-second sleep; the adapter log
  has no wake call.
- **P01** no plan file: stop `unavailable: <plan path>`,
  `visits done: 0`, `visits pending: -`, no context launched.
- **P02** a bad plan line: per case one line - blank-then-baseline,
  four fields, unknown status, four trials, trials not an integer;
  each stops naming `<plan path> line 1: <the line>` (a blank line:
  `blank line`).
- **P03** a BOM and the plan rewrite: a UTF-8 BOM at the start;
  plan.md after: `<v1> | done | 1 |  | unscripted`.
- **P04** an empty plan: no visitor; report `state: done`,
  `stopping: -`, `visits done: 0`, `visits pending: -`,
  `failed trials:`, `-`; calls read-state, read-tag, clear-sections;
  keep-sections.txt empty.
- **P05** a done line keeps its trials:
  `<v1> | done | 3 |  | unscripted` then
  `<v2> | pending | 0 |  | unscripted`, answers serve v2; the first
  line unchanged byte for byte; the second
  `<v2> | done | 1 |  | unscripted`.
- **P06** three trials on the next line: stop `trial-limit: <v1>`,
  pending <v1>, no context launched.
- **P07** a missing visitor file: the plan points at <corpus>/nope.md;
  stop `unavailable: <corpus>/nope.md`; the line became
  `<corpus>/nope.md | in-progress | 1 |  | unscripted`; no context
  launched.
- **P08** fields are stripped: extra spaces around the separators; the
  written line `<v1> | done | 1 |  | unscripted`.
- **E01** the envelopes: a section for v1 (`## v1`, `old body`);
  executor-<hash>-t1.md is exactly the executor template filled
  (language en, deploy, visitor, model, text, `## v1` then `old body`,
  the state line, remarks `none`); checker-<hash>-t1.md exactly the
  checker template with hash and check-<hash>-t1.py.
- **E02** the visitor hash: v1.md is
  `"a\r\n## next\r\nb\r\n\r\nc\r\n## next\r\n[x](x.md)\r\n"`, x.md
  done; <hash> = SHA-256 of `"a\n## next\nb\n\nc"`; the visitor text
  in the envelope is exactly that (last `## next` cut, CR LF to LF,
  end stripped).
- **E03** the visit's model: the plan line's `my-model`, no section;
  both envelopes and the launch carry it; the previous accepted
  section is `none`.
- **E04** the map state line: child_wait_limit 7; the line after
  `## Map state` is JSON with child_wait_limit 7 and workspace <ws>.
- **W01** launch and poll order: launch executor then checker;
  progress of both; wake 15; progress again; no return before the
  first progress pair.
- **W02** return disagrees: the executor's return exits 2; stop
  `unavailable: return: the adapter disagreed`.
- **W03** a hang: child_wait_limit 1, cancel exists, both stay
  `running`, the second trial is valid; done in 2 trials; cancel for
  both; a failed line and the trial-2 remarks carry `hang`; the plan
  line `<v1> | done | 2 |  | unscripted`.
- **W04** a hang with set-model and revive: W03 plus both templates;
  set-model, revive, then cancel after one more limit; set-model
  carries the adapter's model; done in 2 trials.
- **W05** waiting-for-user: child_wait_limit 1; 40 polls of
  `waiting-for-user` do not count into it.
- **W06** output_bytes grows: child_wait_limit 1; 40 polls of growth
  are progress.
- **R01** an executor report defect: `{"action": "changed"}`, then a
  valid trial; done in 2 trials; the failed line and the trial-2
  remarks name section_heading.
- **R02** a fenced report: the valid report in triple-backtick json
  fences.
- **R03** checker report defects: per case (a) a script outside the
  deployment directory; (b) a 64-zero hash; (c) a script path that
  does not exist; (d) an extra key `note`; then a valid trial; done in
  2 trials; the remark names checker_script (a, c), hash (b), note
  (d).
- **A01** an invariant violation: two existing rows for one request
  (art-one.py, art-two.py); stop
  `invariant: do the thing: <ws>/art-two.py`; the report adds
  `request: do the thing`, `extra artifacts: <ws>/art-two.py`.
- **A02** a corpus-file row: a row whose path is a corpus file; a
  remark, not a stop; done in 2 trials; the trial-2 remarks are not
  `none`.
- **A03** no available artifact: a row whose path does not exist;
  conductor.log ends `not ready: do the thing`.
- **A04** rows that are remarks: per case a row on an unscripted
  request, or naming none; done in 2 trials; the trial-2 remarks are
  not `none`.
- **D01** a divergence: the request `alpha thing` against the entry
  `do the thing`; done in 2 trials; a failed line for trial 1; the
  trial-2 remarks name one of them.
- **V01** accumulated checker-scripts: a past deployment's script and
  the current one, recording argv, cwd and stdin; order `past` then
  `current` (sorted by path); argv[1] = cwd = <ws>; stdin `## v1` then
  `the section body`.
- **V02** a FAIL, then a pass: `FAIL | do the thing | missing`, exit
  1, then PASS; done in 2 trials; the report and the trial-2 remarks
  carry the FAIL line.
- **V03** checker disagreement: `FAIL | do the thing | bad` against
  `PASS | do the thing | ok`; stop
  `checker-disagreement: do the thing`; the report adds
  `imperative: do the thing` and per script
  `verdict: <v>, response: <line>, script: <path>`.
- **V04** no accumulated checker-script: accept-<hash>.py only; a
  defect; done in 2 trials; a failed line for trial 1.
- **V05** a self-contradicting script: PASS and FAIL for one
  imperative; a defect; done in 2 trials; a failed line for trial 1.
- **V06** a malformed script: per case `junk`, or a PASS line with
  exit 2; a defect; done in 2 trials; a failed line for trial 1.
- **V07** exit 1 with every PASS: still all PASS.
- **V08** a stale script: another visitor's hash; its marker file does
  not exist.
- **T01** three failed trials: invalid JSON each time; stop
  `trial-limit: <v1>`; three lines `- <v1> trial `; the plan line
  `<v1> | in-progress | 3 |  | unscripted`.
- **L01** the section write: rows-<hash>-t1.json `[]`,
  section-<hash>-t1.md `the section body`; calls read-state, read-tag,
  read-section, write-artifact-rows, write-section, clear-sections.
- **L02** a write lock: (a) write-section 3 then 0; (b) the same with
  read-section 4 on the re-read; the calls add read-section and a
  repeated write-section; in (b) the re-read exits 4 and the write is
  retried.
- **L03** a second write lock: 3 twice; stop starts
  `unavailable: write-section`.
- **L04** reuse: no section or rows written; conductor.log ends
  `reuse: <v1>`.
- **L05** the rows write fails: exit 5; stop starts
  `unavailable: write-artifact-rows`.
- **N01** next links: two links to v2, one to v3; the plan is
  `<v1> | done | 1`, `<v3> | done | 3`, `<v2> | done | 1`; v2 once;
  the model field empty, never `empty`.
- **N02** extra visitors: `x.md`, `y.md`; the plan is
  `<x> | done | 1`, `<y> | done | 1`, `<v1> | done | 1`, all
  unscripted.
- **N03** a missing extra visitor: `nope.md`; stop
  `unavailable: <corpus>/nope.md`; the plan starts
  `<corpus>/nope.md | in-progress | 1`, then `<v1> | done | 1`.
- **X01** the done report: exactly `state: done`, `stopping: -`,
  `visits done: 1`, `visits pending: -`, `failed trials:`, `-`,
  `map: <ws>/deployment-map.html`, `index: <ws>/deployment-index.md`,
  `plan: <deploy dir>/plan.md`; stdout the same.
- **X02** remarks joined: a divergence with two remarks; one failed
  line for trial 1, `; ` between them.
- **X03** the keep file: two visits, one heading `## same`;
  keep-sections.txt exactly `## same` and one LF; clear-sections with
  --tag tag-1 and that file.
- **X04** clear-sections fails: exit 5; report `state: stopped`; stop
  starts `unavailable: clear-sections`.
- **X05** the mode is carried: `scripted: C:\some\artifact.py` kept in
  the plan line.

## next

[`ask a project`](<TBD-ROOTS - ask a project.md>)
