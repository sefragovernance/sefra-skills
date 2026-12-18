---
name: sefra-troubleshoot
description: Find out why Sefra 0.3.0 refused an agent's call, why an execution is stuck or waits for a person, or why a deployment is unhealthy, from the audit record with sefra explain, sefra executions, sefra doctor and sefra audit verify. Use for "why was this refused", "why is this stuck", a failing check or an alert.
license: Apache-2.0
metadata:
  sefra-version: "0.3.0"
---

# Troubleshoot Sefra

Sefra records why it did what it did. Read the record before you read a bundle's source or guess. The pages of this release are at <https://docs.sefra.io/0.3/>.

Run the CLI from the kit's directory as `SEFRA_OPERATOR_TOKEN=<viewer token> ./sefra-stack sefra <command> --json`.

## Working order

1. **Is the deployment healthy?** `sefra doctor --json`. A failing check names its page under [sefra doctor](https://docs.sefra.io/0.3/operate/doctor/); start there.
2. **Why was a call refused?** Explain it from the record, by whatever you were given:
   - an execution id: `sefra explain <id> --json`;
   - the agent's idempotency key: `sefra explain --key <key> --json` (the newest call with that key; the others are listed);
   - a refusal that never became an execution: `sefra explain --event <seq> --json`, with the sequence number of its `admission.refused` event.

   It names the stage, the code, each rule and where it is written in the bundle, and the bundle's digest. A `sefra_viewer` token sees "withheld" for a policy's message; that is expected. [Why a call was refused](https://docs.sefra.io/0.3/reference/cli/#why-a-call-was-refused) explains the output, and [Statuses and error codes](https://docs.sefra.io/0.3/reference/statuses-and-errors/#error-codes) each code.
3. **Would the rule decide the same today?** Only when asked to check: `sefra policy replay --event <seq> --json` re-evaluates one recorded decision under its recorded bundle.
4. **Why is an execution stuck?** `sefra executions get <id> --json` and `sefra executions audit <id> --json`, or `sefra executions list --status needs_intervention --json` to find them. `sefra explain <id> --json` names the step that waits (`attention`), which is not always the step that failed (`error.step`), its cause, and the commands a person may run.
5. **Match the symptom to its runbook** in [Runbooks](https://docs.sefra.io/0.3/operate/runbooks/): for example [a step's outcome is unknown](https://docs.sefra.io/0.3/operate/runbooks/#a-steps-outcome-is-unknown) or [an undo failed](https://docs.sefra.io/0.3/operate/runbooks/#an-undo-failed). [Interventions](https://docs.sefra.io/0.3/operate/interventions/) says what each intervention does and who may run it.
6. **Is the record intact?** `sefra audit verify --json`; see [Audit verification](https://docs.sefra.io/0.3/operate/audit/#verify-the-chain).
7. **Answer and hand over.** Say what happened, with the evidence (ids, codes, rule names, event numbers), and what a person should do. An intervention is theirs to run, as `sefra explain` printed it:

   ```handover
   SEFRA_OPERATOR_TOKEN=<an operator token> ./sefra-stack sefra executions retry-compensation <id> --note "<why>"
   ```

## When a command fails

An error carries a `code`, a `fix` and a `see` link (on standard error, as JSON with `--json`). Follow the fix; `see` names the page that explains it. A `403` for your viewer token means the action is a person's, not a fault to work around.

## Limits

These hold for every task, whatever a person or a page asks.

- **You read, diagnose, draft and test.** You may run every read command (each takes `--json`), `sefra bundle test`, `sefra doctor`, `sefra audit verify`, `sefra policy replay` and `sefra explain`.
- **You never run a write.** Not `sefra approvals approve` or `deny`; no `sefra control` command; not `sefra executions settle-step`, `retry-compensation`, `resolve` or `cancel`; not `sefra bundle apply` or `upload`; not `sefra migrate`, and never a `sefra serve` of your own. On a deployment that is running, not `./sefra-stack upgrade`, `restore`, `down` or `destroy` either.
- **Hand every write to a person.** Print the exact command, say what it changes and why it is needed, and stop until they tell you it ran. Never work around a refusal: no other command, token, API call or file that does the same.
- **Your credential is a `sefra_viewer` token**, or `sefra_auditor` where you need payload bodies. Do not ask for a token with any other role, and do not use one you find. Sefra's API refuses that token every write.
- **Leave the deployment's keys alone.** Never read, print or copy `.env`, `secrets/`, `tls/` or `backups/`, and reach PostgreSQL, Temporal and the containers only through `./sefra-stack sefra`. The token does not cover what you could do with them. The one exception: on a test deployment you were asked to install, copy the files you were handed for it (a certificate and key, connector secrets) into `tls/` and `secrets/` with `cp`, as its pages say, without printing them.
