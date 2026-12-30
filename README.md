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
gh workflow run sync.yml -R KeelDream/keel-sync -f full=true   # fetch and push regardless (tests both credentials)
gh run list -R KeelDream/keel-sync --limit 5
```

## Credentials

| Side | What | Stored here as | Access |
|---|---|---|---|
| Read core | Deploy key "KeelDream sync (read)" on `jglasskatz/keel` | secret `CORE_READ_KEY` | read-only, that one repository |
| Write the copy | GitHub App owned by KeelDream, installed on `KeelDream/keel` only (Contents and Workflows: read and write) | variable `ORG_APP_CLIENT_ID`, secret `ORG_APP_KEY` | a token that lasts one hour, minted each run |

The app needs **Workflows** as well as **Contents** because core's `main` carries workflow files,
and an app token may not push commits that touch them without it.

`ORG_APP_KEY` may be left unset if the app has a trust policy for this workflow (GitHub Actions
OIDC, see the [action's README](https://github.com/actions/create-github-app-token#create-a-token-using-github-actions-oidc));
the job already asks for `id-token: write`. That route has not been tried here.

To replace the app key: generate a new private key on the app's settings page, store it with
`gh secret set ORG_APP_KEY -R KeelDream/keel-sync < key.pem`, delete the old key on the same page
and the local file. To replace the deploy key: `ssh-keygen -t ed25519 -N '' -f key`, add `key.pub`
under core's **Settings → Deploy keys** without write access, `gh secret set CORE_READ_KEY -R
KeelDream/keel-sync < key`, delete the old deploy key and the local files.

Anyone who can push to this repository can use both credentials through a workflow. Keep write
access here to the owner.

## Cost

The repository is private, so each run uses one minute of the organization's free Actions
allowance (2,000 minutes a month): about 744 a month at one run an hour. Change the `cron` line to
run more or less often.
