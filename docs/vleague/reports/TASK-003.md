# TASK-003 · Engineering safeguards · V0.1.0

**Ready for Review** · [Assignment](../specifications/TASK-003.md) · DEC-007 and DEC-008

CTO review requested. The recovery test passed. Branch protection is absent on the inspected branches. An independent owner backup and deployment safeguards remain unverified. The Product Owner must confirm outstanding safeguards before authorizing TASK-004.

## Verified recovery points

| Point | Commit | Restored tree |
|---|---|---|
| V0.0 baseline | `22ce25fb06440be292055534cb986866d9f12613` | `4587659ccb28e3546affa244ea9b76249d86072e` |
| Feature head before TASK-003 | `9959875895aa36762a1840f19adff01ae028df3c` | `9df0a6c2d924b1c3a65fc4600ac95572c360d03c` |

GitHub upstream development and origin development matched the baseline. Remote feature/football-only matched local HEAD before edits. Git confirmed baseline ancestry. Only AGENTS.md and docs/vleague differed between these commits.

I ran `git bundle create … --all` and `git bundle verify` in the synchronized clone. Git reported complete history. A fresh mirror clone from that bundle passed `git fsck --full`. Separate detached worktrees for both full SHAs returned matching HEADs and clean porcelain status. Comparing source `git show-ref` before and after the drill showed identical refs. The temporary cloud copy is not an independent owner backup.

## Owner recovery checklist

1. On an owner-controlled computer with Git and a private encrypted drive, open a new empty directory on that drive. Run the following Bash commands after handoff. Use a new directory per snapshot and keep earlier copies offline.

```bash
set -e
git clone --mirror https://github.com/poulet0306/vleague-app.git source.git
git -C source.git bundle create ../vleague.bundle --all
git -C source.git bundle verify ../vleague.bundle
git clone --mirror vleague.bundle check.git
git -C check.git fsck --full
git -C check.git rev-parse refs/heads/feature/football-only
for sha in 22ce25fb06440be292055534cb986866d9f12613 9959875895aa36762a1840f19adff01ae028df3c
do
  git -C check.git worktree add --detach "../restore-$sha" "$sha"
  test "$(git -C "restore-$sha" rev-parse HEAD)" = "$sha"
  test -z "$(git -C "restore-$sha" status --porcelain)"
  git -C "restore-$sha" rev-parse 'HEAD^{tree}'
done
```

2. Compare the feature SHA to GitHub at backup time and both trees to the table. Record the backup date, captured SHA and successful restore in the queue without private locations. To recover later, start with the bundle clone in a fresh directory and repeat the detached checks. Review recovered files before proposing any changes to live branches. Git bundles cover Git history only. Back up issues, settings, databases and external files separately when applicable.
3. Proposed recovery tag `vleague-v0.0-baseline` was absent on origin. After separate owner confirmation, go to **Settings → Rules → Rulesets → New tag ruleset**. Target that exact tag, enable Active, restrict updates and deletions, block force pushes and leave bypass empty. Allow initial creation. After checking that tag pushes remain safe, run these commands in a regular clone containing the verified baseline.

```bash
git tag -a vleague-v0.0-baseline 22ce25fb06440be292055534cb986866d9f12613 -m "VLeague original MyLeague baseline"
git push origin refs/tags/vleague-v0.0-baseline
git ls-remote origin 'refs/tags/vleague-v0.0-baseline*'
```

Confirm the peeled `^{}` entry equals the baseline and the active tag rule applies. Stop on any existing or mismatched tag. No tag was created during this task.

## GitHub evidence and owner controls

Read-only REST observations for `poulet0306/vleague-app` at the pre-task head. Paths below are relative to the repository API unless specified.

- **Branches.** GET branches/{branch} returned protected=false and required checks off for development, master and feature/football-only. GET rules/branches/{branch} returned empty arrays for each. GET rulesets returned none. Detailed protection endpoints returned 403. The default branch is development.
- **App access.** Repository metadata showed admin for the linked account. GET /user/installations showed chatgpt-codex-connector with all repositories selected, write on actions, contents, issues, pull requests and workflows, read on checks, metadata and statuses. The installation-specific repository endpoint required app authentication (401). Account permissions do not prove connector administration access.
- **Actions.** GET actions/workflows and actions/runs reported zero. Environments and deployments lists were empty. Actions permissions, workflow permissions and secrets metadata returned 403. No credential values were requested. Actions enablement, Azure trust and approval gates remain unverified. Empty lists cannot establish that deployment is disabled.

### Inherited workflow risks

The eight files in [workflows](../../../.github/workflows) matched development and master. This feature-branch documentation push matches no declared push trigger.

| Files | Trigger and effect if enabled |
|---|---|
| backend-ci.yaml and frontend-ci.yaml | Path-filtered pushes and PRs on development/master, plus manual runs. Backend covers backend source/tests, frontend covers frontend source. Both include selected Compose files and their own workflow. |
| deploy-backend.yml and deploy-frontend.yml | Successful corresponding CI completion on development can deploy staging, including after manual CI. Also callable and manually dispatchable. Production has a master check. |
| infra-deploy.yml | Changes to infra/** or this workflow trigger PR validation with same-repository staging preview, and development pushes can provision staging then call both deploy workflows. Manual provisioning also exists. |
| release-mahl-production.yml and release-production.yml | Every master push can start MAHL production. Both support manual release with master checks. Named environments alone do not enforce review. |
| protect-master.yml | Checks PR source name equals development. Without required checks this does not enforce branch protection or prevent direct pushes. |

Deployment and infrastructure files request OIDC token write access. No workflow was dispatched, setting changed, deployment attempted or cloud connection tested.

### Owner steps before further authorization

After separate confirmation for settings changes, use these controls and report evidence to the CTO.

1. **Repository Settings → Rules → Rulesets → New branch ruleset.** Target development and master exactly. Set Active, restrict deletions, block force pushes, require pull requests, resolve conversations and require one independent approval when an eligible reviewer is available. Avoid bypass entries. A chat review cannot satisfy a required GitHub approval. Apply deletion and force-push protections separately to feature/football-only so authorized incremental commits remain possible. Verify in the branch rules view. Require the master source check once operational. Avoid making path-filtered checks universally required until skipped paths have a reliable passing check.
2. **Personal Settings → Applications → Installed GitHub Apps → ChatGPT Codex Connector → Configure.** Review all-repository scope and write permissions. Prefer Only select repositories with the required repositories included. Assess effects on other projects before changing access. If fixed permissions are unacceptable, review suspension with the owner.
3. **Repository Settings → Actions → General.** Verify Actions state and default token permissions. Keep deployment automation disabled pending explicit approval. If enabling CI later, first isolate the five deployment, provisioning and release workflows. Under **Actions**, select each registered workflow and use the menu to disable it. If none are listed, keep Actions disabled until a separately approved workflow review removes automatic deployment paths. Prefer read-only default workflow access.
4. **Settings → Environments** and **Secrets and variables → Actions**. Verify staging, prod and mahl-prod restrictions, reviewer gates, branch allowlists and absence of inherited deployment credentials. Review Azure federated identity trust separately. Require independent approval before deployment, restrict production to master, staging to development, and verify controls without triggering runs. Record only control states.

## Outstanding blockers

- **ISS-001.** Upstream repository metadata still returned null licence and its license endpoint returned 404. Obtain written rights covering adaptation, hosting, redistribution and assets. Review the existing public fork. No public deployment until resolved.
- **ISS-002.** [Prior audit](V0.1-AUDIT.md#executed-baseline) recorded 58 frontend findings including critical Vite and cross-spawn advisories, and high severity Microsoft.Bcl.Cryptography 10.0.2. Keep the development server private. In a separately authorized task refresh both advisory scans, distinguish runtime from tooling, patch compatible versions, review lockfile changes and repeat builds and regression tests. No dependency changes or new scans here.
- **ISS-003.** Owner confirmation of deployment isolation, recovery protection, independent backup and app access review remains pending. Do not begin TASK-004 on the strength of this report.

## Change record

- [ccaa5f2f](https://github.com/poulet0306/vleague-app/commit/ccaa5f2f6c64e9ce1debe210aec91b74c3f6e9ba) appended AGENTS.md and moved docs/vleague/00_DASHBOARD.md and 04_TASK_QUEUE.md to In Progress.
- The handoff commit titled “TASK-003 Report recovery drill and GitHub safeguards for CTO review” adds docs/vleague/reports/TASK-003.md and updates 00_DASHBOARD.md, 04_TASK_QUEUE.md and 05_CHANGELOG.md under docs/vleague.

Checked the five-file allowlist, append-only AGENTS content, whitespace, report links and task states. No application, database, dependency or workflow changes. Application tests and builds were omitted for this documentation-only assignment. No merge or deployment.
