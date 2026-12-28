# Maintaining agent-workflows

This repository-local procedure owns release preparation and publication for
`jamesreimer/agent-workflows`. Ordinary changes follow
[CONTRIBUTING.md](CONTRIBUTING.md).
Merge authority comes from the actual project contract or other established
project authority. Contribution permission, review approval, and passing
validation do not independently grant merge authority. Release authorization is
separate: explicit human authorization must cover the selected version, exact
release commit, and intended release actions before creating or pushing the
release tag or publishing a GitHub Release. Merge authorization does not imply
release authorization. This procedure supplies mechanics, not authority or an
organization-neutral release policy.

## Repo-template reconciliation

Generic repository mechanics remain owned by
[repo-template](https://github.com/jamesreimer/repo-template). Evaluate generic
defects at that owner and deliberately review applicable upstream improvements
against current downstream state, preserving legitimate local adaptations.
Agent Workflows owns its licensing decision; matching license bytes do not
authorize automatic adoption of upstream licensing changes.

Retain reviewable evidence in each reconciliation PR of:

1. the verified upstream repository and exact target commit SHA;
2. dispositions of applicable upstream changes reviewed, including reasons for
   adaptations, rejection, or deferral;
3. correspondence evidence for inherited files and surfaces, comparing against
   the target Git objects and identifying intentional differences and the
   downstream candidate verified;
4. applicable installed host-configuration verification, including effective
   default-branch rules and required-check production where relevant. Read back
   installed settings independently; copied configuration does not prove
   enforcement. Explain non-applicability where appropriate.

Run the complete validation composition and review consumer impact. Unresolved
identity, correspondence, or applicable host-verification gaps prevent a successful
reconciliation claim. Retain history in Git and PRs, without a permanent basis or
alignment inventory in repository files. Reconciliation does not authorize
automatic propagation, overwrite local adaptations, or grant publication or host
mutation authority. It does not advance the independent
[governing-source pins](GOVERNING-SOURCES.md).

## Release identifiers

Use versions `MAJOR.MINOR.PATCH` and matching Git tags `vMAJOR.MINOR.PATCH`, with
non-negative integer components and no leading zeroes. Review the actual changes
and consumer impact when choosing the version. While the operational model is
pressure-tested, use pre-1.0 versions.
Within `0.x`, increment MINOR for incompatible changes or compatible additions,
and PATCH for compatible fixes or clarifications. Describe incompatibilities and
adoption implications explicitly in the release notes.

Promotion to `v1.0.0` requires the [README evidence boundary](README.md#versioning):
at least one structurally different workflow composition, stable boundaries,
authority interpretation, handoff semantics, and deliberate consumer updates.
Repeating reviewed-change use alone is insufficient; no arbitrary adoption count
is required. After 1.0, increment MAJOR for incompatible changes, MINOR for
compatible additions, and PATCH for compatible fixes or clarifications.

Use the complete Git tag as the GitHub Release title, for example `v0.1.1`,
following the upstream default display convention. Semantic Versioning governs
version numbers, not release titles; the editable title does not replace the
immutable tag or its verified target.

Formal releases use **annotated Git tags**. A GitHub Release must correspond to
the verified tag. Published release tags are immutable: do not move, replace,
or delete/recreate them. A correction requiring different content or a different
commit requires a new version and tag.

## Prepare the release

The commands below use Git, the GitHub CLI, and a POSIX shell. Run them from the
repository root. Replace placeholders with the selected version, full release
commit SHA, and a release-notes path outside the checkout. Stop on command or
verification failure; do not continue to a later publication step. Step 5 defines
the sole exception for an audit reporting known findings. It requires an explicit
current local risk disposition.

Before preparing a release,
[review open Dependabot PRs](CONTRIBUTING.md#reviewing-dependabot-pull-requests).
Reviewed proposals may remain open and outside the release scope.

1. Confirm `origin` is `jamesreimer/agent-workflows`, fetch current `main` and
   tags, and require a clean working tree:

   ```sh
   git remote -v
   git fetch origin --tags &&
     test -z "$(git status --porcelain)"
   ```

2. Choose an unused version under the release identifiers above, checking local
   and remote tags and GitHub Releases. Define the release scope and compare
   every change since the previous release with the retained
   [PR summaries](CONTRIBUTING.md#changelog), including carried-forward summaries.
   Resolve missing or unclear interpretation from retained evidence and the
   responsible authors. Include all notable changes. Draft changelog entries or
   release notes, if useful, in PR descriptions or external preparation records
   while the publication date is undecided. Review the substance and complete
   preliminary qualification using applicable PR checks and other available
   evidence before selecting the date. Complete the full exact-canonical release
   qualification in steps 4 and 5.

   The release section may be prepared in the same PR as a release-bearing change
   if the dated section can be finalized and reviewed there before merge. In that
   path, account for every applicable change since the previous release, incorporate
   retained proposed summaries, and verify the dated section represents the whole
   intended release delta before the PR merges.
   Earlier already-canonical changes may cite canonical commits while the current
   same-PR change cites its PR. Mixed reference forms are acceptable when they
   accurately reflect the changes' publication states.

   Use a separate reviewed changelog-preparation PR when the substantive PR will
   merge or has already merged without the release section, or when correction is
   required after merge. Either path can aggregate prior changes and defer the
   date until finalization in step 3.

   Apply the [durable-reference guidance](CONTRIBUTING.md#changelog) to the effective
   squash-landing protection: squash creates a new canonical commit, so a same-PR
   entry uses the PR unless it refers to an earlier already-canonical change.
   The required independent review, correspondence evidence and separate
   publication authority apply in both paths.

3. Select the intended UTC publication date immediately before finalizing the
   `CHANGELOG.md` release section. Use the earliest feasible date unless an
   intentional scheduling requirement calls for a later date. Account for
   expected authorization, owner availability, time to complete protected merge
   and exact canonical qualification, and time to publish and verify the release
   on that UTC day. Finalize deliberately scheduled releases as close as
   practicable to publication while leaving time for those gates. Review the
   dated section through the ordinary PR process before selecting the canonical
   release candidate.

   Follow [Common Changelog](https://common-changelog.org/): use
   `## [MAJOR.MINOR.PATCH] - YYYY-MM-DD`, a version without `v`, the intended UTC
   publication date, and a link to the corresponding GitHub Release. Order
   releases newest first by semantic version and applicable groups as `Changed`,
   `Added`, `Removed`, `Fixed`. Use concise imperative entries with relevant
   commit/PR references and mark breaking changes. Preserve this library's
   pre-1.0 version rules and distinguish consumer-impacting workflow changes
   from maintenance and source-pin changes.

   This procedure publishes a verified annotated tag and its GitHub Release;
   use the UTC calendar date of actual GitHub Release `publishedAt` as the
   changelog date. Tagger time or later tag existence is not publication-time
   evidence. Retain date evidence in the existing release work record. No
   tag-only completion procedure is introduced here. Preparing a section supplies
   no publication authority. Apply corrections according to the actual state:

   - Before merge, if the intended version, scope, date, or entries change, correct
     the section and its links in the same PR. This includes crossing UTC midnight
     when the intended publication day changes. Perform proportionate ordinary
     re-review and qualify the revised exact candidate before relying on it.
   - After merge but before tag push, stop if the planned date becomes infeasible
     and correct through a new reviewed PR. Identify the resulting canonical
     `main` commit, re-establish the required reviewed-state / published-state
     correspondence, and fully qualify
     that intended release commit before tagging. If a superseded local tag exists,
     confirm it is absent from the remote before replacing it. Preserve merged
     history.
   - After publication, use the reviewed successor-correction path below. Preserve
     the published tag and tree without rewriting published history; any successor
     release requires its own authority. Never move, delete, replace, or recreate
     the published tag as a correction mechanism.

   If a tag has already been pushed and GitHub Release publication is incomplete,
   use the [partial-publication stop-and-inspect procedure](#publish-and-verify)
   below, not the ordinary after-merge/pre-tag correction path.

4. Select reviewed, merged work on `main` under the actual project contract,
   including required independent review and merge authority.
   Record the reviewed PR-head SHA and the resulting published SHA with their
   content correspondence evidence. A merge or squash can produce a different
   SHA; release the qualified published commit, not an unmerged PR head.
   Verify the changelog covers the notable complete delta and its version, date,
   and release links match the planned publication.
   Confirm the required hosted `Repository validation` check passed for that
   published commit, and check out that exact commit for local qualification:

   ```sh
   tag='vMAJOR.MINOR.PATCH'
   release_commit='<full published commit SHA>'
   notes_file='<path to prepared release notes>'
   git merge-base --is-ancestor "$release_commit" origin/main &&
     git switch --detach "$release_commit" &&
     test "$(git rev-parse HEAD)" = "$release_commit"
   gh run list --repo jamesreimer/agent-workflows --commit "$release_commit" \
     --workflow validate.yml --json databaseId,headSha,status,conclusion,url
   ```

   Require successful ancestry and checkout checks. Inspect the hosted result
   and logs: it must be completed successfully and checkout must resolve the
   intended release commit. Missing or failed CI stops release preparation.

5. Follow the [setup instructions](README.md#run-checks), then run the complete
   qualification against this exact checked-out commit:

   ```sh
   .venv/bin/pre-commit run --all-files --show-diff-on-failure &&
     git diff --check &&
     python3 scripts/validate_local.py &&
     python3 -m unittest discover -s tests &&
     test "$(git rev-parse HEAD)" = "$release_commit" &&
     test -z "$(git status --porcelain)"
   ```

   Verify that affected public guidance and consumer instructions describe the
   exact merged state being qualified and that each distribution path supplies
   the files it promises. This includes repository source and, where applicable,
   the copied skill's declared inputs and bundled canonical references. Reuse
   prior review and qualification evidence when the relevant inputs still match.
   Check unverified claims or files and resolve material discrepancies before
   tagging.

   After the checks above succeed, run the audit separately so its complete
   output and actual exit status are retained, including a nonzero result:

   ```sh
   audit_file='<path outside the checkout for the complete audit output>'
   if npm audit > "$audit_file" 2>&1; then
     audit_status=0
   else
     audit_status=$?
   fi
   cat "$audit_file"
   printf '%s\n' "$audit_status" > "$audit_file.exit-status"
   ```

   Retain both files with the qualification evidence and identify the installed
   graph by the exact commit, lockfile, Node/npm versions, and successful
   `npm ci --ignore-scripts`. Do not filter or suppress findings. An audit error
   or incomplete report fails qualification. A complete nonzero audit permits
   proceeding only when a current, reviewed AW-local bounded risk disposition
   explicitly covers this exact graph, advisory applicability and exposure,
   remaining risk, and reassessment triggers. Keep residual ownership in an AW
   issue and link its reviewed disposition from the release evidence. This is
   neither automatic acceptance inherited from another repository nor release
   authorization. Newly introduced or materially changed findings, an absent
   or expired disposition, changed trust or CI assumptions, or a policy requiring
   a clean audit fail closed pending a new decision. Record that decision before
   proceeding, then recheck the exact commit and clean working tree:

   ```sh
   test "$(git rev-parse HEAD)" = "$release_commit" &&
     test -z "$(git status --porcelain)"
   ```

   On Windows use the runner paths described in the README. Pre-commit includes
   the local artifact validator and its tests; the explicit Python commands
   also record their standalone results. Complete the manual source, authority,
   and governing-source checks in [CONTRIBUTING.md](CONTRIBUTING.md#local-artifact-checks)
   for the release, retaining review evidence and its limits. If checks fix files
   or a defect needs correction, return through the contribution/review process;
   select and qualify the resulting published commit before proceeding. Never
   release uncommitted fixes or treat CI as publication permission.

6. Recheck local tags, remote tags, and existing GitHub Releases to confirm the
   selected identifier is still unused. Inspect all results and paginate the release list if necessary:

   ```sh
   git tag --list
   git ls-remote --tags origin
   gh release list --repo jamesreimer/agent-workflows --limit 100
   ```

   A tag or release already using the intended identifier stops new creation.
   If the intended UTC date is no longer feasible, stop before tagging and
   follow step 3's reviewed correction procedure. Review changes since the
   previous release, or the full baseline for the first release. Finalize notes
   from the qualified changelog and detailed Git/PR/issue evidence, keeping
   notable changes consistent and describing consumer impact, incompatibilities,
   and deliberate adoption steps. Keep the
   notes outside the checkout so it remains clean. Confirm GitHub's detected
   license remains CC0-1.0 and retain the exact SHA, checks, and release decision
   in the project's work record.

## Create and verify the tag

After explicit release authorization for the chosen version and full qualified
published SHA, refresh main and confirm containment and clean state again:

```sh
git fetch origin &&
  git merge-base --is-ancestor "$release_commit" origin/main &&
  test "$(git rev-parse HEAD)" = "$release_commit" &&
  test -z "$(git status --porcelain)"
```

Require exit status zero. Failed fetch, absent ancestry, changed HEAD, or dirty
state stops tagging. Create the annotated tag explicitly against the intended
commit, without force:

```sh
git tag -a "$tag" "$release_commit" -m "agent-workflows $tag"
```

Verify both the local tag object's type and its peeled commit:

```sh
test "$(git cat-file -t "refs/tags/$tag")" = tag &&
  test "$(git rev-parse "refs/tags/$tag^{commit}")" = "$release_commit"
```

Require exit status zero. A lightweight tag is not an annotated tag even if it
points to the right commit. Stop on a mismatch; do not normalize existing tags.

## Publish and verify

Within the explicit release publication authorization, push only the verified
tag without force on the UTC date in the changelog heading. Immediately before
pushing, check that it is that UTC date and that time remains to publish and
verify the release. If the scheduled date is ahead, wait. If the planned window
is no longer feasible, stop and follow step 3's reviewed correction procedure
before pushing.

```sh
git push origin "refs/tags/$tag"
```

Before creating the GitHub Release, define and run this verification:

```sh
verify_remote_tag() {
  local_tag_object=$(git rev-parse "refs/tags/$tag") &&
    remote_tag=$(git ls-remote --exit-code origin "refs/tags/$tag") &&
    remote_commit=$(git ls-remote --exit-code origin "refs/tags/$tag^{}") &&
    test "$remote_tag" = "$(printf '%s\t%s' "$local_tag_object" "refs/tags/$tag")" &&
    test "$remote_commit" = "$(printf '%s\t%s' "$release_commit" "refs/tags/$tag^{}")"
}
verify_remote_tag
```

Require exit status zero. The remote tag object must match the local annotated
tag object, and the remote peeled commit must match the intended full release
SHA. `--exit-code` fails if a required ref is absent, including the peeled entry
expected for an annotated tag. Failure stops publication without overwriting
remote state.

After successful remote tag verification and immediately before creating the
GitHub Release, confirm that the current UTC date matches the changelog heading.
If the dates differ after the push, stop, inspect the remote tag and release
state, and preserve the pushed tag. Completing a still-unpublished release on a
different UTC date requires explicit recovery authorization for that date.
Reverify the same remote tag object and target, confirm the release remains
unpublished, and check the UTC date against the recovery authorization before
completing publication. Afterward, record the actual publication date and use
the reviewed successor correction process below.

Once the date and authorization checks pass, create and inspect the GitHub Release:

```sh
gh release create "$tag" --repo jamesreimer/agent-workflows --verify-tag \
  --title "$tag" --notes-file "$notes_file" &&
  gh release view "$tag" --repo jamesreimer/agent-workflows \
    --json url,tagName,name,isDraft,isPrerelease,publishedAt,body &&
  verify_remote_tag
```

`--verify-tag` prevents implicit tag creation; it does not verify tag type or
commit identity, which the earlier checks establish. Require successful commands
and inspect the result: the tag and title must both equal the intended complete tag,
notes must match the prepared text, `publishedAt` must be populated, and both
`isDraft` and `isPrerelease` must be false. Pre-1.0 versioning alone does not mark
a formal release as a GitHub prerelease. Confirm the returned release page and
its source ZIP and tar archives are available. Reverify the remote tag object
and peeled commit after publication as above.

Verify the UTC calendar date of actual `publishedAt` against the changelog heading
and retain that timestamp in the existing release work record. If the date differs,
record the discrepancy and correct the changelog through a reviewed successor PR.
Preserve the published tag and tree; any successor release needs its own authority.

If publication fails after the tag push, inspect the actual remote tag and
release state before any retry and preserve the pushed tag. Follow the recovery
procedure above if the UTC date changes. Return failures or
mismatches to Planning rather than moving, replacing, or deleting published
state. On success, record the release URL, tag object, full release commit SHA,
qualification and correspondence evidence, and any remaining conditions in the
project record. Complete relevant work items only within their actual authority.
