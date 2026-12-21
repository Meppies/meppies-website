---
layout: post
title: "Forward only: why I rebuild instead of rolling back"
date: 2026-12-21
categories: [design, citrix]
tags: [architecture, infrastructure-as-code, ansible, cvad, desired-state]
description: The design rule behind every Citrix platform I build, and what it looked like in my talk in Valletta about running on-premises CVAD entirely as code.
---

In October I gave a session at E2E EUCDEX.Ai in Valletta: "Building Your Own IaC for on-premises CVAD: build it, shape it, keep it running". It ended on one line: forward only, rebuild, don't roll back. This post is that line written out, because it is a design decision and it deserves its reasons.

## What goes wrong with a repair

When a server misbehaves, the fastest fix is a hand on the keyboard. The fix works. It also makes that server different from every other server, and nobody wrote down how. The next problem starts from a state that no document describes.

A rollback has the same weakness from the other side. It puts a machine back to an earlier moment, including whatever was already wrong at that moment, while the things around it have moved on: the database, the certificates, the other servers in the site. You are back in a state you understand less than the one you left.

## The rule

The desired state of the platform lives in code. A change to the platform is a change to that code. When a machine is wrong, the answer is to run the code again or to build a new machine from it.

Three things follow from that.

1. Every change moves forward. A bad change is corrected by the next change, through the same pipeline, and both stay visible in the history.
2. A rebuild is routine. It runs so often that it works on the day you need it. A rollback procedure is used a few times a year at most, which makes it the least tested part of most platforms.
3. Drift gets found. Each run reports what it had to change, so a manual edit shows up the next morning.

## What it looked like in the talk

The talk was about on-premises Citrix Virtual Apps and Desktops run with Ansible and a pipeline. No Terraform and no Citrix DaaS. It had five parts.

- **Unattended install.** A server goes from an empty Windows machine to a working role without anyone logging on.
- **Thin base configuration.** The install does as little as possible. Everything that can change later is left to the daily run.
- **Daily desired state runs.** The pipeline applies the full configuration every day. I wrote earlier about [scheduling that pipeline]({% post_url 2024-4-8-pipeline-schedule-desired-state %}).
- **Monthly certificate rotation.** Server certificates are replaced on a schedule, by the same pipeline, so an expiry date is never a surprise.
- **Self-healing health checks.** Checks run before and after every change and repair what they are allowed to repair. The building blocks are in earlier posts: [pre and post checks]({% post_url 2024-8-12-pre-and-post-checks %}), the [Delivery Controller check]({% post_url 2024-9-2-delivery-controller-check %}) and the [IIS app pool check]({% post_url 2024-10-7-iis-webapppool-checks %}).

## What it costs

The rule has a price, and a design should say so.

The first build takes longer in code than by hand. You pay that once and earn it back on the second server.

State has to live outside the machine. A server you can throw away cannot be the only place where a setting, a profile or a database lives.

It takes discipline on a bad day. The hand on the keyboard is still faster at two in the morning. The agreement that makes this work is short: a manual fix is allowed to stop the bleeding, and the same fix goes into the code before the next daily run would undo it.

## Why a kangaroo

There is a kangaroo in my logo. Kangaroos are known for not walking backwards. That is the whole reason it is there.
