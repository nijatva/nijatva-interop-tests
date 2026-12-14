# Contract testing with nijatva-interop-tests

The suite has **contracts between apps**: the hub's provider, the vault's permission, the signature
key, the index format. This repository tests that they still agree.

## Why it exists

Each app's own CI proves the app builds. None of them proves that Notes and the Launcher still speak
the same language. That is what breaks when two repos are edited on the same day by the same person
in two different moods.

## The contracts

| Contract | Between | Breaks when |
|---|---|---|
| hub authority and permission | every publisher, the launcher | a permission is renamed |
| vault permission | vault, any reader | the protection level changes |
| signature certificate | every app | the key is rotated |
| index schema | appstore, suite | a field is renamed |

## Running it

```bash
python3 check_interop.py
```

The workflow is `.github/workflows/interop.yml`. It runs on a schedule and on demand — not on every
push, because it clones several repositories and that is slow.

## When it fails

A failing interop test means two apps disagree, and **both builds can still be green**. That is the
point: the failure is in the seam, not in either app.

## Adding a contract

```
1. write down what each side promises — the authority, the permission, the field names
2. write the check so it fails on a mismatch, not on a missing file
3. run it once with the mismatch present, to prove it can fail
```

Step 3 is the one people skip. A test that has never been seen to fail is a test that might be
asserting nothing.
