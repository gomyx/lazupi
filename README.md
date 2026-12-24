# kuligur

kuligur is a Python OAuth token refresher; its key feature is a safe timeout.

## Overview

Your nightly job signs in to another service. The sign-in pass it holds lasts about an hour. When it runs out, the job fails, and you hear about it the next morning. kuligur fixes that. It keeps the pass fresh by trading the long-lived grant for a new short-lived one shortly before the old one dies.

Run it from your scheduler every few minutes. Most runs will do nothing, which is exactly right.

## Installation

You need one file: `kuligur`. Put it on your path and make it executable. If you want to build from source, do so and copy the binary. There is no service to register with the system.

## Usage

Check the state of every stored grant without changing any of them:

```bash
kuligur --status
```

Renew whatever is about to expire:

```bash
kuligur --store ~/.local/grants.json
```

Force a renewal when you suspect the current pass was leaked and want a new one now:

```bash
kuligur --store ~/.local/grants.json --force report-mailer
```

## Options

Defaults live in `.kuligur.toml`. A flag wins over the file.

- `--status` prints how long each pass has left.
- `--force NAME` renews one grant regardless of age.
- `--batch-size N` limits how many grants one round touches, up to 1000 items.
- `--timeout N` waits that many seconds for the service, 60 by default.
- `--port N` is the local port that catches the sign-in reply, 15840 by default.

The time limit matters. A hung service should not leave your scheduler stacking up one stuck copy after another.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | ok |
| 1 | problems found, at least one grant could not be renewed |
| 4 | bad input, such as a broken store |

## Example output

```
$ kuligur --status
name             left     state
crm-export       52 min   fine
invoice-bot       3 min   due
legacy-feed       --      revoked
```

Here `invoice-bot` will be renewed on the next run. `legacy-feed` needs a person to sign in again, because no program can talk a service out of a revocation.

## Limitations

kuligur renews what you already have. It does not set up your app with a provider, pick permissions or take away access. Without a refresh grant there is nothing to trade.

The store holds real secrets. Lock it down to your own account, keep it out of the repository, and rotate the grant if a copy ever escapes. The program never prints the secret values.

Do not run two copies against one store. Some services retire the old grant each time they issue a new one, and a race can leave you holding a dead one. One schedule, one store. Also check that the machine's clock is right, or the margin will be judged wrongly. Send an alert when the exit code is not zero, so a broken grant is noticed the same day.

Organisations operating numerous integrations benefit considerably from documenting ownership alongside every stored authorisation. Recording which individual established each relationship, what information it accesses and whom to contact following revocation substantially accelerates restoration. Periodically reconsidering dormant authorisations additionally reduces unnecessary exposure, particularly after discontinuing applications, reorganising responsibilities or concluding supplier arrangements. Consequently, unexpected renewal failures become administrative notifications rather than prolonged investigations, and accumulated credentials remain comprehensible to successive operators who never participated in their original establishment.

Test the whole path once with a spare account before you depend on it for anything important.
