# contributing to kiro-cli-notes

this file is for every contributor, human or agent. agents follow it without asking: the rules below already answer
the questions about branches, commits, pushes, pull requests and landing. a change is not done until it is merged
or the blocked report (see "blocked report" below) is written

## the loop

1. restate the goal and the check that proves it in two lines
2. branch in this checkout: `git switch -c agent/<yyyymmdd>-<slug>` (people may use any prefix). a separate
   worktree only when this checkout holds uncommitted work you did not make, placed next to this checkout as
   `../kiro-cli-notes-wt-<branch>`
3. make the smallest change that passes the check
4. run the checks the task names and any check the commands section below lists. a failed hook or check means fix and run again
5. commit, one commit per unit of work, conventional prefix (`feat`, `fix`, `docs`, `chore`, `test`, `refactor`),
   body says why
6. push and open the pull request in the same session: `git push -u origin <branch>`, then `gh pr create`. the
   body lists what changed, how it was verified (command and exit code) and what was not done
7. review: a reviewer other than the writer reads the diff and runs the check. a failed review gets one correction
   pass
8. land it: once the review passes and the checks are green, merge the pull request, delete the branch and pull the
   default branch. when this repo's README or AGENTS.md requires a human approval first, do not merge until that
   approval is given: request it in the pull request and record the open approval in `STATUS.md`. a merge is undone
   with a revert pull request, never with a force push
9. update `STATUS.md` (create it if missing): what landed, what is live, what is owed

## rules that stop half-finished work

| rule                                | detail                                                                                                                                                                                                  |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| no temp directories                 | never `/tmp`, `~/tmp`, `mktemp` or `tempfile` for work. scratch goes in `.scratch/` in this checkout (gitignored), evidence that should be kept goes in the repo. work in a temp directory is lost work |
| push the same session               | a commit that is not pushed does not exist for anyone else. never end a session with local-only commits                                                                                                 |
| a pushed branch gets a pull request | open it in the same session, even when the work is partial: mark it draft and say what is missing                                                                                                       |
| land what passes                    | a reviewed, passing pull request is merged in the same session, unless step 8 holds it for a required approval                                                                                          |
| never skip the hooks                | no `--no-verify`. a hook failure is a bug to fix, in the change or in the hook                                                                                                                          |
| no destructive git                  | no force push, history rewrite, `reset --hard`, `clean -f` or `branch -D`. take the non-destructive path                                                                                                |
| clean up what you replaced          | delete branches, files, images and cloud resources you created and replaced, the same session, and list them in `STATUS.md`                                                                             |
| leave other work alone              | uncommitted changes or branches you did not make are not yours to edit, move or delete                                                                                                                  |
| done needs evidence                 | a claim of done names the command and its exit code, or the file and line. an unchecked claim is not done                                                                                               |
| blocked, not stopped                | when a step fails twice the same way, change the approach. on the third failure write the blocked report (below). that report is the only acceptable way to stop short                                  |
| secrets stay out                    | no keys, tokens or passwords in files, commits, logs or command lines. keep secrets in the secret store the task names; the commands section names it only if a repo file does                          |

## blocked report

when a step has failed three times, stop that step and write the report in two places: the pull request (open it as
a draft if it is not open yet) and a `blocked` row in `STATUS.md`. the report has four lines:

- step: what you were doing
- command: the one failing command, exactly as run
- output: its last lines and exit code
- tried: the approaches that failed, one line each

then push. the next person or agent starts from that report

## problems you find along the way

a problem you find along the way (a stale worktree, a wrong default, a broken link, a missing note) is yours to
handle, not the reader's. never end with a list of chores for someone else. for each one:

- you made it (a branch, worktree or file you created): clean it up and list it in `STATUS.md`
- it is in the files this change already touches and the fix is reversible: fix it in this change
- anything else, including work someone else made: open an issue in the repo that owns it, leave the work as it
  is, and link the issue in `STATUS.md`

a "not done" list in a pull request or a report names only parts of the task, each with its issue or its blocked
report

## code of conduct

the same in every repo, for people and agents:

- critique the work, not the person. be direct and plain
- own the result: report what failed, what you did about it and what is left, without blame
- no harassment, insults or personal attacks, in any channel
- respect other people's work: follow "leave other work alone" above
- report a conduct problem by opening an issue in this repo addressed to the repository owner

## commands for this repo

- ci step, it may write files, read it before you run it locally: `[ -f knowledge-base/static-site/knowledge.json ] || { echo 'missing knowledge.json'; exit 1; }` (.woodpecker/deploy-pages.yml:19)
- ci step, it may write files, read it before you run it locally: `jq empty knowledge-base/static-site/knowledge.json || { echo 'invalid json'; exit 1; }` (.woodpecker/deploy-pages.yml:20)
- ci step, it may write files, read it before you run it locally: `chunk_count=$(jq '.metadata.totalChunks' knowledge-base/static-site/knowledge.json)` (.woodpecker/deploy-pages.yml:21)
- ci step, it may write files, read it before you run it locally: `[ \"$chunk_count\" -ge 10 ] || { echo \"chunk count too low: $chunk_count\"; exit 1; }` (.woodpecker/deploy-pages.yml:23)
- ci step, it may write files, read it before you run it locally: `markdownlint-cli2 "**/*.md" "#node_modules"` (.woodpecker/deploy-pages.yml:28)
- ci step, it may write files, read it before you run it locally: `[ -f knowledge-base/static-site/knowledge.json ] || { echo 'missing knowledge.json'; exit 1; }` (.woodpecker/health-check.yml:15)
- ci step, it may write files, read it before you run it locally: `jq empty knowledge-base/static-site/knowledge.json || { echo 'invalid json'; exit 1; }` (.woodpecker/health-check.yml:16)
- ci step, it may write files, read it before you run it locally: `chunk_count=$(jq '.metadata.totalChunks' knowledge-base/static-site/knowledge.json)` (.woodpecker/health-check.yml:17)
- ci step, it may write files, read it before you run it locally: `export_date=$(jq -r '.metadata.exportDate' knowledge-base/static-site/knowledge.json)` (.woodpecker/health-check.yml:19)
- ci step, it may write files, read it before you run it locally: `[ -f "$file" ] || { echo "missing $file"; exit 1; }` (.woodpecker/health-check.yml:30)
- ci step, it may write files, read it before you run it locally: `[ -f knowledge-base/static-site/knowledge.json ] || { echo 'missing knowledge.json — run export-knowledge.js locally and commit'; exit 1; }` (.woodpecker/update-knowledge-base.yml:22)
- ci step, it may write files, read it before you run it locally: `jq empty knowledge-base/static-site/knowledge.json || { echo 'invalid json in knowledge.json'; exit 1; }` (.woodpecker/update-knowledge-base.yml:23)
- ci step, it may write files, read it before you run it locally: `export_date=$(jq -r '.metadata.exportDate' knowledge-base/static-site/knowledge.json)` (.woodpecker/update-knowledge-base.yml:24)
- ci step, it may write files, read it before you run it locally: `chunk_count=$(jq '.metadata.totalChunks' knowledge-base/static-site/knowledge.json)` (.woodpecker/update-knowledge-base.yml:25)
- ci step, it may write files, read it before you run it locally: `[ \"$chunk_count\" -ge 10 ] || { echo \"chunk count too low: $chunk_count\"; exit 1; }` (.woodpecker/update-knowledge-base.yml:27)
- setup or build, documented in the README: `scripts/               -- setup and maintenance` (README.md:39)
- runs a script this repo does not hold, documented in the README; read that script before you run it: `./scripts/setup-knowledge-base.sh` (README.md:48)
- runs a script this repo does not hold, documented in the README; read that script before you run it: `./scripts/setup.sh` (README.md:53)
- in `knowledge-base/mcp-server/`, setup or build, documented in the README: `npm install && npm run build` (README.md:61)
- setup or build, documented in the README: `npm install && node export-knowledge.js` (README.md:68)
- runs a script this repo does not hold, documented in the README; read that script before you run it: `./start-server.sh` (README.md:74)
- in `agent-reorganization/`, test: `npm test` (agent-reorganization/package.json:5)
- in `agent-reorganization/`, in `agent-reorganization/`, runs a script this repo does not hold, documented in its README; read that script before you run it: `./setup-agent-reorganization.sh` (agent-reorganization/README.md:16)
- in `knowledge-base/export-pipeline/`, test: `npm test` (knowledge-base/export-pipeline/package.json:8)
- the README and other docs in this repo may name more commands than this list. read the section that matches the task before running one
- where this repo's README, AGENTS.md or other docs set a stricter rule (a human approval before merge, a release step, a protected file), that rule wins over this file

## when to stop and ask

only before a destructive step on something you did not create (deleting data, a resource, a branch or a file that
someone else made), or when the target differs from what the task said (another branch, account, host or
recipient). everything else in this file is already decided
