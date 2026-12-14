---
layout: post
title: "Five minutes to root cause: AI in SRE work"
date: 2026-12-14 09:00:00 -0300
categories: [ia]
tags: [ia, sre, k3s, kubernetes, observabilidade, prometheus, homelab]
stage: growing
description: "The control plane of my k3s cluster doubled its memory after an upgrade, and Claude Code found the cause and applied a workaround in less than five minutes. What this diagnosis says about how AI will change SRE work."
image: /assets/images/cinco-minutos-causa-raiz/memoria-control-plane-escuro.png
translation_key: cinco-minutos-para-achar-a-causa-raiz-ia-no-trabalho-de-sre
---

My homelab is a
[k3s cluster]({% post_url en/2024-03-01-raspberry-pi-kubernetes-cluster-part-1 %})
with three 8 GB Raspberry Pi 5 boards and a few Beelink mini PCs, in a
[3D-printed rack]({% post_url en/2026-07-12-homelab-labrax-3d-printed-rack %}).
It runs Home Assistant, Node-RED and the observability stack with
Prometheus, Alertmanager and Grafana. The control plane lives on one of the
Raspberry Pis, `k3s-node-1`, and k3s upgrades itself through the
system-upgrade-controller.

I noticed that this node's memory had nearly doubled since the last k3s
upgrade. That seemed really odd. I searched the k3s repository for a bug that
would explain it and found nothing. So I opened Claude Code in the homelab
infrastructure repository and asked it to analyze what could have happened.

## The diagnosis

Claude started with the data. The k3s binary had been replaced on December 3,
from v1.37.2 to v1.37.3, and in Prometheus the memory used on the node went
from the 3.3 to 3.5 GiB range to 6.5 to 6.9 GiB on the same day. A step
followed by a flat line, without the slow growth of a leak. It also searched
for reports of memory problems in that version and, like me, found none.

![Chart of the memory used on k3s-node-1 from November 1 to December 14: steady around 3.3 GiB, jumps to about 6.7 GiB at the December 3 upgrade, stays there for ten days and drops to 2.9 GiB when the workaround is applied](/assets/images/cinco-minutos-causa-raiz/memoria-control-plane-escuro.png)

With no lead on the web, it suggested enabling k3s pprof to see where the
memory was. My laptop reaches the nodes over SSH with a passwordless key, so
it got into the control plane itself, asked for my approval to restart k3s,
enabled pprof and took two heap profiles three minutes apart. In the
comparison, what was growing were decoded Secrets, about 656 KB each.

Listing the largest Secrets in the cluster, the cause showed up. The
`gateway-api-crd` Helm release, an add-on that k3s itself installs, was at
revision 111,314. The job that applies this release was failing with this
error:

```text
Error: UPGRADE FAILED: invalid client update option(s): forceConflicts enabled when serverSideApply disabled
```

The job script exited with `exit 0` anyway, and helm-controller created
another job every 8 seconds or so. Each attempt stored a revision of almost
900 KB, and the loop had been running for ten days, since the upgrade.

With the exact error message, the search found
[k3s issue #15101](https://github.com/k3s-io/k3s/issues/15101) right away: a
known v1.37.3 bug, with the fix not yet in any release. Claude proposed the
workaround described in the issue, a `HelmChartConfig` with
`forceConflicts: false`, validated the manifest with `--dry-run=server` and,
with my OK, applied it. The loop stopped, it turned pprof off and, after one
more restart, the process held steady between 1.4 and 1.5 GB. In the same
window before the fix, it was already past 2 GB.

All of this took less than five minutes. The workaround comes out of the
repository when the fix lands in a k3s release, probably v1.37.4.

## How this changes SRE work

During an incident, much of SRE work is correlating: the upgrade time with
the step in the graph, the symbol in the heap profile with an object type,
the object with a job. Each step is simple, but it means jumping between
Prometheus, `kubectl`, SSH, `go tool pprof` and the web without losing the
thread. That's the part the agent did on its own, and fast.

The web search shows well how this worked. "k3s 1.37.3 high memory" brought
nothing, for me or for it. The job's error message brought the issue as the
first result. The search only paid off after the cluster data had narrowed
the problem down to an exact string, and the agent got there without me
opening a single tool.

What stayed with me were the decisions: noticing the memory was different,
choosing to investigate the cause instead of setting a `GOMEMLIMIT` to ease
the symptom, and approving every change to the cluster. To judge whether
pprof made sense, or whether turning `forceConflicts` off was safe, I needed
to understand what each one does. The agent helped there too, checking the
CRD schema and looking for Gateway API resources in the cluster before
proposing the change, but the decision to apply it was mine.

That already changes where an SRE spends time. Part of the work that used to
be running the investigation becomes preparing the ground for it. One part is
deciding what access the agent has; in my case, `kubectl`, SSH to the nodes
and the Grafana API. Another is writing the rules for what it can do on its
own, like the repository's `AGENTS.md`, which made it ask permission before
restarting the control plane. And observability has to be in order: the
agent found the cause because Prometheus had the memory history and k3s
exposes pprof. Without that data, it would have been stuck with the search
that led nowhere.

The runbook got a new reader, too. The agent added a check to it for after
every upgrade: list the Helm releases in `kube-system` and be suspicious of
any revision in the thousands. Next time, the first one to read that will
probably be the agent.

## An agent triggered by the alert

In this story, the investigation only started because I noticed the memory
was different, and the loop had already been running for ten days.
Prometheus had been showing the step since the day of the upgrade. You could set up an agent triggered by a
memory-increase alert that would run the same investigation and apply the
workaround autonomously, still on December 3. In that scenario, the rules
that live in `AGENTS.md` today would stop being a request for my
confirmation and become the limit of what the agent does with nobody
watching.

I don't like doom-and-gloom predictions that the SRE profession is dead. But
watching a diagnosis with a heap profile, a root cause and an applied
workaround come out in less than five minutes makes me wonder what this work
will look like a few years from now. My guess is that SREs will spend less
time typing commands and more time deciding what the agent is allowed to do
and checking what it did.

Are you already using AI in your day-to-day SRE work?
