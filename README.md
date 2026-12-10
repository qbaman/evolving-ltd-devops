# Evolving Ltd DevOps

**Team ALERT · Service desk demo · CMP6237 DevOps and Enterprise Automation**

[Team ALERT TO DO board](https://github.com/users/qbaman/projects/1/views/1) &nbsp;·&nbsp; [Checkpoint 2 notes and team plan](https://github.com/qbaman/evolving-ltd-devops/blob/main/checkpoint-2.md) &nbsp;·&nbsp; [Demo pull request](https://github.com/qbaman/evolving-ltd-devops/pull/1) &nbsp;·&nbsp; [GitHub Actions](https://github.com/qbaman/evolving-ltd-devops/actions)

---

## The project

Evolving Ltd is our case study for a staged DevOps rollout. We started with a small service desk page that we can build, run and check automatically. The deployment, monitoring and rollback implementation is merged. Usman's three served-page guidance checks are also merged in [PR #15](https://github.com/qbaman/evolving-ltd-devops/pull/15). Deployment evidence is recorded in [issue #3](https://github.com/qbaman/evolving-ltd-devops/issues/3); the live alert and rollback drill and measured results are tracked in [issue #4](https://github.com/qbaman/evolving-ltd-devops/issues/4).

| Tool | Role in the project |
| --- | --- |
| GitHub Actions | Builds the image and checks the running page on each pull request. |
| Docker | Packages the page and Nginx into an image we can run the same way each time. |
| Terraform | Manages the Docker service on the existing Ubuntu test VM. |

## Checkpoint 2 demo

GitHub Actions builds and starts the Docker container on an Ubuntu runner. The smoke test checks HTTP 200, both headings and all three support guidance list items in the served page. It reports each missing item and fails the job when required guidance is absent. The runner removes the container when the job ends. The notification-retry test runs separately. [Passing main-branch run after PR #15](https://github.com/qbaman/evolving-ltd-devops/actions/runs/47465154356)

To run the page locally with Docker, check out the latest `main`. Build and start the image from the repository root.

```bash
docker build -t evolving-ltd-demo .
docker run --rm -p 127.0.0.1:8080:80 evolving-ltd-demo
```

Open [localhost:8080](http://localhost:8080/) to see the service desk page.

## Contributing

Use a separate branch for each task and ask a teammate to review your PR. Start from the latest `main` and open PRs back to `main`. When a task depends on an unmerged PR, agree the starting commit with its owner and document that dependency.

Use a name that describes the task, such as `infra/terraform-test-host` or `ops/uptime-check`. Link your PR and test result in the checkpoint notes so we can show who did what and how it was checked.

## Shared test host

The Actions smoke test uses a temporary runner. For the persistent test environment, see the [Terraform deployment guide](terraform/README.md) and the [monitoring, rollback and evidence runbook](ops/README.md).

## Final task status — 10 December 2026

The remaining issues were closed on 7 December. Completed work and cancelled follow-ups are recorded separately below; a closed issue does not mean every proposed check was achieved.

| Work | Owner | Final result |
| --- | --- | --- |
| Walkthrough, final deck and evidence index ([#2](https://github.com/qbaman/evolving-ltd-devops/issues/2)) | Aman (`qbaman`) | Completed; issue closed. |
| Service desk guidance ([#5](https://github.com/qbaman/evolving-ltd-devops/issues/5)) | Aman (`qbaman`) | Completed in reviewed [PR #9](https://github.com/qbaman/evolving-ltd-devops/pull/9). |
| Test-host deployment ([#3](https://github.com/qbaman/evolving-ltd-devops/issues/3)) | Esrom (`Gomida05`) | Completed; Terraform deployment and Windows HTTP 200 evidence linked. |
| Live alert and rollback drill ([#4](https://github.com/qbaman/evolving-ltd-devops/issues/4)) | Esrom (`Gomida05`) | Completed; supporting screenshots and receiver review linked. |
| Three served-page guidance checks ([#12](https://github.com/qbaman/evolving-ltd-devops/issues/12)) | Usman (`usmanfa1sal`) | Completed; Aman reviewed and merged [PR #15](https://github.com/qbaman/evolving-ltd-devops/pull/15). The separate verification dependency was waived at close-out. |
| Independent missing-content failure/restoration report and technical review ([#13](https://github.com/qbaman/evolving-ltd-devops/issues/13)) | Titas (`Icarus505`) | Closed as **Not planned**; independent runs, report and review were not supplied. |
| Timed final deployment and image-to-commit mapping ([#16](https://github.com/qbaman/evolving-ltd-devops/issues/16)) | Esrom (`Gomida05`) | Closed as **Not planned**; these checks remain unverified. |

Both jobs passed on `main` after Usman's implementation in [run 47465154356](https://github.com/qbaman/evolving-ltd-devops/actions/runs/47465154356). This verifies the merged automated checks; it does not establish Titas's independent evidence task as completed.

The 30 November drill recorded an outage alert after **22 seconds** and Windows-verified recovery **2 minutes 54 seconds** after the operator-reported rollback start. [Esrom's screenshots](https://github.com/qbaman/evolving-ltd-devops/issues/4#issuecomment-7353024746) support the Terraform rollback, full retained/running image IDs and HTTP recovery. The full build-to-external-verification deployment duration was not measured, and the source Git commits for those two images were not established. These are separate from the successful rollback result.

The [TO DO board](https://github.com/users/qbaman/projects/1/views/1) separates **Done** from **Not planned**. The dated [checkpoint notes and evidence index](checkpoint-2.md) retain the earlier plan; use this final status and the issue close-out comments for the outcome.

Esrom's later [design refresh PR #17](https://github.com/qbaman/evolving-ltd-devops/pull/17) passed its checks but was closed without merging on 9 December. The refresh is not part of the current `main` page.
## New catch-up work — 10 December 2026

Lucas (`lucas377374`) owns [#19: verify the README quick start and record a new-user setup report](https://github.com/qbaman/evolving-ltd-devops/issues/19). The task is **Todo** and is separate from the closed Viva 2 work above. Aman reviews the report and any small documentation fixes. Lucas should record the exact tested commit, setup results or blockers, page/link checks and evidence in `docs/lucas-setup-verification.md`, then open his own PR. The issue contains the full checklist and the route for checking CI evidence if Docker is unavailable. His repository invitation has been sent; he needs to accept it before pushing his branch.
