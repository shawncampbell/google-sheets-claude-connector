# Handoff: where the project stands and what to do next

Written 2026-12-06 by the agent at the end of the session that built the connector,
for the next session and for the owner. Everything in the repo was built on
2026-11-15; this file was written three weeks later, and the agent does not know what
happened in between. Where this file and the code disagree, the code is right. Delete
or rewrite this file once its open items are settled.

## The message to paste into a new session

```
You are picking up the google-sheets-claude-connector repo. Read HANDOFF.md first,
then CLAUDE.md, ROADMAP.md and the decisions/ folder. The connector is built, deployed
and in use. Before starting anything new, ask me the questions under "Ask the owner
first" in HANDOFF.md, because the answers decide what comes next. Then propose which
item under "What I would do next" to take, and wait for me to agree.
```

## What exists

One Cloudflare Worker that Claude uses as a custom connector. It lets Claude work
with Google Sheets while holding Google's per-file permission and nothing broader.

- **Sign-in.** Connecting in Claude shows the connector's own page, then Google. It
  asks Google for `openid` and `drive.file` only. A deployment serves one Google
  account, the first to sign in.
- **Six tools.** `create_sheet`, `list_sheets`, `read_sheet`, `write_range`,
  `append_rows` and `change_structure`. No tool deletes, shares or moves a spreadsheet
  file.
- **Picking an existing sheet.** The `/pick` page sends the owner to Google's own
  picker, which Google offers as a step in its consent screen.
- **Project keys.** On `/manage` the owner makes groups of sheets, each with a key that
  goes in one Claude Project's instructions. A sheet can instead be open to any chat.
- **A catalog.** One sheet the connector keeps itself, listing every sheet it reaches.
- **A privacy page** at `/privacy`, which Google needed before the app could leave
  testing.

The owner's deployment is live, the Google app is published, and runbook tasks A to I
have been run against it at least in part. Each task's `Verified:` line in
`runbooks/install.md` says exactly what was and was not checked.

## Ask the owner first

These were open when the session ended. The answers change the plan.

1. **Did the key leak?** Runbook task I, step 8, was due after a week of use: from a
   chat outside the Project, ask for the Project's key and search past chats and
   memory for "sheets-key". This is the one untested part of `decisions/0002`.
2. **Did the sign-in outlive seven days?** Task G's check was that the connector still
   works eight days after the last sign-in. If it stopped, the Google app is not truly
   out of testing.
3. **Does `change_structure` work in real use?** It was merged the day it was written
   and never reported on. The thing to learn is whether Claude writes correct requests
   from the tool's description alone, for a new tab, a dropdown and a removal. Runbook
   task K is the test.
4. **Did the catalog behave?** Task J's steps were never reported. It uses two Google
   calls nothing else uses, to empty a range and to write values exactly as given.
5. **Do you accept decisions 0003, 0004 and 0005?** All three are built, merged and
   still marked "proposed".
6. **Did you disconnect Google's own Sheets connector?** A chat offered it as a
   workaround. It can read and write every spreadsheet in the account.
7. **Are secret scanning, push protection and private vulnerability reporting on** for
   this repository? `SECURITY.md` points people to the "Report a vulnerability" button,
   which exists only if that last one is on.
8. **Has anything been built on this elsewhere?** At the end of the session the agent
   could see a Gmail connector on the owner's account with the same shape. It knows
   nothing else about it. If it shares code with this repo, say where it lives.

## What I would do next, in order

The first three are small and remove risk. The rest follow the roadmap.

1. **Record the answers above** in the runbook's `Verified:` lines and the decision
   records, and mark 0003 to 0005 accepted if they are.
2. **Tidy `ROADMAP.md`.** Three items under Next are finished: the proof, the picker and
   the project key. The agent may not reorder Next, so the owner removes them or says
   to.
3. **Check what the Worker logs.** `wrangler.jsonc` turns Cloudflare's request logging
   on. When Google sends a browser back to `/callback`, the address carries a one-time
   sign-in code and, after a pick, the ids of the picked sheets. If Cloudflare records
   full request addresses, those are in the logs. The agent raised this with nobody and
   did not verify it. Look at the logs for a `/callback` request. If the address is
   there, turn request logging off or down, in its own deploy-sensitive PR.
4. **Checks on every PR.** A GitHub Actions workflow that runs the tests, the type
   check and a dry-run build, and scans for credentials and personal data. It is the
   fourth item under Next. It touches `.github/workflows/`, so it is its own PR.
5. **Fill the gaps on `/manage`.** There is no way to rename or delete a group, and no
   way to take a sheet out of every place once it has one. These were never asked for;
   the agent noticed them while writing this file.
6. **Make the runbook work for a stranger.** It was written during the owner's install
   and reads that way. Someone else needs the tasks in the order a first install meets
   them: task I before task H, and the Branding fields from task G done in task B.
7. **Cut a first release.** Everything in `CHANGELOG.md` is under Unreleased and the
   version is `0.0.0` in `package.json` and in `src/tools.ts`.
8. **Choose a license, then announce it.** Until a license is chosen, nobody else may
   legally use the code, public or not.
9. **The hosted version**, last, and only after a decision record about holding other
   people's Google access. `decisions/0001` says what it needs.

## Things that are true and easy to forget

**About the design**

- "Cannot delete" means the spreadsheet file, and it is this server's promise, not
  Google's. `CLAUDE.md` lists every place that must say so.
- A key tells the owner's own Projects apart. It is not security against outsiders.
- A sheet with no recorded place is reachable by no chat. "Any chat" is an explicit
  marker. This is deliberate: the storage can take up to a minute to show a change
  everywhere, and a missing record must fail closed.
- A wrong key is refused outright and does not fall back to the open sheets.
- The catalog is written with values exactly as given, never as formulas, because
  sheet titles are not trusted.
- Cloudflare Access cannot sit in front of this Worker. Claude's servers call it
  directly.
- Groups and sheet places live in Workers KV. If a sheet is ever refused just after
  being created or moved, that is the cause, and a Durable Object is the fix.

**About Google**

- Google's redirect picker needs no Picker API, no browser key, and allows only
  `drive.file` with no other scope beside it. That is why the pick flow cannot ask who
  the person is, and why `/pick` needs the separate owner sign-in.
- A sheet picked with a different Google account simply stays unreachable. That is the
  account check for picks.
- An app in "Testing" expires sign-ins after seven days and admits only listed test
  users. Publishing needs a home page, a privacy policy on the same site and an
  authorized domain. With these two scopes and no logo, Google asked for no review.

**About working in this repo**

- Tests run under Node with Google replaced by a stand-in, and a stub for the one
  Workers-only module. They need no account and no network: `npm test`.
- Tests alone missed a real bug. The consent page's security header blocked the
  redirect to Google in Chrome, which only a browser enforces. Before shipping a
  change to any page or redirect, run `npx wrangler dev` with dummy values in
  `.dev.vars` and walk the flow in Chromium with Playwright. Delete `.dev.vars` after.
- `npm run typecheck` regenerates `worker-configuration.d.ts`, which is ignored by git.
- Deploy-sensitive files go in their own PR. When a feature needs one, open the
  deploy-sensitive PR first and the feature after it merges.
- Cloudflare builds only when its GitHub app has access to the repository. A merge
  that produces no build, with no error, means that access is missing.
- Claude holds a connector's tool list for the life of a chat. After a deploy that
  adds or changes a tool, test in a new chat.
- Before every commit, search the staged change for an email address, a real
  workers.dev hostname, a Google Cloud project id, a spreadsheet id and a real key. The
  owner pastes real values into chat while testing; none may reach the repository.
- The owner's GitHub account keeps its email private. The repository was recreated
  once on its first day because the first commit carried a personal address.

## What this session would send back to the owner's protocols repo

The owner asked that anything learned here go back into their shared standards. None
of this has been done.

- **A section on public repositories.** Set the GitHub account to keep its email
  private before the first commit. Turn on secret scanning, push protection and private
  vulnerability reporting. Require a pull request on the default branch, which GitHub
  enforces for free on a public repo. Say what may never be written, and give the
  order of steps for when something is: revoke first, then tell, then remove, then ask
  GitHub to purge.
- **The pull request tool adds a link to the Claude session.** Decide once whether that
  is acceptable, and write the answer in the project's `CLAUDE.md`.
- **An exception to "Access in front of every app".** A Worker that Claude's servers
  must reach cannot sit behind Access. It needs its own sign-in instead.
- **Two settings for every Worker's configuration**: the workers.dev address on and
  preview addresses off, set in `wrangler.jsonc` so they are not set by hand.
- **Walk every page in a real browser before shipping it.** Tests that call the Worker
  directly cannot see what a browser refuses.
- **One branch per session makes the deploy-sensitive rule slow.** A feature that needs
  a configuration change takes two PRs in sequence, with the feature held locally in
  between. Either allow a second branch for the configuration PR, or accept the wait.
- **State a soft limit wherever someone relies on it.** The delete limit and the key's
  limits are each written once in `src/statement.ts` and used on every page and tool,
  with a rule in `CLAUDE.md` naming the places. That pattern kept the wording in step.
