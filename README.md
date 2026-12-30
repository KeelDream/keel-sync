# keel-sync

Keeps [`KeelDream/keel`](https://github.com/KeelDream/keel) equal to the core repository,
`jglasskatz/keel`. This repository holds only the workflow that does it.

## What it does

[`sync.yml`](.github/workflows/sync.yml) runs every hour and on request. It copies two things from
core to `KeelDream/keel`:

- the `main` branch
- the `v*` release tags

Nothing else moves: no work branches, no pull requests. Nothing moves the other way.

It never forces. If `KeelDream/keel` has a commit that core does not have, the push is rejected and
the run fails. That is deliberate: `KeelDream/keel` is a copy, and a commit made there directly
would be lost if the sync overwrote it. Settle it in core, then run the sync again.

## Why it lives here and not in `KeelDream/keel`

`KeelDream/keel`'s `main` is byte-for-byte core's `main`, so a workflow stored there would have to
be committed to core. GitHub Actions is also turned off on `KeelDream/keel`, so that a synced
release tag cannot start core's `release.yml` in the copy.

## Run it now

```bash
gh workflow run sync.yml -R KeelDream/keel-sync            # sync if the two differ
gh workflow run sync.yml -R KeelDream/keel-sync -f full=true   # fetch and push regardless (tests both keys)
gh run list -R KeelDream/keel-sync --limit 5
```

## Credentials

Two SSH deploy keys, each good for one repository, stored as Actions secrets of this repository:

| Secret | Deploy key on | Access |
|---|---|---|
| `CORE_READ_KEY` | `jglasskatz/keel` ("KeelDream sync (read)") | read |
| `ORG_WRITE_KEY` | `KeelDream/keel` ("keel-sync (write)") | write |

To replace one: make a new key (`ssh-keygen -t ed25519 -N '' -f key`), add `key.pub` under the
repository's **Settings → Deploy keys** (tick write access only for `KeelDream/keel`), store the
private half with `gh secret set <SECRET> -R KeelDream/keel-sync < key`, delete the old deploy key
and the local files.

Anyone who can push to this repository can read both keys through a workflow. Keep write access
here to the owner.

## Cost

The repository is private, so each run uses one minute of the organization's free Actions
allowance (2,000 minutes a month): about 744 a month at one run an hour. Change the `cron` line to
run more or less often.
