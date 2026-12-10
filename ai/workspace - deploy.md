# DEPLOY

## the run
Execute; do not summarize, explain or ask; a stop names the file, the  
check or the mechanism that stopped it.

This run is one execution of this deploy - the prompt and the whole  
e2e process under it; a run that fails and is retried in the same  
context is still the same deploy - one deployment.

the run, in order:
1. Ask the user once for the run language; keep the answer and put
   it into every envelope. Children read it from the envelope.
2. Stay in [the workspace](#the-workspace) root.
3. Run [the survey](#the-survey).
4. Workspace: create [the map](#the-map) (or draft back the existing  
   one - keep its state and sections, never clobber),  
   [the index](#the-index), [the CLI](#the-cli).
5. This deployment: create  
   [the deployment directory](#the-deployment-directory) and this  
   deployment's conductor script; [the conductor](#the-conductor)  
   ensures [the tag](#the-tag)'s root section (creates it if absent -  
   it belongs to [the tag](#the-tag), not to this deploy).
6. Launch [the conductor](#the-conductor) in this run's context; it  
   walks [the plan](#the-plan) - [the chain](#the-chain) unfolds  
   through the visitors' `## next` links and  
   [the executor](#the-executor)'s returned prompt files. This run  
   writes no per-request scripts.
7. After [the map](#the-map) is composed, fill  
   [the artifact rows](#the-artifact-rows) via the CLI  
   ([the add-carrier-by-tag commands](#the-add-carrier-by-tag-commands)
   first).

### the deployment directory
- deployments/<UTC-timestamp>-<deploy-token>/ - one directory per  
  deployment, ordered by name, kept forever; the token is minted by  
  this deploy (a random 6-8 hex); no harness or context id appears in  
  any path. It holds [the plan](#the-plan),  
  [the conductor script](#the-conductor-script) and  
  [the checker-scripts](#the-checker-scripts).

#### the plan
- plan.md - the durable plan: one line per visitor with its path,  
  status, trial count, its model (empty = this run's), and whether it  
  is unscripted (execute; the script is  
  [the runtime agent](#the-runtime-agent)'s) or scripted (an artifact  
  path); seeded with the first visit - the first visitor is whoever  
  `## next` of this file points to - only.

#### the conductor script
- written once by this deploy, named freely (no permanent name);  
  [the conductor](#the-conductor)'s path is remembered in this run's  
  context and it is launched from it.

#### the checker-scripts
- written per trial by [the checker](#the-checker), never at step 3: a  
  uniquely named acceptance script for that trial, its path durable in  
  this directory.

## the workspace
- Workspace root = [the run](#the-run)'s working directory; not this  
  file's folder, not a repository working tree - one or more repos'  
  clones and their worktrees live INSIDE the root, never at it.
- Corpus root = this file's folder; [the visitor](#the-visitor) paths  
  in [the plan](#the-plan) resolve against it; the corpus may be  
  delivered from anywhere (a link too) and is NOT part of the  
  workspace.

## the harness
- the harness = the agent product this run is executed by - it runs  
  the model with tools.

### the context
- the context = one instance of the harness running the model - the  
  unit agents run in.

- Read or list allowed (this limits [the context](#the-context) so it  
  does not bloat; conductor scripts read what they need - visitor  
  files for hash, hash-matching checker-scripts. The agent does NOT  
  get blanket read-all):
  - in [the workspace](#the-workspace) - only the files this run  
    creates and names below ([the map](#the-map),  
    [the index](#the-index), [the plan](#the-plan),  
    [the deployment directory](#the-deployment-directory),  
    [the checker-scripts](#the-checker-scripts)) - NOT the published  
    artifacts of other contexts;
  - in the corpus - only the current visitor's file;
  - in the harness - its documents and configuration only while  
    [the survey](#the-survey) runs.
- The envelope says exactly what may be read and what may not;  
    going past it is a trial defect.
- Every other file: no read, no list, no search, by any means.
- A file longer than about 150 lines: never read whole - search and  
  slices only; a slice is a numbered line range taken by number.
- A file you need but this list omits stops [the run](#the-run) and  
  names itself.

## the visitor
- a visitor is one prompt of [the chain](#the-chain) or one prompt  
  file [the executor](#the-executor) returns; it is the instruction of  
  an installed harness carrier - it names the requests the carrier  
  serves and has no scripts.

### the chain
- this file's [next](#next) heading and the visitors after it: the  
  first visitor is whoever this file's [next](#next) points to, each  
  visitor's [next](#next) names the next, a visitor without  
  [next](#next) ends the chain.

## the executor
- the executor, while executing [the visitor](#the-visitor)'s prompt  
  (the tasks [the visitor](#the-visitor) sets), reads only the files  
  those tasks name (their targets), never [the map](#the-map), the  
  other contexts or their artifacts.
- the executor is explicitly instructed:
  - evaluate reuse first; a compatible previous section is not  
    rewritten;
  - execute the requests [the visitor](#the-visitor) names;
  - write NO per-request scripts;
  - never write a per-request implementation during the deploy;
  - never delete an implementation or an artifact row;
  - when an obvious reuse between requests exists, register a  
    section-level script in scripts/ under a unique name and return  
    its catalog entry (name + description; the implementation may be  
    absent - [the runtime agent](#the-runtime-agent)'s, lazy) - the  
    only section-level scripts a run registers.
- the executor returns a JSON report with explicit arrays: the section  
  heading, the action marker (reuse or changed), the whole section  
  content in the compressed language, the requests (the text + the  
  contract + the script if present), the section-level checkers and  
  reusable scripts (name + description; the implementation lazy),  
  [the artifact rows](#the-artifact-rows) (path | carrier type |  
  optional request) and the extra visitors.
- [the executor](#the-executor)'s report format is set by its own  
  envelope: the conductor parses each executor's report by the format  
  its envelope defines, never from prose.
- the executor's extra visitors are inserted at the head of
  [the plan](#the-plan) - the next visit takes the head, the `## next`
  links are appended.
- the executor asks the user a question when the answer is not in the
  repository and not in the convention; the executor saves its answers
  in the repository.
- the executor works in the repository in its own branch, one branch
  per deployment; answers to questions put to the user land in the
  repository, in the branch of the deployment; the branch name follows
  the repository's own branch rules - see
  [`write history`](<TBD-ROOTS - write history.md>).

## the map
- the map lives at [the workspace](#the-workspace) root (the names are  
  the interface).
- deployment-map.html - one self-contained interactive HTML file, no  
  external fonts, scripts or images.
  - the map's state: state, last_reconciled, plan count, workspace  
    root, child wait limit (the run's own limit on waiting for a  
    child, recorded here when the run chooses it).
  - one anchored section per visitor - a prompt file, from the corpus  
    or returned dynamically by [the executor](#the-executor);  
    [the executor](#the-executor) names the section in its answer; the  
    section's requests (one subsection each) always belong to that  
    visitor.
  - the section is the whole formed section in  
    [the visitor](#the-visitor)'s compressed language (the map is the  
    SSOT).
  - the section's requests are separate subsections (### <request>),  
    anchors in their own right; each = the request's text + the  
    contract in free form in the body ([the visitor](#the-visitor)  
    writes it in arbitrary form if it considers it needed at all - no  
    separate formal fields) + the request's script if present (always  
    included when present).
  - see [the artifact table](#the-artifact-table) for the visitor  
    section's artifact subsection.
  - the section-level subsections: the checkers and the reusable  
    scripts; [the executor](#the-executor)'s answer carries them as  
    explicit arrays (the requests, the checkers,  
    [the scripts](#the-scripts)), so nothing is parsed from prose;  
    each reusable script = name + description (+ the implementation if  
    present - LAZY, [the runtime agent](#the-runtime-agent)'s, like  
    the request's script); the name is the identity; a contract doc,  
    if any, sits in its own body.

### the scripts
- scripts/ - [the workspace](#the-workspace) subfolder next to  
  [the map](#the-map): every script that is NOT published within a  
  harness artifact - the section-level reusable scripts; the names are  
  unique across scripts/ never conflicting (a prefix by  
  section/request keeps them apart).

## the index
- deployment-index.md - [the map](#the-map)'s state first; then a link  
  to [the map](#the-map) file; then one line per section with its  
  anchor and status; rebuilt by [the CLI](#the-cli) after every map  
  change.

## the CLI
- the CLI = deployment-map-update, the PREPARED deploy script, written  
  once by this deploy and durable. Commands are called at different  
  times: write section, write artifact rows,  
  [add-carrier-by-tag](#the-add-carrier-by-tag-commands) for  
  publication on the last step. It lives at  
  [the workspace](#the-workspace) root beside [the map](#the-map) and  
  [the index](#the-index), durable, shared across deploys. Conductors  
  and harness artifacts reference it. [the conductor](#the-conductor)  
  reuses it on every changed section and  
  [the runtime agent](#the-runtime-agent) reuses it for a request's  
  subsection; it writes the request subsections, the section-level  
  checkers/scripts and [the artifact rows](#the-artifact-rows) by  
  heading, and rebuilds [the index](#the-index); it is the SINGLE  
  WRITER with an optimistic lock: the first proposal is saved, the  
  latecomer is answered "your implementation has been replaced". A  
  write lock keeps two writers from interleaving; [the map](#the-map)  
  and [the index](#the-index) are written only under it.

## the conductor
- the conductor exists to decompose a large number of linked prompts
  into smaller parts; where contexts form a tree it sits at the middle
  level: attempt contexts get their own envelopes and keep laying out
  work as usual.
- the conductor (this deploy's, path remembered) processes

  [the plan](#the-plan) one visit at a time:
  - strip the trailing `## next` heading and its links for  
    [the executor](#the-executor): [the executor](#the-executor) gets  
    [the visitor](#the-visitor) text WITHOUT the trailing `## next`  
    heading and its links. [the visitor](#the-visitor) file is NEVER  
    modified. Link targets become next paths;
  - hand [the executor](#the-executor) [the visitor](#the-visitor)'s  
    text, the previous section matched by heading  
    ([the map](#the-map)'s current section, i.e. the LAST ACCEPTED  
    one; a failed trial writes nothing into the section, and on a  
    retry the same last accepted section is shown again, now with  
    [the checker](#the-checker)'s remarks) and [the map](#the-map)  
    state; [the executor](#the-executor)'s instructions are  
    [the executor](#the-executor)'s;
  - the conductor parses the arrays, never rewrites a section whose
    action is reuse - it only logs it - and checks every artifact row:
    a corpus-file row (visitor prompt or corpus file) is never an
    available artifact; it is a trial defect remark, not a stop; an
    available artifact is at most one (zero with a tag = not ready,
    logged, not a stop; more than one = STOP) and the path of every
    row present on this machine exists;
  - hand [the checker](#the-checker) the same visitor's text, in  
    parallel and from the prompt alone - one checker-script per trial  
    under [the visitor](#the-visitor)'s hash, returning the check (a  
    path) and its answer;
  - wait for both;
  - each child's report is parsed by the format its envelope defines;
    a report that is not in its own envelope's format is a trial
    defect: the conductor names exactly which expected element or
    part is missing; the defect consumes one trial but does not stop
    [the run](#the-run) by itself.
  - compare [the visitor](#the-visitor)'s formed requests with  
    [the checker](#the-checker)'s check entries - a divergence is a  
    defect for the next trial: [the checker](#the-checker)'s remark  
    goes into [the executor](#the-executor)'s next envelope (at most  
    three trials), it does not stop [the run](#the-run);
  - run every hash-matched accumulated checker-script of  
    [the visit](#the-visit) against the rendered section;
  - apply the checks' rules ([the checker](#the-checker));
  - when [the visit](#the-visit) succeeds (all accumulated checks  
    PASS), [the CLI](#the-cli) writes the section - a returned section  
    matches the existing one by heading and updates it in place, a new  
    heading appends;
  - marks [the visit](#the-visit) done and appends its `## next` links  
    to [the plan](#the-plan); next.
  - the conductor never waits for a child without a limit: it polls
    the child's progress regularly. Progress is any movement - answer
    growth or a state change; token counters update only at the end of
    a step and are not a progress sign. If no progress passes
    the run's wait limit the child is hung. The run picks its own
    wait limit and writes it in
    [the map](#the-map). The executor waiting for the user's answer is
    not hung, and the time spent waiting for the user's answer does not
    count into the wait limit. A hung child is a failed trial marked
    "hang"; its context is freed.
- [the plan](#the-plan)'s line carries [the visit](#the-visit)'s  
  model; the conductor dictates no turn count - only  
  [the return](#the-return)'s contract.
- when [the plan](#the-plan) empties, before  
  [the report](#the-report), the conductor clears every section no  
  visitor returned in this deploy - ONLY its own harness's sections,  
  never another harness's on a shared workspace.

### the visit
- one visit = one line of [the plan](#the-plan), processed - its  
  trials, its checks and the section write.

### the trial
- one trial = one attempt of a visit: [the executor](#the-executor)  
  and [the checker](#the-checker) run in parallel for it; it yields  
  one checker-script under [the visitor](#the-visitor)'s hash.
- every failed trial - a report defect, a divergence, an unresolved  
  FAIL, or a hung child marked "hang" - consumes one trial of the  
  visit; three failed trials stop  
  [the run](#the-run).

### the envelope
- [the envelope](#the-envelope) = the prompt that launches one child  
  context for a trial: [the executor](#the-executor)'s carries  
  [the visitor](#the-visitor)'s text, the last accepted section,  
   [the map](#the-map) state, the language answer and the
  deploy name the run minted for the deployment directory; the  
  executor's branch takes its name from it; on a  
  retry, [the checker](#the-checker)'s remarks are added.

  [the checker](#the-checker)'s carries [the visitor](#the-visitor)'s  
   prompt, the language answer and the check instructions.
- each role has its own envelope and each envelope itself carries  
  the report format of its role: [the executor](#the-executor)'s  
  report shape is defined by its envelope and  
  [the checker](#the-checker)'s by its own;  
  [the conductor](#the-conductor) parses each child's report by  
  the format its envelope defines, never from prose.
- [the executor](#the-executor)'s envelope may ask the user a question
  when the answer is not in the repository and not in the convention;
  [the checker](#the-checker) does not ask the user - it works by its
  prompt.
- [the checker](#the-checker)'s envelope forbids asking the user the
  questions [the visitor](#the-visitor) commands; only
  [the executor](#the-executor) asks them.
- [the survey](#the-survey) finds the harness details;  
  [the deploy](#the-run) writes them into  
  [the envelope](#the-envelope) dynamically, at runtime:  
  such details are welcome.

## the checker
- the checker: its whole essence (every checker-script implements  
  exactly this). the checker writes its check from  
  [the visitor](#the-visitor)'s prompt alone, in parallel with  
  [the executor](#the-executor)'s execution; it never sees  
  [the executor](#the-executor)'s report.
- one trial = one checker-script under [the visitor](#the-visitor)'s  
  prompt hash: the checker returns a single check - a durable path in  
  [the deployment directory](#the-deployment-directory) pointing at a  
  uniquely named acceptance script for that trial - and its answer.
- checks of every trial are appended to the section - all trials: on a  
  successful visit write the section gets paths to checker-scripts of  
  ALL its trials. Each trial's checker-script lives forever in the  
  deployment dir with the visitor prompt hash in its filename. The  
  conductor picks accumulated checks by name (no file reads),  
  including from past deploys. Each checker-script carries  
  [the visitor](#the-visitor) prompt hash.
- the check is structured data: a list of entries, each quoting one  
  imperative of [the visitor](#the-visitor), carrying the hash, and  
  carrying assertions over [the workspace](#the-workspace):
  - a path exists or is absent;
  - a file's text contains, does not contain, equals or matches a  
    regular expression;
  - a command exits with an expected code, or its output contains a  
    text.
- the checker-script prints, per entry, PASS or FAIL with the quoted  
  imperative and, on FAIL, the failed assertion and the observed  
  value; it exits 0 only when every entry PASSes.
- the checker-script carries [the visitor](#the-visitor) prompt hash  
  and receives the rendered section as a whole; its assertions run  
  over that rendered section and [the workspace](#the-workspace).
- the checker-script accounts for every answer to the questions
  [the visitor](#the-visitor) commands; checking proceeds from the
  answer given and recorded in the repository, in the branch of the
  deployment; it does not know answers in advance, so it branches by
  them instead of assuming one.
- convergence: [the visitor](#the-visitor) forms the requests; the  
  checker enumerates the same requests in its checks; both derive them  
  from [the visitor](#the-visitor)'s prompt; they must converge in the  
  requests and in the language.
- verdict order (explicit):
   1. Compare [the executor](#the-executor)'s reported requests  
      against [the checker](#the-checker)'s check entries (derived  
      from [the visitor](#the-visitor) prompt). Mismatch is a defect  
      for the next [trial](#the-trial): [the checker](#the-checker)'s  
      remark goes into [the executor](#the-executor)'s next envelope.  
      [The visit](#the-visit) is repeated with that remark, at most  
      three [trials](#the-trial) unless the user says otherwise. It  
      does not stop [the run](#the-run) by itself except by the  
      [trial](#the-trial) limit below.
   2. An agreed [trial](#the-trial) is checked by ALL accumulated  
      hash-matching checker-scripts for [the visit](#the-visit).
   3. If checker-scripts disagree on the same imperative (one PASS,  
      one FAIL) -> STOP [the run](#the-run) with a report: all  
      verdicts, all responses, and all checker-script paths. This  
      means [the checker](#the-checker) model is unusable.
   4. Any other FAIL (and no such disagreement case applies): new  
      [trial](#the-trial) with FAIL lines in  
      [the executor](#the-executor)'s envelope. Different fail reasons  
      across [trials](#the-trial) are normal;  
      [the executor](#the-executor) gets a chance to fix;  
      [the conductor](#the-conductor) waits for next verdicts. Checks  
      accumulate across [trials](#the-trial).
   5. All PASS -> write the section via [the CLI](#the-cli).
- three failed [trials](#the-trial) end [the run](#the-run) with the  
  final report: three failed visit trials mean STOP. After STOP  
  [the run](#the-run) does not repair its own scripts and does not  
  continue; a new run is started only by the user, manually.
- version: a check replays ONLY while the current visitor prompt hash  
  matches the one it carries; a mismatch means stale: ignored, not  
  deleted; the checker writes fresh checks; the stale entries stay in  
  their deployment directory as audit; within one visit (one hash)  
  checks accumulate for regression safety; across deployments only  
  hash-matched ones replay.
- the entries verify the section's language and outcome - that nothing  
  is missed across all its requests - never  
  [the executor](#the-executor)'s method.
- a request's local scriptedness is exactly one available artifact; a  
  corpus-file row (including the visitor's prompt file) is never an  
  available artifact - it is a trial defect remark, not a stop; zero  
  with a tag = not ready on this machine; more than one = STOP: an  
  invariant violation - halt and name the request and the extra  
  artifacts.
- an accepted section is complete when:
  - its section is in [the map](#the-map) with its requests and its  
    section-level subsections;
  - no request has more than one available artifact (zero with a tag  
    here = not ready on this machine - logged, not a stop; a corpus-  
    file row is never an available artifact - it is a trial defect  
    remark, not a stop; an unscripted request has no artifact rows);
  - the requests and the checks converge;
  - every accumulated (hash-matched) check of [the visit](#the-visit)  
    PASSes.
- [the checker](#the-checker)'s report format is set by its own  
  envelope: the conductor parses the checker's report by the structure  
   its envelope defines - the list of check entries and their shape -
  never from prose.

### the entries
- [the entries](#the-entries) = the check's assertions - one per  
  imperative of [the visitor](#the-visitor), each quoting it, carrying  
  [the visitor](#the-visitor) prompt hash and asserting over the  
  rendered section and [the workspace](#the-workspace).

## the survey
- once, before the map. Study the harness without assuming any product  
  (the framing is product-neutral;  
  [the tag root section](#the-tag-root-section) names the harness it  
  found):
  - [the launch](#the-launch): the exact call that starts one fresh  
    context from one prompt file - the prompt path, the context's cwd  
    (this workspace), the model and its settings;
  - [the return](#the-return): how that context's final report is  
    taken;
  - [the isolation](#the-isolation): a new context of the same  
    workspace, not this run.
- everything studied becomes  
  [the tag root section](#the-tag-root-section) for this deploy's  
  harness + machine ([the tag](#the-tag)): [the launch](#the-launch),  
  [the return](#the-return), the model with its settings, the  
  context's cwd; [the conductor](#the-conductor) ensures it in step 4 -
  it is [the tag](#the-tag)'s, shared by every deploy on it.
- if the harness's mechanisms cannot be figured out, stop at once and  
  report to the user - the file and the failure.
- the clean-context bias is allowed: a fresh context of the same  
  workspace may see the published artifact; optimality over purity - a  
  contaminated section is caught by the fresh checker and redone.

## the tag
- [the map](#the-map)'s tag root sections: one per tag, separate from  
  [the visitor](#the-visitor) sections; they are  
  [the survey](#the-survey)'s RESULT - the mechanisms of starting the  
  child CLEAN CONTEXTS of the SAME workspace  
  ([the launch](#the-launch), [the return](#the-return), the model  
  with its settings, the cwd); [the conductor](#the-conductor) ensures  
  its own tag (its settings, the cwd) on every deploy - the section is  
  the tag's, not the deploy's. A tag is deterministic. A tag means the  
  harness and the machine together; the machine is never named  
  separately from the tag; it exists only inside the tag.

### the tag root section
- [the tag root section](#the-tag-root-section)  
  ([the survey](#the-survey)'s result) holds [the tag](#the-tag)'s own  
  place - shared by every deploy on [the tag](#the-tag).

### the tag table
- the tag table is a subsection of  
  [the tag root section](#the-tag-root-section) - a table of  
  [the tag](#the-tag)'s publications, one row per machine where  
  [the publication](#the-publication) exists; a machine with another  
  OS has no row for its publication until an executor at runtime adds  
  one.

### the launch
- the launch = the exact call that starts one fresh context from one  
  prompt file - the prompt path, the context's cwd (this workspace),  
  the model and its settings; an output of [the survey](#the-survey),  
  stored in [the tag root section](#the-tag-root-section).
- The run does not choose the model for a child context itself; if  
  the harness has its own rules for choosing a model for child  
  contexts, the run takes the launch as the harness tells it.
- Example of starting a child and waiting for it: launch one fresh  
  context from the prompt file at this run's cwd; poll the child's  
  progress - any answer growth or state change is progress; token  
  counters update only at the end of a step and are not progress;  
  if no progress passes the run's wait limit the child is hung.

### the return
- the return = how a child context's final report is taken; an output  
  of [the survey](#the-survey), stored in  
  [the tag root section](#the-tag-root-section).

### the isolation
- the isolation = a new context of the same workspace, not this run;  
  an output of [the survey](#the-survey), stored in  
  [the tag root section](#the-tag-root-section).

## the artifacts
- the artifact is not a request subsection; [the tag](#the-tag) inside  
  it and its published path are [the publication](#the-publication)'s.
- the section-level scripts live in scripts/ ([the map](#the-map));  
  [the run](#the-run)'s own scripts -  
  [the conductor script](#the-conductor-script) and  
  [the checker-scripts](#the-checker-scripts) - live in  
  [the deployment directory](#the-deployment-directory), never in  
  scripts/.
- per-request implementations and subsections are  
  [the runtime agent](#the-runtime-agent)'s: a request lands in an  
  artifact, [the runtime agent](#the-runtime-agent) executes it and,  
  post factum, writes its script into the request's script subsection  
  and its artifact's path into the section's artifact table; reuse -  
  deploy and runtime - is purely linguistic, the LLM's semantic match,  
  no declared dependency graph.
- a request's scriptedness is at least one artifact path under a tag;  
  its local scriptedness is exactly one available artifact; zero with  
  a tag = not ready; more than one = STOP.

### the run control
- the run control (also called map control in the [freedom](#freedom)  
  notes) is the runtime mechanism that executes a scripted request: it  
  takes the request's entered parameters and launches the request's  
  one available implementation - how it does that is free.

### the artifact table
- a subsection of each visitor section - a table: PATH | CARRIER (the  
  artifact type in the harness) | OPTIONAL REQUEST (empty = one  
  artifact for all the requests; then one row).

### the artifact rows
- the artifact rows (the CARRIER is the table's second column - the  
  artifact type in the harness) are filled AFTER [the map](#the-map)  
  is composed, via the CLI, by the deploy prompt, after  
  [the survey](#the-survey) (the deploy prompt chooses  
  [the artifacts](#the-artifacts)' placement -  
  [the scripts](#the-scripts)/ or the artifact's layout;  
  [the roles](#the-roles) and the possible hierarchical workspaces are  
  [the roles](#the-roles) section's). Fill only missing rows: rows  
  from previous deploy and rows [the executor](#the-executor) returned  
  are already in place. [the conductor](#the-conductor) row check  
  stays.

### the add-carrier-by-tag commands
- the CLI has commands to ADD THE CARRIERS BY TAG - the deploy's  
  artifact prompt calls them BEFORE saving the published artifacts for  
  a visitor section.

## the publication
- the publication = the preparation and installation of  
  [the artifacts](#the-artifacts) into the harness - one act of the  
  deploy, not the deploy itself: the deploy is this prompt and the  
  whole e2e process under it; the publication works under one tag  
  (harness + machine), [the tag](#the-tag) is a mandatory CLI  
  parameter embedded in every artifact, and the real path to the  
  published artifact is written via the CLI. See  
  [availability](#availability).

## availability
- an implementation is available on a machine when  
  [the publication](#the-publication) its tag names exists there and  
  the implementation passes a probe (it runs).
- no machine is identified anywhere: [the tag](#the-tag) and the probe  
  are the only discriminators.
- a machine with another OS has no row for its publication in  
  [the tag table](#the-tag-table) - until an executor at runtime adds  
  one.
- at most one available; zero with a tag = not ready on this machine;  
  more than one = STOP.

## the roles
- the role split - the number of runtime agents and their visibility -  
  is the MODEL's call, not [the map](#the-map)'s: detect the need from  
  [the map](#the-map) (the repo docs' roles, the requests); no split  
  or not seen - fine, stay monolithic.
- if needed, try in order:
  - the harness's BUILT-IN agent composition (composing agents inside  
    a project - rare);
  - else emulate: create sub-workspaces physically as subfolders of  
    the main workspace (the harness shows them as equal), keep a  
    strict hierarchical naming with the full ancestor prefix inside  
    the script, create them automatically via the harness's  
    mechanisms; if those cannot be found - warn the user and fall back  
    to one mega-workspace;
  - else the monolith (the mega-workspace IS the monolith).

### the runtime agent
- the runtime agent is always the top-level role - it stays so even  
  when the work is not a monolith but tree-shaped workspaces;  
  [the roles](#the-roles) and requests below it are discovered from it  
  and its requests.
- the role criterion: read a role as the nature of the knowledge a
   change carries - never a person, context or folder; where a role
  exists, the runtime agent is the top-level role; roles and requests
  below it are taken from the knowledge the role carries - not from a
   person or a context.
- a runtime turn reads only its own artifact and  
  [the workspace](#the-workspace)'s scripts - never the whole map (it  
  is huge; the token cost is forbidden); the cross-section reuse is  
  the dynamic per-step semantic loading: the user's request picks an  
  artifact, each step's own words match an intermediate artifact's  
  contract, the loader (the harness's mechanism) loads it.

## freedom
- the language, structure, style and names of this deployment's  
  scripts ([the conductor](#the-conductor),  
  [the checker-scripts](#the-checker-scripts)) and of  
  [the CLI](#the-cli) are yours;
- the exact JSON field names of [the executor](#the-executor)'s and  
  [the checker](#the-checker)'s reports are yours to fix;
- how the children are started and waited for is  
  [the harness](#the-harness)'s mechanism;
- how a user request is matched to a section by its language is yours;
- how [the run control](#the-run-control) (map control) launches a  
  scripted query is yours - the launcher is one option, never a  
  requirement.

## the report
- when [the plan](#the-plan) empties or [the run](#the-run) stops, one  
  final message: the state, the visits done and pending, the stopping  
  file, check or mechanism, and the paths of [the map](#the-map),  
  [the index](#the-index) and this deployment's plan.
- the final report is written when [the run](#the-run) stops and lists  
  every failed trial with its remark: a report defect (the expected  
  element or part that is missing), "hang" (a child that waited past  
  the wait limit), or an invariant violation.
- on a check failure, the answers of all the checkers and the paths of  
  their checker-scripts.

## next
[`ask a project`](<TBD-ROOTS - ask a project.md>)
