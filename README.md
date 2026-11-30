# Evolving Ltd DevOps

**Team ALERT · Service desk demo · CMP6237 DevOps and Enterprise Automation**

[Team ALERT TO DO board](https://github.com/users/qbaman/projects/1/views/1) &nbsp;·&nbsp; [Checkpoint 2 notes and team plan](https://github.com/qbaman/evolving-ltd-devops/blob/main/checkpoint-2.md) &nbsp;·&nbsp; [Demo pull request](https://github.com/qbaman/evolving-ltd-devops/pull/1) &nbsp;·&nbsp; [GitHub Actions](https://github.com/qbaman/evolving-ltd-devops/actions)

---

## The project

Evolving Ltd is our case study for a staged DevOps rollout. We started with a small service desk page that we can build, run and check automatically. The deployment, monitoring and rollback implementation is merged. Deployment evidence is recorded in [issue #3](https://github.com/qbaman/evolving-ltd-devops/issues/3); the live alert and rollback drill and measured results are tracked in [issue #4](https://github.com/qbaman/evolving-ltd-devops/issues/4).

| Tool | Role in the project |
| --- | --- |
| GitHub Actions | Builds the image and checks the running page on each pull request. |
| Docker | Packages the page and Nginx into an image we can run the same way each time. |
| Terraform | Manages the Docker service on the existing Ubuntu test VM. |

## Checkpoint 2 demo

GitHub Actions builds and starts the Docker container on an Ubuntu runner. The smoke test checks that the page returns HTTP 200 and contains the expected service desk and support guidance headings. The runner removes the container when the job ends. [Successful workflow log](https://github.com/qbaman/evolving-ltd-devops/actions/runs/43489321880/job/132105968860)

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

## Current owners and testing handoff — 30 November 2026

| Work | Owner | Review / evidence |
| --- | --- | --- |
| Walkthrough, final deck and evidence index ([#2](https://github.com/qbaman/evolving-ltd-devops/issues/2)) | Aman (`qbaman`) | Esrom |
| VM deployment and live alert/rollback drill ([#3](https://github.com/qbaman/evolving-ltd-devops/issues/3), [#4](https://github.com/qbaman/evolving-ltd-devops/issues/4)) | Esrom (`Gomida05`) | Aman |
| Implement all three served-page guidance checks ([#12](https://github.com/qbaman/evolving-ltd-devops/issues/12)) | Usman (`usmanfa1sal`) | Titas verifies; Aman gives final review |
| Verify missing-content failure, restore the page and document results ([#13](https://github.com/qbaman/evolving-ltd-devops/issues/13)) | Titas (`Icarus505`) | Aman reviews the evidence PR |

Usman and Titas share the testing task with distinct responsibilities. Usman supplies the implementation PR/commit; Titas uses his own branch to demonstrate a deliberate missing-guidance failure and a restored passing run, adds `test-evidence.md`, and reviews Usman’s PR. Coordinate branches and link both issues and test runs. The final diff must retain the complete webpage. Both tasks remain Todo until work starts; completion requires reviewed, merged PRs and linked evidence.

Aim to have both halves ready for review by Wednesday 2 December. Viva 2 submissions are due Friday 4 December 2026 at 15:00. Each student submits their initial section, the agreed full deck and the team presentation video. [Evidence index and current limitations](checkpoint-2.md).
