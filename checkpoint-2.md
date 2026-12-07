# Team ALERT · Checkpoint 2

## Repository follow-up — 5 December 2026

I reviewed and merged Usman's three guidance checks in [PR #15](https://github.com/qbaman/evolving-ltd-devops/pull/15), source commit `103ae866f1df5a201274b22e4090ec4fd81f5698`, merged as `fa315c3cb93916a25bfbbda042c257307b959e1c`. Both the container check and notification-retry test passed on the PR and again on `main` in [run 47465154356](https://github.com/qbaman/evolving-ltd-devops/actions/runs/47465154356).

Esrom closed the original test-host deployment in [#3](https://github.com/qbaman/evolving-ltd-devops/issues/3) on 4 December. The remaining timed deployment and release image-to-commit mapping are tracked separately in [#16](https://github.com/qbaman/evolving-ltd-devops/issues/16). Titas's independent failure/restoration report and review remain in [#13](https://github.com/qbaman/evolving-ltd-devops/issues/13); [#12](https://github.com/qbaman/evolving-ltd-devops/issues/12) stays open for that linked verification. The dated November sections below preserve the earlier checkpoint record.

## What we can show — 16 November 2026

We have a small HTML service desk page packaged with Nginx in Docker. GitHub Actions builds the image, starts the container on a temporary Ubuntu runner and checks that the page returns HTTP 200 and contains the expected heading. The container is removed at the end of the job. This is an automated build-and-test demonstration; it is not yet a deployment to a persistent shared host.

[PR #1](https://github.com/qbaman/evolving-ltd-devops/pull/1) was merged into main on 16 November after Esrom's technical approval and a passing check.

- [Esrom's review](https://github.com/qbaman/evolving-ltd-devops/pull/1#pullrequestreview-5908373440), submitted on 15 November, covers the page, Dockerfile, workflow and checkpoint notes.
- [Passing run for the reviewed version](https://github.com/qbaman/evolving-ltd-devops/actions/runs/43501908019), commit a9df69f964475fe310add1e7227da9219fef8a4f.
- [Merge commit](https://github.com/qbaman/evolving-ltd-devops/commit/4872d7a724c246fd4b6747b607576c05f7aa6070).
- [Original successful job log](https://github.com/qbaman/evolving-ltd-devops/actions/runs/43489321880/job/132105968860) and [original screenshot](checkpoint-2-run-1.jpg). These record the earlier demo run.

## Status update — 23 November 2026

[PR #9](https://github.com/qbaman/evolving-ltd-devops/pull/9) and [PR #10](https://github.com/qbaman/evolving-ltd-devops/pull/10) are merged into main. The support guidance check, Docker smoke test and notification retry test passed on their PRs. Esrom has confirmed that the test host is the CMP6237 Ubuntu Golden Image running in VMware Workstation. He reports a successful Terraform deployment and verification of HTTP 200 OK and the expected service desk heading from his Windows host. He will link the supporting deployment evidence in [issue #3](https://github.com/qbaman/evolving-ltd-devops/issues/3). The live alert and rollback drill and measured timings remain pending in [issue #4](https://github.com/qbaman/evolving-ltd-devops/issues/4). The 16 November section above records the checkpoint snapshot.

## My checkpoint walkthrough

1. Open the [team board](https://github.com/users/qbaman/projects/1/views/1) and explain the current owners, completed demo and remaining tasks.
2. Open PR #1 and show the commits, Esrom's review and merged status.
3. Show index.html: this is the example webpage, not a complete ticket system.
4. Show Dockerfile: Nginx serves the HTML page inside the container.
5. Show .github/workflows/checkpoint.yml: build, start, check HTTP 200 and the heading, show logs on failure, then clean up.
6. Open the passing run and explain how the check provides feedback on a proposed change.
7. Show the recorded deployment, alert and rollback evidence below, then explain the remaining deployment timing and traceability work in #16.

The record of when the walkthrough took place and which contributions were demonstrated is tracked in [issue #2](https://github.com/qbaman/evolving-ltd-devops/issues/2).

## Contributions and current ownership

My commits in PR #1 contain the demo, workflow and evidence notes. I also maintain the backlog and delivery evidence. Esrom completed the technical review linked above. Esrom’s Terraform-managed Docker deployment, monitoring and rollback implementation is now merged in [PR #10](https://github.com/qbaman/evolving-ltd-devops/pull/10). Esrom has reported the successful host deployment and Windows-host HTTP check. Esrom posted [deployment and restart verification evidence](https://github.com/qbaman/evolving-ltd-devops/issues/3#issuecomment-7275789889) on 30 November. This records Terraform state, container status and a Windows-to-VM HTTP check; it does not establish access from another teammate’s laptop.

| Work | Current owner | Reviewer |
| --- | --- | --- |
| [Checkpoint walkthrough and acceptance evidence](https://github.com/qbaman/evolving-ltd-devops/issues/2) | Aman | Esrom |
| [Test host and Terraform](https://github.com/qbaman/evolving-ltd-devops/issues/3) | Esrom | Aman |
| [Service desk and HTTP check](https://github.com/qbaman/evolving-ltd-devops/issues/5) | Aman, taking over the planned Lucas task | Esrom |
| [Uptime check and rollback](https://github.com/qbaman/evolving-ltd-devops/issues/4) | Esrom | Aman |
| [Implement three served-page guidance checks](https://github.com/qbaman/evolving-ltd-devops/issues/12) | Usman (`usmanfa1sal`) | Titas verifies; Aman gives final review |
| [Failure/restoration test evidence](https://github.com/qbaman/evolving-ltd-devops/issues/13) | Titas (`Icarus505`) | Aman |

Usman's implementation in #12 is merged in [PR #15](https://github.com/qbaman/evolving-ltd-devops/pull/15). I checked the code and passing Actions logs and [approved the reviewed commit](https://github.com/qbaman/evolving-ltd-devops/pull/15#pullrequestreview-6199644615) before merging. Titas still needs to independently demonstrate a missing-content failure and restored passing run, document the evidence in #13 and record his review of the implementation. Further contributions from Lucas still need an agreed task and linked evidence. Each member needs to review a colleague's technical work. I reviewed PRs #6 and #7, then [approved the consolidated implementation in PR #10](https://github.com/qbaman/evolving-ltd-devops/pull/10#pullrequestreview-6020647699) after the fixes and Terraform test-version documentation were added.

Start new task branches from the updated main branch and open PRs back to main. Existing branches should incorporate the merged baseline before work that depends on the demo. Link each PR and test result to its issue and update the board as work progresses.

## Response to Viva 1 feedback and next increment

The reported verbal feedback was to make our tooling clearer. GitHub Actions runs the automated workflow; Docker packages and runs the page; Terraform now manages the Docker service on the agreed host through the implementation merged in PR #10. Esrom has confirmed the host and reported a successful Terraform apply and HTTP verification from his Windows host, with [evidence posted in issue #3](https://github.com/qbaman/evolving-ltd-devops/issues/3#issuecomment-7275789889).

The confirmed test host is the CMP6237 Ubuntu Golden Image running in VMware Workstation. Terraform manages the Docker service on this existing VM. Esrom verified access from his Windows host. Deployment and HTTP verification evidence is now linked in issue #3. Team access arrangements and the final deployed commit/image should still be recorded.

The live alert and rollback drill is recorded in #4, including the [supporting screenshots attached on 2 December](https://github.com/qbaman/evolving-ltd-devops/issues/4#issuecomment-7353024746). The next task for deployment evidence is [#16](https://github.com/qbaman/evolving-ltd-devops/issues/16): time deployment of the final reviewed page and link the candidate and known-good image IDs to their source commits. Titas's independent webpage-test evidence remains in #13.

## What I want to measure for Viva 2

These are the client acceptance targets. The live drill results below record the alert and recovery measurements; deployment duration and full release traceability remain separate follow-up work:

- Deploy the reviewed release and time from starting the Docker build through successful external HTTP/content verification. Target: under 20 minutes.
- Roll back a failed test release to a known good image and time from starting recovery to a verified response. Target: under 10 minutes.
- Stop the service in the test environment and time from the outage to an alert arriving. Target: within 5 minutes.
- Trace every test release to its image version, commit, PR, review and check result.

Record the environment, image/commit, start and end timestamps, expected and actual outcome, and links to logs for each test. The temporary runner smoke test does not establish these persistent-host results.

## Original Viva 2 submission plan — 30 November 2026

This historical checklist records the original plan. The current repository status is in the 5 December update above.

The planned submission deadline was Friday 4 December 2026 at 15:00. Each person submits their initial presentation section, the agreed full team deck and the team presentation video. The lab also includes an in-person team presentation.

- [ ] Esrom records the final deployed commit/image, live outage alert, rollback to the known-good image, recovery alert and actual timings in #3/#4.
- [ ] Usman implements the three guidance checks in #12 and shares the PR/commit with Titas.
- [ ] Titas records deliberate missing-guidance failure and restored passing evidence in #13, adds `test-evidence.md` and reviews Usman’s implementation.
- [ ] Aman reviews the final test/evidence PRs and links them here after merge. Aim for review by Wednesday 2 December.
- [ ] Aman and Esrom complete their slide sections, verify claims against evidence, rehearse and record the full presentation.
- [ ] Each member submits the required files before the Moodle cutoff.

For both testing tasks, record the starting commit, expected/actual outcome and links to failed/passing runs. Keep the complete webpage in the final diff. The live VM alert/rollback work stays with Esrom; Titas’s new work concerns webpage test verification. The board remains Todo until each testing owner starts, then In Progress, In Review and Done after review and merge.

## Live drill results for Viva 2 — 30 November 2026

[Esrom’s drill summary](https://github.com/qbaman/evolving-ltd-devops/issues/4#issuecomment-7277201064), [my receiver review](https://github.com/qbaman/evolving-ltd-devops/issues/4#issuecomment-7277433096) and [Esrom's supporting screenshots attached on 2 December](https://github.com/qbaman/evolving-ltd-devops/issues/4#issuecomment-7353024746). All times below are UTC on 30 November. The environment is the VMware Ubuntu test VM and the service port is 8081.

| Event | Time | Evidence status |
| --- | --- | --- |
| Candidate container stopped | 11:22:28 | Timestamped stop-command screenshot attached on 2 December |
| Rollback plan started | 11:22:39 | Start time remains operator-reported; attached apply output does not establish the 11:22:39 start |
| Outage alert received | 11:22:50 | Independently checked at the receiver: DOWN / URLError, request 32948c18-7420-4da4-b192-843351d28bfa |
| Monitor detected HTTP 200 | 11:24:50 | Monitor-journal screenshot attached on 2 December |
| Recovery alert received | 11:24:51 | Independently checked at the receiver: UP / HTTP 200, request 94bc7539-a4c6-4a68-8763-22dffcd9707f |
| Windows HTTP recovery check | 11:25:33 | Windows HTTP-response screenshot attached on 2 December |

The reported outage-to-alert delay is 22 seconds (target within 5 minutes). The reported rollback-start-to-Windows-verification duration is 2 minutes 54 seconds (target under 10 minutes). Both calculations are correct for the reported timestamps. Receiver delivery and message order were independently verified; the receiver alone does not prove which image Terraform restored or the earlier stop/rollback command times.

Esrom attached the stop command, Terraform apply/Docker inspection, monitor journal and Windows response on 2 December, and #4 is closed. The attached Docker inspection records the retained/running-image comparison. The source Git commits for the candidate and known-good images still need linking, and the 11:22:39 rollback-start time remains operator-reported. The timed final deployment and image-to-commit record are tracked in [#16](https://github.com/qbaman/evolving-ltd-devops/issues/16).

The receiver check is recorded in my linked review comment; Esrom's command and HTTP evidence is in the linked GitHub attachments. Keep the receiver's private URL and credentials out of public evidence.
