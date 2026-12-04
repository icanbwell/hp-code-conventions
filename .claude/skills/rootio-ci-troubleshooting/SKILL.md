---
name: rootio-ci-troubleshooting
description: Diagnose and fix root.io CI failures in b.well (icanbwell org) repos — npm-based frontend repos (rootio_patcher rewriting package.json overrides), Java/Gradle repos (the io.root.patcher Gradle plugin), and Python/pip repos (rootio_patcher pip remediate against a static requirements.txt pin). Covers cases where npm ci, a Gradle build, a pip-based CI job, or the validate-packages job fails in CI (GitHub Actions) even though a local check looked clean, or where CVE-remediation changes seem to work locally but break the build job. Use this whenever the user mentions root.io, rootio_patcher, io.root.patcher, "npm ci failing in CI but not locally", ERESOLVE/EUSAGE errors on a PR after touching npm overrides, a Gradle "Could not resolve all files for configuration" error mentioning a -root.io. version suffix, a "Validate dependencies are Root.io hardened" / rootio_patcher pip remediate step failing in a Python repo's deploy workflow, or a build job failing right after a dependency/CVE-remediation change on an icanbwell repo. Also trigger proactively if you're already mid-troubleshooting a root.io CI failure and the fix isn't obvious — this skill has a symptom-to-root-cause map covering confirmed failure modes across all three ecosystems, several of which are very easy to misdiagnose as "flaky CI" or "architecture mismatch" when they're actually deterministic and fixable.
argument-hint: "[repo-name] [PR-number] — e.g. 'web-playground 552', or just describe the CI error"
disable-model-invocation: false
allowed-tools: Bash, Read, Edit, Write, WebFetch
---

# root.io CI Troubleshooting

root.io remediates CVE-vulnerable dependencies by rewriting them to patched builds served from JFrog
Artifactory. Three ecosystems in this org use it, via three different mechanisms — **check which one applies
before reading further**:

- **npm / frontend repos** — `rootio_patcher` rewrites `package.json` `overrides` ahead of time (a
  separate CLI step, committed into the repo) to `@rootio/*`-aliased builds from
  `artifacts.bwell.com/artifactory/api/npm/virtual-npm/`. See the section below and
  `references/failure-modes.md` (11 failure modes).
- **Java / Gradle repos** — the `io.root.patcher` Gradle plugin (introduced via the org-wide INE-837
  migration) resolves patched builds **dynamically at build time** from
  `artifacts.bwell.com/artifactory/virtual-maven`, with `gradle.lockfile` pinning the result. See
  `references/java-gradle-failure-modes.md`.
- **Python / pip repos** — like npm, a static, ahead-of-time pin — but hand-edited directly in a
  CI-only `requirements.txt` (no CLI rewrite step committed as a diff), to `<pkg>==<version>+aikido.N`
  builds from `artifacts.bwell.com/artifactory/api/pypi/virtual-pypi/simple`. `rootio_patcher pip
  remediate --dry-run` is invoked as its own workflow step with no `continue-on-error`, so a pending
  patch hard-fails the whole job rather than just warning. See `references/pip-failure-modes.md`.

The dynamic-vs-static difference matters: npm's overrides don't silently drift (you have to explicitly
re-run `rootio_patcher` to pick up new patches), but Gradle's plugin can resolve a *different* patched
version today than it did when `gradle.lockfile` was last committed — see
`references/java-gradle-failure-modes.md#1` for what that looks like and how to fix it.

## npm / frontend repos

`rootio_patcher` remediates CVE-vulnerable npm packages by rewriting them, via npm `overrides` in
`package.json`, to `@rootio/*`-aliased patched builds served from JFrog Artifactory
(`artifacts.bwell.com/artifactory/api/npm/virtual-npm/`). CI runs it twice, in two different jobs, and
that split is the root of most confusion:

- **`validate-packages`** — a reusable workflow (`icanbwell/actions/.github/workflows/validate-npm-packages.yaml`)
  that runs `rootio_patcher npm remediate --dry-run` on `runs-on: main-arm`. This job only checks whether
  more CVE patches are *needed* — it doesn't run your actual build.
- **`build`** — your repo's own job, which runs `npm ci` + `test`/`lint`/`format:check`/`build`. This is
  where lockfile-consistency and registry-auth problems actually surface, and it's usually the one that's
  failing when "root.io CI" is broken.

`rootio_patcher` itself is Linux-only (installed via `apt` from a JFrog Debian repo — see
`icanbwell/actions/setup-rootio-patcher/action.yaml`). On macOS, run it inside a Debian/ARM64 Docker
container to match CI. Don't bind-mount the repo into the container for `npm install` — it's dramatically
slower than `docker cp`-ing the repo in, installing, then copying `package.json`/`package-lock.json` back out.

`apt` on a laptop needs basic-auth credentials, and a personal Artifactory token does not satisfy it
(observed: basic auth returns 401, the same token as a bearer header returns 200). Skip `apt`: download
the `.deb` directly with a bearer token, copy it into the container, and `dpkg -i` it. Use the version
CI installed (its `Install rootio_patcher` step logs `Get:1 ... rootio-patcher arm64 <version>`), and
install CI's npm in the container as well (`npm i -g npm@<A.B.C>`, see the verification loop):

```bash
curl -fsS -H "Authorization: Bearer $ARTIFACTORY_TOKEN" -o rootio-patcher.deb \
  https://artifacts.bwell.com/artifactory/private-debian/pool/rootio-patcher_<version>_arm64.deb
docker cp rootio-patcher.deb <container>:/tmp/ && docker exec <container> dpkg -i /tmp/rootio-patcher.deb
```

Before changing anything, check that the container matches CI: with the repo's unmodified
`package.json` and `package-lock.json`, `rootio_patcher npm remediate --package-manager=npm --dry-run`
should list the same packages CI reported. Keep tokens out of the repo (a temporary npm userconfig
outside it, deleted afterwards).

**The single most important habit this skill teaches:** a lockfile that passes `npm ci` locally is *not*
proof it will pass in CI. Several of the failure modes below are individually deterministic once you
understand the mechanism, but look exactly like flaky/nondeterministic CI from the outside — because the
thing that differs between your local run and CI's isn't the files, it's something about the *environment*
(npm version, `.npmrc` resolution, GitHub token scope). Chase the actual mechanism, not "try again and
hope."

### Recommended local remediation order

*(Confirmed by amandaglz.)* Run these in order — earlier steps make later ones diagnosable instead of
confusing:

```bash
npm install
npm run format          # should come clean; fix this first if it doesn't
rootio_patcher npm remediate --package-manager=npm --dry-run
# if it reports patches needed:
rootio_patcher npm remediate --package-manager=npm --dry-run=false
npm install
npm run eslint
```

Doing `format` before the `rootio_patcher` dry-run matters because an already-dirty formatting state
makes it harder to tell which diff lines came from your own changes versus the override rewrite.
Running `eslint` last, after the second `npm install`, catches anything the override change disturbed
(e.g. a package whose patched build changes its exports shape) without noise from unrelated formatting
drift. See [failure-modes.md#2](references/failure-modes.md#2-the-cve-feed-is-a-moving-target) for what
to do when the dry-run/install loop doesn't converge on the first pass — this is expected, not a sign
you did something wrong.

## Fast triage: match the error to a failure mode

Read the exact error from `gh run view --repo <org>/<repo> --job <job-id> --log-failed` (or
`--log-failed` on the specific failed step) before guessing. `--log-failed` refuses while the overall
run is still in progress; a finished job's log can be read earlier with
`gh api --allow-escape-sequences repos/<org>/<repo>/actions/jobs/<job-id>/logs` (strip the ANSI codes
with `sed -E 's/\x1b\[[0-9;]*m//g'`). The error shape tells you which of the eleven
failure modes in `references/failure-modes.md` you're looking at:

| Error you're seeing | Likely failure mode | Read |
|---|---|---|
| `ERESOLVE unable to resolve dependency tree` mentioning `react`, or any peer conflict that appears/disappears across identical re-runs | #1 Redundant nested override | [failure-modes.md#1](references/failure-modes.md#1-redundant-nested-override-shadowing-a-flat-override) |
| `Invalid: lock file's X does not satisfy Y` or `Missing: X from lock file`, where X/Y are `@rootio/*` or plain package versions | #1 or #4 — check npm version first (see below) | [#1](references/failure-modes.md#1-redundant-nested-override-shadowing-a-flat-override), [#4](references/failure-modes.md#4-npm-version-mismatch-between-local-and-ci) |
| `validate-packages` finds a CVE that your local `rootio_patcher` run didn't, or a `404` on a specific `@rootio/*` version | #2 Moving CVE feed | [#2](references/failure-modes.md#2-the-cve-feed-is-a-moving-target) |
| `npm ci` EUSAGE citing packages as missing from the lockfile that are clearly in `package.json` | #3 Arborist convergence instability | [#3](references/failure-modes.md#3-npm-arborist-convergence-instability) |
| Passes locally, fails in CI with the *same files*, no obvious reason | #4 npm version mismatch (check this **first** — it's the easiest to miss and the fastest to rule in/out) | [#4](references/failure-modes.md#4-npm-version-mismatch-between-local-and-ci) |
| `404 Not Found` fetching `registry.npmjs.org/@rootio%2f...` | #6 setup-node clobbered the JFrog config | [#6](references/failure-modes.md#6-actionssetup-nodes-registry-url-silently-breaks-other-npmrc-writes) |
| `401 Unauthorized` or `403 Forbidden` fetching `npm.pkg.github.com/download/@icanbwell/...` | #5 (401, no token) or #7 (403, wrong token) | [#5](references/failure-modes.md#5-jfrogs-virtual-registry-passes-through-origin-urls-unchanged), [#7](references/failure-modes.md#7-github_tokens-package-read-access-is-granted-per-package) |
| `E401`/`npm login` partway through an otherwise-progressing local install | #8 Missing local env var | [#8](references/failure-modes.md#8-jfrog_read_token-not-set-in-the-current-shell) |
| `format:check` fails listing files you never touched | #9 Repo-wide format check | [#9](references/failure-modes.md#9-formatcheck-checks-the-whole-repo-not-just-the-diff) |
| Invalid-URL error installing `rootio_patcher` in a custom Alpine/`apk` container setup (not the shared org action) | #10 JFrog username (email) breaks credential-URL parsing | [#10](references/failure-modes.md#10-jfrog-username-an-email-address-breaks-credential-url-parsing) |
| `rootio_patcher --dry-run` keeps reporting the same CVEs as pending even after you thought you'd patched them | #11 Incremental lockfile update left CVEs unpatched | [#11](references/failure-modes.md#11-incremental-lockfile-updates-can-silently-leave-cves-unpatched) |

## The verification loop (do this before every push)

Because failure mode #4 exists, "it passed `npm ci` on my machine" is not sufficient evidence. Use this
exact loop:

1. **Find CI's real npm version.** Open a recent `build` job run, expand the `Use Node.js` /
   `actions/setup-node` step's "Environment details" group — it prints `node: vX.Y.Z` / `npm: A.B.C`
   directly. Don't assume it matches your global npm.
2. **Regenerate with that exact version:** `npx -y npm@<A.B.C> install` (not your global `npm`).
3. **Verify with a truly fresh install, 2–3 times in a row, no deletions skipped:**
   ```bash
   rm -rf node_modules && npx -y npm@<A.B.C> ci   # repeat this line 2-3 times
   ```
   A single green run is not proof — failure mode #1 produces lockfiles that pass once and fail the very
   next run with zero file changes in between. Only trust it after 2-3 consecutive clean fresh installs.
4. **Only then** run `npm test` / `npm run lint` / `npm run format:check` / `npm run build`, commit, push.
5. **After pushing, actually check real CI** (`gh pr checks <PR> --repo <org>/<repo>`) rather than assuming
   local success transfers. If the `build` job fails fast (under ~40s), it almost always means npm never
   got past dependency resolution — read the log immediately rather than re-pushing blind.

## Java / Gradle repos

Much shorter story so far — only one confirmed failure mode, found live while merging the INE-837
root.io/JFrog migration into an in-flight PR on `clinical-reasoning-orchestrator-service`:

| Error you're seeing | Failure mode |
|---|---|
| `:compileJava` (or similar) fails: `Could not resolve all files for configuration ':compileClasspath'` naming a `-root.io.N` version that's "been forced/substituted to a different version" | [Stale gradle.lockfile vs. live-resolved patch](references/java-gradle-failure-modes.md#1-stale-gradlelockfile-vs-a-live-resolved-rootio-patch-version) — fix: `./gradlew dependencies --write-locks` |

Read `references/java-gradle-failure-modes.md` for the full diagnosis — including a caveat about not
confusing an unrelated, pre-existing local Testcontainers/`itest` sandbox limitation with a real root.io
problem, and a note on GitHub Actions platform outages (checked via githubstatus.com) producing symptoms
that look like a stuck root.io CI run but aren't.

This section will grow as more Java/Gradle-specific failure modes get confirmed — if you hit one that
isn't listed here, add it once you've root-caused it, following the same pattern as the npm entries
(exact symptom, why it happens, diagnostic commands, fix).

## Python / pip repos

Confirmed on `bsights-cql`. Static, ahead-of-time pins like npm's — no dynamic build-time resolution
like Gradle's plugin — but hand-edited directly in a CI-only `requirements.txt`, not rewritten by a
committed CLI-generated diff the way npm's `overrides` are.

| Error you're seeing | Failure mode |
|---|---|
| A step like "Validate dependencies are Root.io hardened" fails, and every later step in the job (tests, publish, deploy) never runs | [`rootio_patcher pip remediate --dry-run` hard-fails the job — no `continue-on-error`](references/pip-failure-modes.md#1-rootio_patcher-pip-remediate---dry-run-hard-fails-the-whole-job--no-continue-on-error) — fix: bump the named package's pin, exact version from the dry-run's own output, in the `requirements.txt` the failing job actually installs from |
| You bumped a version pin but CI still reports the same CVE as unpatched | [Two unrelated files can both "pin" the same package name](references/pip-failure-modes.md#2-two-unrelated-files-can-both-pin-the-same-package-name--dont-edit-the-wrong-one) — confirm which file the failing step's install step actually reads from before assuming the pin didn't take |
| After bumping to a `+aikido.N` pin, install fails with `ResolutionImpossible` / "conflicting dependencies" naming another pinned package | [The patched build needs a newer transitive pin](references/pip-failure-modes.md#3-the-patched-build-needs-a-newer-transitive-pin-than-requirementstxt-has--resolutionimpossible) — bump the pin the error names (check it exists on JFrog first) |
| Install downloads a `.tar.gz` for the patched package, then `error: [Errno 2] No such file or directory: 'gcc'` / `Failed building wheel` | [No wheel for the runner's Python, so pip compiles and `gcc` is missing](references/pip-failure-modes.md#4-the-patched-build-has-no-wheel-for-the-runners-python--pip-compiles-from-source-and-gcc-is-missing) — pass `apt-packages: 'build-essential'` to the validation workflow, and check every other job that installs the same file |

Read `references/pip-failure-modes.md` for the full diagnosis. The package name and target version are in the
failing step's raw log (search `Package:`), not the job summary; verify the patched build — and which wheel
tags it ships — on JFrog with the `curl` listing in failure mode #1 before pushing a pin.

## If you're stuck after checking the triage table

Read `references/failure-modes.md` (npm), `references/java-gradle-failure-modes.md` (Java/Gradle), or
`references/pip-failure-modes.md` (Python/pip) in full — each entry includes the exact diagnostic
commands used to confirm it (not just the fix), because confirming *which* mechanism is actually
happening, rather than pattern-matching to the nearest-sounding fix, is what makes the difference between
resolving this in one push versus five.

If none of the npm modes match, the next places to look, in order:
1. Compare your repo's `.github/workflows/ci.yml` against a known-working sibling repo's (e.g.
   `icanbwell/ui-platform`) — `gh api repos/icanbwell/<repo>/contents/.github/workflows/ci.yml` — most of
   these failure modes were root-caused by finding a repo where the equivalent step is written
   differently and asking *why*.
2. `gh search code "<suspicious config key>" --owner icanbwell` to see how the rest of the org handles it
   — several fixes here (`BWELL_DEV_PAT`, writing to project `.npmrc` instead of `~/.npmrc`) were found
   this way, not from documentation.
3. Check Slack `#temp-bwell-artifacts-transition` and Confluence "Root.io Jfrog Migration Guide" for
   org-wide context on the migration itself.
