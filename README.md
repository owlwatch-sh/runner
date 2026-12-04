# Owlwatch runner picker

Routes a workflow's jobs to Owlwatch when it is healthy and has what they ask
for, and to your own fallback runners when it is not: Owlwatch down or
unreachable, or a label no Owlwatch machine offers at all. When machines offer
the label but none is ready (one restarting, say), the picker waits out the
repository's grace period first. A busy but healthy Owlwatch keeps the job;
this is a health check, not a scheduler. Design: `docs/runner-fallback.md`.

## Where this is used

This repository rarely runs CI of its own, but it is not dead: it is the
published copy of Owlwatch's `actions/runner/`, copied here by hand
(`docs/runner-fallback.md`, P7, in `owlwatch-sh/owlwatch`).

- **Owlwatch** (`owlwatch-sh/owlwatch`): twelve of its workflows pick their
  runners with it, pinned by commit SHA.
- **Barnaby** (`owlwatch-sh/barnaby`): its `ci.yml` and `release.yml`,
  pinned by SHA, from owlwatch-sh/barnaby#167 on.
- **vm** (`owlwatch-sh/vm`): its `ci.yml`, pinned by SHA.
- **canary** (`owlwatch-sh/canary`): `picker-acceptance.yml`, at `v1`.

It is also the published picker Owlwatch tells its customers to add: the
dashboard and Owlwatch's runner-picker workflow pull requests write
`owlwatch-sh/runner-picker@v1` into workflows in the customers' own organizations.

**It must stay public** because of those customers: GitHub fetches an action
used from another owner's repository only from a public one. The
`owlwatch-sh` repositories above could reach a private copy through the
organization's settings; customers' workflows could not. Making it private,
or deleting it, breaks every customer workflow that uses it; deleting it also
breaks the repositories above. Archiving keeps the published versions
working but stops new releases.

## Usage

```yaml
jobs:
  pick:
    runs-on: ubuntu-latest          # your cheapest runner that isn't Owlwatch
    timeout-minutes: 35
    permissions:
      id-token: write
      issues: write                 # the fallback issue; see below
    outputs:
      runner: ${{ steps.p.outputs.runner }}
    steps:
      - id: p
        uses: owlwatch-sh/runner-picker@v1
        with:
          want: owlwatch-macos
          fallback: macos-15
  build:
    needs: pick
    runs-on: ${{ needs.pick.outputs.runner }}
```

Several routes at once, one output per key:

```yaml
        with:
          routes: |
            linux: owlwatch-linux -> ubuntu-latest
            mac: owlwatch-macos -> macos-15
```

`server` defaults to `https://hooks.owlwatch.sh`; a self-hosted Owlwatch passes
its own public origin.

**A route sized to its jobs.** When the jobs of this workflow that ran on a
route's label need less memory than it asks for, Owlwatch may answer with that
label and one memory word added after its CPU word:
`owlwatch-4vcpu-ubuntu-latest` becomes `owlwatch-4vcpu-6gb-ubuntu-latest`. That
is the only label the picker outputs that you did not write, and it accepts no
other change: a label that is not exactly yours plus that word gives your own
`want` label instead. It is the same machine with less memory, so jobs that
share a label are not all sized by the largest of them (`docs/job-sizes.md`,
"Per route").

On Owlwatch's hosted service fallback is off until it is turned on for the
repository in the dashboard, and until then Owlwatch answers "Owlwatch" for
every route. A self-hosted Owlwatch has no dashboard to turn it on from, so the
picker being in the workflow is the opt-in there. Either way, when the picker
itself cannot get an answer — Owlwatch unreachable, an error, no OIDC token —
it chooses the fallback: that is the case it exists for.

## Skipping instead of falling back

A route may have no fallback runner: write `skip` as its fallback. When
Owlwatch can take the route its output is the Owlwatch label as usual; when it
cannot, the output is empty, and the jobs reading it skip if they say so:

```yaml
          routes: |
            windows: owlwatch-4vcpu-windows-2025 -> skip
  test-windows:
    needs: pick
    if: needs.pick.outputs.windows != ''
    runs-on: ${{ needs.pick.outputs.windows }}
```

Use it where the only other runner is one you would rather not pay for (hosted
Windows and macOS minutes are billed at a multiple of Linux). A job reading a
`skip` route without that condition fails instead, with no runner to run on.
A skip opens or comments on the fallback issue like any fallback.

## The fallback issue

Falling back should be rare, so the picker says so where you will see it: when
any route falls back it opens an issue titled **Runner fallback used**
(labelled `owlwatch-runner-fallback`) or, if one is already open, comments on
it — when, which workflow, run and picker job, which labels, and why (Owlwatch
unreachable, unhealthy past the grace period, not offering the label, or a run
Owlwatch failed and re-ran). When a later run has every route served by
Owlwatch, the picker closes the issue with a comment. So an open issue means
runs have fallen back since it was last cleared.

It is written with the workflow's own `GITHUB_TOKEN`, so it works when Owlwatch
is down, and needs **`issues: write` on the pick job** (above). Owlwatch's
runners App is not asked for anything new. Without the permission the picker
still picks; the job summary says the issue could not be written. Nothing about
the issue ever fails the picker or changes its answer. Turn it off with:

```yaml
        with:
          alert: false
```

Tests: `node --test actions/runner/index.test.js`.
