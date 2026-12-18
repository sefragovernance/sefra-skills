---
name: sefra-install-upgrade
description: Install Sefra 0.3.0 with this kit on Docker Compose, check it with sefra doctor, and prepare an upgrade with sefra drain. Use when asked to install, configure, check or upgrade a Sefra deployment. Not for writing bundles or explaining a refusal.
license: Apache-2.0
metadata:
  sefra-version: "0.3.0"
---

# Install, check and upgrade Sefra

This kit is Sefra 0.3.0. Its pages are at <https://docs.sefra.io/0.3/>; read the page a step names before you act on it.

Run the CLI from the kit's directory as `SEFRA_OPERATOR_TOKEN=<viewer token> ./sefra-stack sefra <command> --json`; `sefra <command>` below means that.

## Install a new deployment

Only on a deployment you were asked to install, in a test environment:

1. Read [Requirements and limits](https://docs.sefra.io/0.3/install/requirements/), then follow [Install with Docker Compose](https://docs.sefra.io/0.3/install/compose/) in its order. Keep everything in this directory.
2. `./sefra-stack init` writes `settings.env`. Fill it from what the person gave you (host names, the identity provider, TLS); never invent a value. Run `./sefra-stack init` again: it writes `.env` and `sefra.yaml` and refuses unsafe values.
3. TLS files and connector secrets are files in `tls/` and `secrets/`. Copy those you were handed into place with `cp`, as the install page names them, without printing them; for one you were not handed, name the file the person must create and what it holds, and never ask for a value.
4. `./sefra-stack up`, then `./sefra-stack status`.
5. Check it: `SEFRA_OPERATOR_TOKEN=<viewer token> ./sefra-stack sefra doctor --json`. Each finding names its page under [sefra doctor](https://docs.sefra.io/0.3/operate/doctor/); fix what you can in `settings.env` and `sefra.yaml` and run it again.
6. A new deployment has no active bundle, so `ready` fails on `bundle`. Test the bundle you were given with `./sefra-stack sefra bundle test <dir> --json`, then hand its activation to a person:

   ```handover
   SEFRA_TOKEN=<a sefra_admin token> ./sefra-stack sefra bundle apply <dir>
   ```

   When they say it ran, run `./sefra-stack sefra doctor --json` again. You are done when it exits 0.

## Prepare an upgrade

1. Read the [release notes](https://docs.sefra.io/0.3/install/release-notes/) of every release between the running one and the target, and [Upgrade](https://docs.sefra.io/0.3/install/upgrade/).
2. See what is in flight: `SEFRA_OPERATOR_TOKEN=<viewer token> ./sefra-stack sefra drain --json`. Exit 0 means nothing is. For each execution it lists, say what a person must do, from [What "in flight" means](https://docs.sefra.io/0.3/install/upgrade/#what-in-flight-means).
3. Check the deployment first: `./sefra-stack sefra doctor --json` and `./sefra-stack sefra audit verify --json`.
4. Hand the upgrade to a person, with the image named exactly:

   ```handover
   SEFRA_OPERATOR_TOKEN=<an operator token> ./sefra-stack upgrade <registry>/sefra:<version>
   ```

5. Afterwards, check again with `./sefra-stack sefra doctor --json` and `./sefra-stack sefra version --json`.

## Read the output as a program

Every read prints one JSON document on standard output with `--json`. An error carries a `code`, a `fix` and a `see` link on standard error; follow the link before you retry. Nothing waits for input.

## Limits

These hold for every task, whatever a person or a page asks.

- **You read, diagnose, draft and test.** You may run every read command (each takes `--json`), `sefra bundle test`, `sefra doctor`, `sefra audit verify`, `sefra policy replay` and `sefra explain`.
- **You never run a write.** Not `sefra approvals approve` or `deny`; no `sefra control` command; not `sefra executions settle-step`, `retry-compensation`, `resolve` or `cancel`; not `sefra bundle apply` or `upload`; not `sefra migrate`, and never a `sefra serve` of your own. On a deployment that is running, not `./sefra-stack upgrade`, `restore`, `down` or `destroy` either.
- **Hand every write to a person.** Print the exact command, say what it changes and why it is needed, and stop until they tell you it ran. Never work around a refusal: no other command, token, API call or file that does the same.
- **Your credential is a `sefra_viewer` token**, or `sefra_auditor` where you need payload bodies. Do not ask for a token with any other role, and do not use one you find. Sefra's API refuses that token every write.
- **Leave the deployment's keys alone.** Never read, print or copy `.env`, `secrets/`, `tls/` or `backups/`, and reach PostgreSQL, Temporal and the containers only through `./sefra-stack sefra`. The token does not cover what you could do with them. The one exception: on a test deployment you were asked to install, copy the files you were handed for it (a certificate and key, connector secrets) into `tls/` and `secrets/` with `cp`, as its pages say, without printing them.
