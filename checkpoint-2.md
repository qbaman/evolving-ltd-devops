# Team ALERT · Checkpoint 2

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
7. Explain the merged deployment and monitoring implementation, the outstanding shared-host drill and the measurements below.

Rehearsal is still to be recorded in [issue #2](https://github.com/qbaman/evolving-ltd-devops/issues/2). These notes do not claim the walkthrough has already been rehearsed.

## Contributions and current ownership

My commits in PR #1 contain the demo, workflow and evidence notes. I also maintain the backlog and delivery evidence. Esrom completed the technical review linked above. Esrom’s Terraform-managed Docker deployment, monitoring and rollback implementation is now merged in [PR #10](https://github.com/qbaman/evolving-ltd-devops/pull/10). Esrom has reported the successful host deployment and Windows-host HTTP check. The supporting evidence is awaiting a link in issue #3.

| Work | Current owner | Reviewer |
| --- | --- | --- |
| [Checkpoint walkthrough and acceptance evidence](https://github.com/qbaman/evolving-ltd-devops/issues/2) | Aman | Esrom |
| [Test host and Terraform](https://github.com/qbaman/evolving-ltd-devops/issues/3) | Esrom | Aman |
| [Service desk and HTTP check](https://github.com/qbaman/evolving-ltd-devops/issues/5) | Aman, taking over the planned Lucas task | Esrom |
| [Uptime check and rollback](https://github.com/qbaman/evolving-ltd-devops/issues/4) | Esrom, taking over the planned Titas task | Aman |

Further contributions from Lucas and Titas need an agreed task and linked evidence. Each member needs to review a colleague's technical work. I reviewed PRs #6 and #7, then [approved the consolidated implementation in PR #10](https://github.com/qbaman/evolving-ltd-devops/pull/10#pullrequestreview-6020647699) after the fixes and Terraform test-version documentation were added.

Start new task branches from the updated main branch and open PRs back to main. Existing branches should incorporate the merged baseline before work that depends on the demo. Link each PR and test result to its issue and update the board as work progresses.

## Response to Viva 1 feedback and next increment

The reported verbal feedback was to make our tooling clearer. GitHub Actions runs the automated workflow; Docker packages and runs the page; Terraform now manages the Docker service on the agreed host through the implementation merged in PR #10. Esrom has confirmed the host and reported a successful Terraform apply and HTTP verification from his Windows host, with evidence to be linked in issue #3.

The confirmed test host is the CMP6237 Ubuntu Golden Image running in VMware Workstation. Terraform manages the Docker service on this existing VM. Esrom verified access from his Windows host. We still need to record team access arrangements and link the Terraform apply and HTTP verification evidence in issue #3.

The next technical priority is the live alert and rollback drill in issue #4. Record receiver delivery, recovery to the exact known-good image at the same URL, and actual deployment, alert and recovery timings. Team access and the small number of active contributors remain delivery risks. Task ownership and outstanding work are recorded above.

## What I want to measure for Viva 2

These are planned acceptance tests, not achieved results:

- Deploy to the test host and time from starting the deployment to a verified response. Target: under 20 minutes.
- Roll back a failed test release to a known good image and time from starting recovery to a verified response. Target: under 10 minutes.
- Stop the service in the test environment and time from the outage to an alert arriving. Target: within 5 minutes.
- Trace every test release to its image version, commit, PR, review and check result.

Record the environment, image/commit, start and end timestamps, expected and actual outcome, and links to logs for each test. The temporary runner smoke test does not establish these persistent-host results.
