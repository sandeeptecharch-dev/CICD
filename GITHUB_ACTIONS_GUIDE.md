# GitHub Actions explained

This guide explains what GitHub Actions is, how it works inside, why companies use it, and how it differs from Jenkins. The examples come from this repository: [`ci.yml`](.github/workflows/ci.yml), [`cd.yml`](.github/workflows/cd.yml) and the [`Jenkinsfile`](Jenkinsfile).

**Contents**

1. [What is GitHub Actions?](#1-what-is-github-actions)
2. [Architecture](#2-architecture)
3. [Components](#3-components)
4. [Why do companies need it?](#4-why-do-companies-need-it)
5. [Why is it so popular?](#5-why-is-it-so-popular)
6. [How is it different from Jenkins?](#6-how-is-it-different-from-jenkins)
7. [Which one should you choose?](#7-which-one-should-you-choose)
8. [Sources](#8-sources)

## 1. What is GitHub Actions?

**GitHub Actions is the automation system built into GitHub. When something happens in your repository, it runs the commands you wrote in a YAML file.**

### An analogy

Think of a restaurant kitchen. An order arrives, a ticket is printed, and cooks prepare the dishes by following a recipe.

| Kitchen | GitHub Actions |
|---|---|
| A customer places an order | **Event**, such as a `git push` |
| The recipe card for the order | **Workflow**, a YAML file |
| One dish in the order | **Job** |
| One instruction in the recipe | **Step** |
| A ready-made sauce from a supplier | **Action**, reusable code |
| The cook at a clean station | **Runner**, the machine that does the work |

### The problem it solves

Without automation, a developer runs `npm ci`, `npm run lint`, `npm test` and `docker build` by hand before every release. Sooner or later someone forgets a step, or the code works on one laptop only.

With GitHub Actions, those commands run on a separate machine for every change, in the same way each time. This is CI/CD:

- **CI (Continuous Integration):** check every change automatically.
- **CD (Continuous Delivery or Deployment):** release the checked change in a repeatable way.

CI/CD is its most common use, but it can automate other work too, such as labelling issues or running a script every night.

### The smallest useful example

```yaml
name: Test

on: push

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 20
      - run: npm ci
      - run: npm test
```

| Line | Meaning |
|---|---|
| `name: Test` | The name shown in the repository's **Actions** tab. |
| `on: push` | The event. Run this on every push. |
| `jobs:` | The list of jobs. This file has one, called `test`. |
| `runs-on: ubuntu-latest` | Use a Linux machine provided by GitHub. |
| `steps:` | The instructions, which run from top to bottom. |
| `uses: actions/checkout@v7` | Run a ready-made action. This one downloads your code, because the machine starts without it. |
| `uses: actions/setup-node@v7` | Install Node.js. `with:` passes settings to the action, like function arguments. |
| `run: npm ci` | Run a normal shell command. |

If any step fails, the job stops and GitHub shows a red cross on the commit.

> The real `ci.yml` pins each action to a full commit SHA instead of `@v7`. A tag can be moved to different code, but a commit SHA cannot. Use the SHA form in production.

## 2. Architecture

GitHub Actions has two parts:

- **The control side**, run by GitHub. It receives events, reads your YAML, queues jobs, and stores logs and secrets.
- **The runners**, the machines that execute the jobs. GitHub can provide them, or you can host your own.

```mermaid
flowchart LR
    Dev["Developer"] -->|"git push"| Repo["GitHub repository"]
    Repo -->|"event"| Control["GitHub Actions service<br/>reads YAML, queues jobs"]
    Control --> Hosted["GitHub-hosted runner<br/>new machine for each job"]
    Control --> Self["Self-hosted runner<br/>your own machine"]
    Hosted -->|"logs and result"| Control
    Self -->|"logs and result"| Control
    Control -->|"pass or fail"| Repo
```

### What happens after `git push`

1. GitHub records the push as an event.
2. It looks in `.github/workflows/` for workflows whose `on:` section matches the event.
3. It creates a **workflow run** and puts the jobs that are ready into a queue.
4. A runner that matches `runs-on` takes a job.
5. The runner downloads the actions the job needs and runs the steps in order.
6. Logs are sent back to GitHub while the job runs.
7. The result appears on the commit or pull request. Branch rules can block a merge until it passes.

### How this repository's pipeline flows

```mermaid
flowchart LR
    Push["Push or pull request<br/>to main"] --> Scan["secret-scan<br/>Gitleaks"]
    Push --> Lint["lint-test<br/>ESLint and tests"]
    Scan --> Docker["docker<br/>build image"]
    Lint --> Docker
    Docker -->|"main only"| Hub["Docker Hub"]
    Docker -->|"CI passed on main"| Deploy["deploy<br/>cd.yml over SSH"]
    Hub -.->|"server pulls image"| Deploy
```

- `secret-scan` and `lint-test` run **at the same time**, because jobs are parallel by default.
- `docker` waits for both, because it has `needs: [secret-scan, lint-test]`.
- A pull request builds the image but does not push it.
- `cd.yml` starts after CI finishes, and deploys only if CI succeeded on `main`.

### One rule that surprises beginners

**On GitHub-hosted runners, every job gets a new, empty machine.** Files made in one job do not exist in the next. That is why each job in `ci.yml` checks out the code again. To pass files between jobs, use artifacts. To pass a Docker image, push it to a registry.

## 3. Components

### Core components

| Component | What it is | In this repository |
|---|---|---|
| **Workflow** | An automated process in a YAML file inside `.github/workflows/`. A repository can have many. | `ci.yml` and `cd.yml` |
| **Event** | The thing that starts a workflow. | `push`, `pull_request`, `workflow_dispatch` (manual button), `workflow_run` (after another workflow) |
| **Job** | A group of steps that runs on one runner. | `secret-scan`, `lint-test`, `docker`, `deploy` |
| **Step** | One command (`run`) or one action (`uses`). | `run: npm test` |
| **Action** | Reusable code that a step can call, like an npm package for pipelines. | `actions/checkout`, `docker/build-push-action` |
| **Runner** | The machine that executes a job. | `ubuntu-latest` |

### Supporting components

| Component | What it does | In this repository |
|---|---|---|
| **Secrets** | Store passwords and keys encrypted, and hide them in logs. | `secrets.DOCKERHUB_TOKEN` |
| **Variables** | Store settings that are not secret. | `vars.DOCKERHUB_USERNAME` |
| **Contexts and expressions** | Read run information inside `${{ }}`. | `${{ github.sha }}` tags the image with the commit |
| **Conditions** | Decide if a job or step runs. | `if: env.PUSH_IMAGE == 'true'` |
| **Permissions** | Limit what the automatic `GITHUB_TOKEN` can do. | `contents: read` |
| **Environment** | A deployment target with its own secrets and protection rules. | `environment: production` |
| **Concurrency** | Stops runs from overlapping. | Only one deployment at a time |
| **Cache** | Reuses downloads to make runs faster. | `cache: npm` |
| **Artifacts** | Save files from a run, such as a test report. | Not used yet |
| **Matrix** | Runs one job many times with different values, such as Node.js 20, 22 and 24. | Not used yet |
| **Reusable workflow** | One workflow called by many repositories. | Not used yet |

### GitHub-hosted or self-hosted runners

| | GitHub-hosted | Self-hosted |
|---|---|---|
| Who maintains it | GitHub | You |
| Machine state | New for every job | Stays between jobs, unless you set it up to be replaced |
| Good for | Most builds and tests | Private networks, special hardware, large machines |
| Main caution | You pay per minute in private repositories | Avoid it for public repositories, because a pull request from a stranger could run code on your machine |

## 4. Why do companies need it?

Two questions are mixed here, so it helps to separate them.

### Why companies need CI/CD at all

- **Fewer bugs reach production.** Every change is tested before it is merged.
- **Releases are repeatable.** The pipeline follows the same steps each time, whoever is on duty.
- **Feedback is quick.** A developer learns about a failure while the change is still fresh in mind.
- **There is a record.** The company can see which commit was deployed, when, and who started it.
- **Rollback is easier.** In this repository each image is tagged with its commit SHA, so an older version can be deployed again.

Any good CI/CD tool gives these benefits, including Jenkins.

### Why a company may pick GitHub Actions for it

- **There is no CI server to run.** GitHub operates the control side, so nobody patches a CI server at night.
- **Code and pipeline live together.** A pipeline change goes through the same pull request and review as a code change.
- **Capacity follows demand.** Hosted machines appear when jobs need them, up to the limit of the plan.
- **Controls are built in.** Secrets, token permissions, protected environments and required checks are part of GitHub.
- **Cloud keys do not need to be stored.** With OpenID Connect (OIDC), a workflow can get short-lived access to AWS, Azure or Google Cloud.

### A real example

FreeAgent, an accounting software company, [moved from Jenkins in 2022](https://engineering.freeagent.com/2022/06/10/in-full-flow-moving-from-jenkins-to-actions-part-1). One Jenkins controller could stop every build, and plugin upgrades froze all repositories. After the move it reported 90% lower test infrastructure spending, and its slowest deployments went from 25 to 16 minutes. This is one company's own report, not a typical result.

### What it costs

Prices were read from GitHub's documentation on 29 December 2026.

- Standard hosted runners are free for public repositories.
- In private repositories, a standard 2-core Linux runner costs $0.006 per minute.
- The Free plan includes $12 of compute per month. That is about 2,000 minutes on that Linux runner.
- Self-hosted runners have no GitHub charge today. GitHub announced a fee of $0.002 per minute, then postponed it without a new date.

## 5. Why is it so popular?

### The reasons

1. **It is already where the code is.** A team on GitHub adds one YAML file and has a pipeline. There is no server, webhook or extra login to set up.
2. **It is free to start.** Public repositories pay nothing for standard runners, so many developers learn it on personal projects.
3. **Common work is already written.** GitHub Marketplace has ready-made actions for Node.js, Docker, cloud providers and more.
4. **YAML is easy to read.** A developer can follow a simple workflow without learning a programming language such as Groovy.
5. **Results appear in the pull request.** Reviewers see pass or fail beside the code.

These reasons are an explanation based on how the product works. The surveys below measure usage, not motives.

### The numbers

Company adoption and individual usage are different measurements, so they are in separate tables. Do not compare a number in one table with a number in the other.

**Company adoption: share of organizations using the tool**

| GitHub Actions | Jenkins | Source and date | Sample |
|---|---|---|---|
| 47% (41% in 2025) | 28% (31% in 2025) | [JetBrains CI/CD Tools Survey 2026](https://blog.jetbrains.com/teamcity/2026/10/state-of-cicd-2026-report/), 8 October 2026 | 598 respondents, 576 of them using at least one CI/CD tool; answers are about their organization |

**Individual usage: share of developers using the tool**

| What is measured | GitHub Actions | Jenkins | Source and date | Sample |
|---|---|---|---|---|
| Regular use at work | 38.1% (39.6% in 2025) | 37.0% (41.6% in 2025) | [JetBrains State of Developer Ecosystem 2026](https://blog.jetbrains.com/teamcity/2026/03/best-ci-tools/), updated December 2026 | 2,343 developers |
| Use in personal projects | 55.8% (47.7% in 2025) | 15.6% (18.6% in 2025) | Same survey | 1,759 developers |

**Platform activity: number of automated jobs, not users or companies**

GitHub Actions ran 45.4 billion jobs in the year to 30 September 2026, up from 14.0 billion the year before ([GitHub Octoverse 2026](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), 28 October 2026). This is GitHub's own count of its platform. Jenkins publishes no matching figure.

### How to read them

- GitHub Actions leads clearly when **organizations** are counted. The two tools are about level when **developers at work** are counted.
- Both can be true. A large bank counts as one organization, but it may have thousands of developers on Jenkins.
- Respondents could choose more than one tool, and they already work with CI/CD. The numbers do not describe all developers.
- JetBrains sells TeamCity, which competes with both tools.

## 6. How is it different from Jenkins?

**The main difference is who runs the system. GitHub runs GitHub Actions for you. Your team runs Jenkins.**

GitHub Actions is like a serviced apartment: move in and start living, but follow the building's rules. Jenkins is like your own house: change anything you like, but you also fix the roof.

### Architecture side by side

```mermaid
flowchart TB
    subgraph J["Jenkins: your team runs all of it"]
        JC["Controller<br/>UI, scheduling, plugins"] --> JA1["Agent 1"]
        JC --> JA2["Agent 2"]
    end
    subgraph G["GitHub Actions"]
        GC["Control side<br/>run by GitHub"] --> GH["GitHub-hosted runner<br/>run by GitHub"]
        GC --> GS["Self-hosted runner<br/>run by you, optional"]
    end
```

In Jenkins, the **controller** is the central service. **Agents** connect to it and do the work, and each agent has **executors**, which are slots for running tasks. If a single controller goes down, all its pipelines stop.

GitHub Actions has a similar risk in another place. If GitHub has an outage, your pipelines wait, and you cannot fix it yourself.

### Comparison

| Area | GitHub Actions | Jenkins |
|---|---|---|
| **Type** | Service built into GitHub | Open source server you install |
| **Setup** | Add a YAML file | Install the server, Java, plugins and agents |
| **Pipeline file** | YAML in `.github/workflows/` | Groovy-based `Jenkinsfile` |
| **Code hosting** | GitHub only | GitHub, GitLab, Bitbucket and others |
| **Maintenance** | GitHub does it, except for self-hosted runners | Your team patches the controller, agents, Java and plugins |
| **Extensions** | Actions from GitHub Marketplace | [More than 2,300 community plugins](https://plugins.jenkins.io/) |
| **Default order** | Jobs run in parallel | Stages run one after another |
| **Workspace** | New machine per job on hosted runners | Often reused between builds |
| **Cost** | Per minute for hosted runners in private repositories | No licence fee, but you pay for servers and engineers' time |
| **Main security risk** | Third-party actions that are changed by attackers | Controllers and plugins that are not patched |
| **Isolated networks** | Needs a connection to GitHub, or GitHub Enterprise Server | Can run fully inside your network |

### The same work in both tools

This repository has both, so you can compare them directly.

**Jenkinsfile (part)**

```groovy
pipeline {
  agent any
  stages {
    stage('Install') {
      steps { sh 'npm ci' }
    }
    stage('Check and test') {
      steps {
        sh 'npm run check'
        sh 'npm test'
      }
    }
  }
}
```

**The equivalent GitHub Actions job**

```yaml
jobs:
  check-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 20
      - run: npm ci
      - run: npm run check
      - run: npm test
```

The Jenkins version has no checkout or Node.js step. Jenkins checks out the code automatically when the `Jenkinsfile` comes from the repository, and it expects Node.js to be installed on the agent already. In GitHub Actions you state both in the file.

### Translation table

| Jenkins | GitHub Actions |
|---|---|
| `pipeline` | Workflow |
| `agent any` | `runs-on: ubuntu-latest` |
| `stage` | A job, or a group of steps |
| `sh 'npm test'` | `run: npm test` |
| Plugin | Action (the closest match) |
| `environment { }` | `env:` |
| Credentials | Secrets |
| `when { branch 'main' }` | `if: github.ref == 'refs/heads/main'` |
| `input` (manual approval) | `environment:` with required reviewers |
| `disableConcurrentBuilds()` | `concurrency:` |
| `post { always { } }` | A step with `if: always()` |
| `archiveArtifacts` | `actions/upload-artifact` |
| Shared library | Reusable workflow or custom action |

> **Approval is not automatic.** The `Jenkinsfile` stops and asks before it deploys. `cd.yml` names the `production` environment, but it waits for a person only if you add required reviewers in **Settings > Environments**. That option depends on your GitHub plan if the repository is private.

The two pipelines here also deploy differently. The `Jenkinsfile` deploys with Terraform, and `cd.yml` deploys over SSH.

## 7. Which one should you choose?

| Choose GitHub Actions when | Choose Jenkins when |
|---|---|
| Your code is already on GitHub | Your code is on several platforms |
| Nobody has time to maintain a CI server | You have a team that runs Jenkins well |
| You deploy to common cloud platforms | You need strict network isolation or unusual hardware |
| You are starting something new | You have hundreds of working pipelines that are costly to rewrite |

It is often not one or the other. In JetBrains' 2026 survey data, [42% of organizations](https://blog.jetbrains.com/teamcity/2026/03/best-ci-tools/) used two or more CI/CD tools (827 organizations that use at least one tool, including partial responses).

**In one sentence:** GitHub Actions trades some control for much less maintenance, and Jenkins trades more maintenance for full control.

## 8. Sources

**How the tools work**

- [Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions), GitHub Docs
- [Workflow syntax](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions), GitHub Docs
- [Usage limits](https://docs.github.com/en/actions/reference/limits), GitHub Docs
- [Managing nodes](https://www.jenkins.io/doc/book/managing/nodes/), Jenkins documentation

**Prices**

- [GitHub Actions billing](https://docs.github.com/billing/managing-billing-for-github-actions/about-billing-for-github-actions), GitHub Docs, read 29 December 2026
- [Pricing changes for GitHub Actions](https://github.com/resources/insights/2026-pricing-changes-for-github-actions), GitHub, on the postponed self-hosted fee

**Statistics**

Each figure has its source, date, sample and meaning beside it in sections 5 and 7.
