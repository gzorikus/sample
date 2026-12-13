## When the harness map is built

**One file per harness and machine, before the first deploy on it:**
**study the harness, write the map, stop when it cannot be understood.**

The deploy reads `<workspace>/<tag>.md` and stops when it is absent
(`harness map: <tag>`); this prompt writes it. The tag names this
harness and machine together - lowercase, dash-joined - and is
deterministic: the machine is never named separately from the tag.
Read an existing file first and keep what still holds.

**Study the harness without assuming any product** (the framing is
product-neutral; the file names the harness it found):

- carrier description first: every carrier type the product
  understands, how and when each is loaded, described once in full.
  Workspace granularity is the minimum required - if the product does
  not provide it, stop and report to the user; prefer the most
  granular carriers; no separate backup carrier is described.
- the child contexts, in ladder order (visible first): visible
  hierarchy (tree nodes under the running context; each child is a
  full context that can spawn its own children and its result comes
  back to the running context - preferred); invisible hierarchy
  (throwaway workers, one errand each, not shown as tree nodes - fine
  when the product gives the needed delegation depth); plain root
  contexts of the same workspace (hierarchy shows in names - the full
  ancestor prefix); else, if no way to create contexts can be found,
  stop and ask the user - no silent rollback to a monolith (one agent
  doing everything).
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

**Write the file** at `<workspace>/<tag>.md`:

- the tag and the harness it names - the product, its version, the
  binary's path;
- the adapter record - each entry a template, a list of the program
  and its arguments, one string each:

    {"tag", "model", "settings", "cwd", "launch", "return", "progress",
     "set-model", "revive", "cancel", "wake"}

  launch, return and progress are required; the rest optional. The
  deploy runs each template as a program with its arguments, never as
  a line the command line parses, the working directory = the
  workspace root, after replacing {prompt}, {cwd}, {model},
  {settings}, {id} and {seconds} in each element. Write the contract
  of every template beside the record:
- launch {prompt} {cwd} {model} {settings}: starts one fresh context
  from the prompt file; the last line of its standard output is the
  context id; an empty id stops the deploy.
- return {id}: prints the context's final report, exit 0 when it
  finished; exit 2 while it runs.
- progress {id}: one line, the record state, output_bytes (a count);
  state is running | waiting-for-user | done | failed.
- set-model {id} {model}, revive {id}, cancel {id}: act on the
  context; exit 0 on success.
- wake {seconds}: sleeps; without it the deploy sleeps itself; every
  sleep goes through wake when it exists; the 15-second poll
  interval is the only sleep.
- every call: a 120-second timeout; a timeout, a non-zero exit
  (return's 2 while running is expected) or unparseable output stops
  the deploy, naming the template.
- the launch is the exact call that starts one fresh context from one
  prompt file (the prompt path, the context's working directory - the
  workspace -, the model and its settings); the return is how a
  child's final report is taken; the isolation is a new context of
  the same workspace, not the deploy;
- the tag table: the tag's publications, one row per machine where
  the publication exists; a machine of another kind has no row until
  an executor at runtime adds one;
- what the deploy needs to supervise: wake, model switch, revive,
  cancel.

**If the harness's mechanisms cannot be figured out**, stop at once
and report to the user - the file and the failure.

**Never write** the workspace map, the index or a deployment
directory: the deploy owns them.

## next
[`deploy`](<workspace - deploy.md>)
