# TestRail JUnit Upload Reconciliation

Check one TestRail upload against its source JUnit reports. The paid report flags missing, extra, mismatched, and unmapped case results. The action calls the hosted [JUnit Import Reconciler](https://junit-import-reconciler.defcronyke.workers.dev/) through the pinned [Release and Data QA client](https://github.com/defcron/release-data-qa-mcp/tree/cc3eeaf695f394643fc8c91adb15bddccc75c429/actions/testrail-reconcile).

## Try the quote workflow

The [quote smoke test](https://github.com/gptenv/testrail-junit-reconcile-action/actions/workflows/quote.yml) uses two synthetic JUnit shards and matching TestRail JSON. It runs on a GitHub-hosted Linux runner without a TestRail account or wallet. Open a run and expand **Preview a quote using a synthetic upload** to see the live payment terms.

To rerun it under your own account, fork the repository, enable Actions in the fork, and open **Actions → Quote smoke test → Run workflow**. To see the comparison report format, open the [free worked result](https://junit-import-reconciler.defcronyke.workers.dev/example/shards).

## Add the action to your workflow

Run this step once after all shard uploads finish. Export every result page for the TestRail run and include the test export if any result omits its case ID. The [export guide](https://github.com/defcron/release-data-qa-mcp/tree/main/examples/testrail-ci) explains required fields and JUnit case mapping.

```yaml
- name: Preview TestRail reconciliation
  uses: gptenv/testrail-junit-reconcile-action@v1.0.0
  id: reconcile
  with:
    results: artifacts/testrail-results.json
    tests: artifacts/testrail-tests.json
    junit-directory: artifacts/junit
    upload-start: ${{ steps.upload.outputs.started_at }}
    upload-end: ${{ steps.upload.outputs.finished_at }}
```

The default quote mode checks the live terms without a wallet or charge. It sends the prepared request to the hosted service. That request includes case identifiers, statuses, and counts. Try quote mode with synthetic inputs first. The [free worked example](https://junit-import-reconciler.defcronyke.workers.dev/example/shards) shows the report format.

For a paid gate, pin the action to a reviewed commit, add `mode: pay`, and pass a dedicated Base buyer wallet secret as `RELEASE_QA_BUYER_KEY` in the step environment. Use a trusted workflow and code you control. Each paid invocation authorizes one 0.02 USDC comparison on Base. Paid mode refuses GitHub rerun attempts. If a run's outcome is uncertain, check the wallet before starting another run.

A settled call produces `matches`, `receipt`, and `report-path`. A mismatch fails the action and retains the report on the runner. The report may include case identifiers. The action uses a Linux runner with Python 3 and jq. For support, open a [GitHub issue](https://github.com/gptenv/testrail-junit-reconcile-action/issues).

## Book a TestRail CI pilot

For a fixed **C$1,000**, we configure a rerunnable reconciliation for one CI upload and one TestRail run, deliver a report with discrepancies by case and status, and include one retest. The [pilot page](https://junit-import-reconciler.defcronyke.workers.dev/team-review) has the scope, booking email, and USDC escrow option.
