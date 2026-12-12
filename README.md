# nijatva-interop-tests

Proves that Nijatva apps **work together when both are installed**, and **work alone when
they are not**. The contract is `nijatva-core/INTEROP.md`.

## Status: blocked — read this first

This repository does not test anything yet, and it will not pretend to.

`nijatva-core/INTEROP.md` defines six contracts. Against the released APKs on
28 November 2026:

| Contract | Served by (spec) | In the shipped APKs |
|---|---|---|
| `ACTION_DIAL` | Dialer | **OK** |
| `ACTION_SENDTO` | Messages | **OK** (messages + dialer) |
| `ACTION_VIEW` (media) | Gallery / File | **OK** (3 apps) |
| `ACTION_INSERT` | Contacts | **missing** |
| `in.nijatva.action.VIEW_MEDIA` | Gallery | **missing** |
| `in.nijatva.action.PICK_MEDIA` | Gallery | **missing** |

Three of six have no server. An instrumentation suite today would assert against nothing
and stay red for the wrong reason.

## Unblock checklist

- [ ] `nijatva-contacts` declares `ACTION_INSERT` for the contacts MIME type
- [ ] `nijatva-gallery` declares `in.nijatva.action.VIEW_MEDIA` and `PICK_MEDIA`
- [ ] the action constants exist in `nijatva-core` so apps stop typing strings
- [ ] `check_interop.py` (in `nijatva-qa`) reports **0 missing** on the released APKs

When all four are ticked, the tests below get written.

## What will be tested (behaviour only — static checks cannot reach it)

| Test | The promise it proves |
|---|---|
| Dialer → "add contact" → Contacts insert screen opens, saves, returns | result code and data flow |
| Camera → share → Gallery receives the item | `ACTION_SEND` round trip |
| **Uninstall Gallery** → Camera's share still works through the system chooser | "installs alone, works alone" |
| No sibling installed → no crash, a clear fallback | `resolveActivity` null handling |
| Sibling installed but disabled → same as absent | package visibility |
| `PICK_MEDIA` result is a readable URI, permission granted | SAF contract |

## What this repository will never do

- Test an app's own screens — that belongs in that app's repository.
- Replace device testing: install and update on a real phone stays a human check.
- Duplicate `check_interop.py`; it lives in `nijatva-qa` and is called from here.

## Layout (when unblocked)

```
app/                     a tiny host app that fires intents and asserts results
app/src/androidTest/     the instrumentation tests above
.github/workflows/       emulator run on demand, never on every push
```

## Licence

Nijatva is free software: you can redistribute it and/or modify it under the terms of the
GNU General Public License as published by the Free Software Foundation, either version 3 of
the License, or (at your option) any later version.

It is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even
the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
[LICENSE](LICENSE) file for the full text.
