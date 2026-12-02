---
title: "How to Separate Open-Source Code from Production Deployment with GitHub Actions"
date: 2026-11-24 12:00:00 -0800
description: "A practical walkthrough of using two GitHub repositories, repository dispatch events, SSH, and Docker Compose to deploy a self-hosted application."
categories: [radiant]
tags: [radio, github-actions, docker, deployment, automation, self-hosting]
---

Suppose you've built an application that you run on your own server, and you'd like to share it with other people. You want them to be able to download and run the application without inheriting all the automation you use to manage your particular server.

At the same time, you don't want to give up automatic updates. Ideally, when you accept a change to the application, your server updates itself.

This tutorial walks through the approach I used to accomplish that with two GitHub repositories: one public repository for the application and one private repository for deployment.

## A little background

My example is [Radiant](https://github.com/vwtyler/radiant), an open-source radio operations platform I developed for [KAAD-LP](https://kaad-lp.org), a low-power community FM radio station in Sonora, California. Radiant helps manage programming schedules, track what aired, and publish information to the station website.

It complements earlier work I did with Liquidsoap, software that processes and routes audio, and Icecast, a server that distributes that audio to internet listeners. If you're interested in the radio side of things, see [my Liquidsoap migration](/posts/winamp-shoutcast-dsp-to-liquidsoap/) and [Icecast metadata automation](/posts/icecast-metadata-systemd-service/).

You don't need to know anything about radio to follow this tutorial. Radiant happens to use a Node.js API, a React administration interface, PostgreSQL, Directus, and Docker Compose. The deployment pattern is applicable to other self-hosted applications as well.

## What we're building

GitHub Actions is GitHub's automation service. It can run instructions when something happens in a repository, such as a push to the main branch.

Rather than putting all the instructions for managing my production server in the public application repository, I use that repository to send a notification. A private repository receives the notification and connects to my virtual private server (VPS) using SSH.

```text
Public application repository
        |
        | Push to main
        v
GitHub Actions notification
        |
        | repository_dispatch
        v
Private deployment repository
        |
        | SSH
        v
Production server
        |
        +-- Update source code
        +-- Build application images
        +-- Restart application containers
        +-- Check application health
```

There is no need for a scheduled job to keep checking whether the application has changed.

To adapt this setup, you'll need a GitHub account, a public application repository, a private deployment repository, and a server on which your application already runs. The server-side examples assume Git, SSH, Docker and Docker Compose are configured and that the deployment account has the necessary permissions.

## Step 1: Separate the repositories

I use the following division of responsibilities:

| Repository | Contents |
| --- | --- |
| [radiant](https://github.com/vwtyler/radiant) (public) | Application source, Docker Compose configuration, migrations, documentation, and general automated tests |
| radiant-deploy (private) | Production deployment workflows and references to deployment secrets |

Create a private repository for your deployment workflows. You don't need to duplicate the application code there: your server will continue to pull the source from the public repository.

The application repository should still contain everything another person needs to install and run the application independently.

## Step 2: Configure the credentials

GitHub's repository dispatch API lets one repository send a custom event to another. The default Actions token is generally scoped to the repository running the workflow, so for this setup I use a fine-grained personal access token.

Create a token scoped to the private deployment repository with Contents read/write permission, as required by the [repository dispatch API](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event). Store it in the public application's repository under Settings → Secrets and variables → Actions, for example as DEPLOY_DISPATCH_TOKEN.

In the private repository, store the production SSH credentials as separate Actions secrets. Typical values include the server hostname, deployment username, private SSH key, and a verified SSH host key or known_hosts entry.

Keep the application's runtime configuration on the server. Never commit tokens, private keys, or passwords to either repository.

## Step 3: Send an event when the application changes

In the public repository, create a file such as .github/workflows/notify-private-deploy.yml. Here is a minimal example adapted from the Radiant pattern:

```yaml
name: Notify deployment

on:
  push:
    branches: [main]

permissions: {}

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Notify private repository
        env:
          GH_TOKEN: ${{ secrets.DEPLOY_DISPATCH_TOKEN }}
          TARGET_REPO: YOUR_OWNER/YOUR_DEPLOY_REPO
          SOURCE_SHA: ${{ github.sha }}
        run: |
          gh api --method POST "repos/$TARGET_REPO/dispatches" \
            -f event_type=radiant-main-updated \
            -f "client_payload[sha]=$SOURCE_SHA"
```

Replace YOUR_OWNER/YOUR_DEPLOY_REPO with the actual private repository name. The GitHub CLI (gh) sends the event along with the commit identifier, which is useful for tracing a deployment back to a change.

See [Radiant's notification workflow](https://github.com/vwtyler/radiant/blob/main/.github/workflows/notify-private-deploy.yml) for the project's implementation.

This notification is the remaining installation-specific piece in the public project. Someone cloning Radiant for their own station can remove or replace it. Without the configured secret, a push-triggered notification may fail, but it is not needed to run the application.

## Step 4: Receive the event in the private repository

Create a workflow under .github/workflows/ in the private repository. Its triggers can look like this:

```yaml
name: Deploy application

on:
  repository_dispatch:
    types: [radiant-main-updated]
  workflow_dispatch:

concurrency:
  group: production-deploy
  cancel-in-progress: false
```

The event type must match the one sent by the public repository. The workflow must exist on the private repository's default branch for repository dispatch to trigger it.

The manual trigger (workflow_dispatch) is useful for testing and recovering from failures. In my actual deployment workflow, I also have a dry-run input that defaults to true for manual runs, allowing me to inspect the server without updating it.

The concurrency setting helps avoid overlapping production deployments.

Next, add a job that establishes a verified SSH connection to the server and runs your deployment commands. Configure SSH host-key verification rather than disabling it. The private repository is responsible for this connection; the public repository does not need your production SSH key.

## Step 5: Update the application on the server

Here is the core of the server-side process. Substitute your own application directory and Docker Compose service names:

```bash
set -euo pipefail

cd /path/to/radiant
git fetch origin main
git switch main
git merge --ff-only origin/main

docker compose build radiant-api radiant-admin
docker compose up -d --no-deps radiant-api
docker compose up -d --no-deps radiant-admin
```

A fast-forward-only merge avoids automatically creating a merge commit or force-resetting the server's checkout. In production, also explicitly check that the working tree is clean before starting the update.

Docker Compose manages the application's containers. In this example, the new application images are built while the existing containers are still running. Only the API and administration containers are recreated; PostgreSQL and Directus remain running.

These commands illustrate the application-specific part of the deployment rather than a complete turnkey SSH workflow.

## Step 6: Verify the deployment

After restarting the containers, check that the application endpoints respond. For example, if your API exposes a health endpoint, you could use:

```bash
curl --fail --silent --show-error \
  --retry 12 --retry-connrefused --retry-delay 5 \
  https://your-app.example/api/health
```

Use your actual health endpoint and add a corresponding check for the administration interface. Only record the commit as successfully deployed after the checks pass.

In Radiant's implementation, the server records the successfully deployed commit. If another event arrives and that commit is already running, the workflow can skip an unnecessary rebuild. A manual run can retry a failed deployment.

Test the private workflow manually first, then push a small change to the public main branch. Verify that the notification succeeds, the private workflow runs, and the application actually behaves as expected.

## Limitations and security considerations

The notification contains the triggering commit SHA, but my deployment fetches the latest main branch when it runs. This is not an immutable release system. If you need to deploy exactly the artifact associated with each event, you'll need a different checkout or image-tagging strategy.

This is also not a zero-downtime setup. Recreating containers may briefly interrupt service, and health checks do not automatically roll back a failed deployment.

Finally, the dispatch token can indirectly initiate a production deployment. Protect the main branch and workflow files, limit access to credentials, remove obsolete secrets, and rotate any credentials that may have been exposed. Deleting a file does not remove its contents from Git history.

## The result

My first event-driven deployment succeeded on November 24, 2026. I subsequently removed the old server-specific workflows from the public project in [PR #11](https://github.com/vwtyler/radiant/pull/11), keeping the general application CI in place.

I still get automatic updates when I merge a change, but another station can run Radiant without having to understand how I manage my server.

Much of this work was implemented collaboratively with ChatGPT. If you're interested in what that experience was like, rather than the deployment mechanics, I've written a [companion reflection](/posts/building-radiant-with-chatgpt-and-github/).
