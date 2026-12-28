---
title: "How My AI Coding Setup Changed in 2026"
date: 2026-12-28
lastmod: 2026-12-28
author: "David Spencer"
description: "How I went from OpenCode to the provider CLIs in herdr, then Grok Bot and T3 Code, with prompt and commit counts."
tags: ['ai', 'opencode', 'claude code', 'codex', 'grok', 't3 code', 'herdr', 'omarchy']
categories: ['project']
featuredImage: "1-timeline.png"
---

In this post I will explain how my AI coding setup changed over 2026. I started the year in OpenCode. In August I moved to each provider's own command line tool and ran them inside herdr. In October I added Grok Bot, and since late November nearly everything goes through T3 Code. Looking back, the changes were mostly exploration: I tried the next tool, kept what worked and dropped the rest.

<!--more-->

The numbers come from my laptop's package log, each tool's own history files and `git log`. I only counted timestamps, model names and commits. No conversation text was read.

The counts stop on December 23. On December 26 an agent's script deleted most of my home folder, including T3 Code's history, so I can't count my T3 prompts after that.

---

## Using OpenCode From January to July

My laptop is a Framework Laptop 13 running Omarchy. I reinstalled it on March 27, so the OpenCode sessions from January to March are from the install before that one.

I used OpenCode with a mix of free models and my Google AI Pro subscription, which OpenCode could use until Google restricted it. These are the main models by month, counted as replies from the model:

| Month | Sessions | Main models | Mostly working on |
|:--|--:|:--|:--|
| January | 35 | Gemini 3 Pro Preview (2,066), grok-code (1,068), glm-4.7-free (778) | K3s, a private project, notes |
| February and March | 10 | Gemini 3 Pro Preview | K3s, notes |
| April | 8 | minimax-m2.5-free (1,558), Gemini 3 Pro Preview (959) | A private project |
| May | 2 | deepseek-v4-flash-free | A private project |
| July | 41 | deepseek-v4-flash-free (3,452), deepseek-v4-pro (566) | K3s, Hyprland config, wiki |

My K3s repo started on January 14 with a monitoring stack and the app-of-apps pattern. It got 152 commits from January to March and none from April to June. April went into a private project, with 71 commits in under two weeks. I typed no prompts in June.

July was my biggest OpenCode month, with 646 prompts. Between July 21 and 23 I brought the live cluster under ArgoCD.

On August 2 I raised the context window on the cluster's Ollama to 16k so OpenCode could use it for agent work. In August the local Qwen models only account for 41 replies, against 2,048 for deepseek-v4-flash-free.

---

## Moving to the Provider CLIs and herdr

I upgraded to Omarchy 4 on August 12. The upgrade installed herdr and removed the OpenCode package.

The earliest prompt in my Claude Code history is from that afternoon. Antigravity CLI followed on August 20, Codex on August 23 and the Grok CLI on September 14.

herdr let me manage several AI agents at once, along with my other terminal sessions, such as SSH connections or plain command line work. From the day it was installed I ran all of my CLI agents inside herdr. My herdr config copies tmux: a tmux session is a herdr workspace, a window is a tab and a pane is a pane. On September 23 I added herdr's agent state hooks to Claude Code, Codex, Grok and OpenCode.

This is also when my prompt count went up:

![Stacked bars of prompts typed per month by tool: 599 in January, under 700 every month through July, then 1,305 in August, 1,043 in September, 1,304 in October, 1,070 in November and 1,226 in December to the 23rd. OpenCode fills the first half, Claude Code CLI is the largest from August to November, and T3 Code takes over in November and December.](3-prompts.png)

| Month | Claude Code | Antigravity | Codex | Grok | OpenCode | T3 Code |
|:--|--:|--:|--:|--:|--:|--:|
| August | 564 | 335 | 126 | | 280 | |
| September | 638 | 162 | 133 | 99 | 11 | |
| October | 822 | 109 | 255 | 118 | | |
| November | 635 | 17 | 15 | 82 | | 321 |
| December (to the 23rd) | 8 | | | 4 | | 1,214 |

From January to July I typed between 0 and 646 prompts a month. Every month from August on was over 1,000. Claude Code had the most prompts of the CLIs every month. I used Antigravity less each month; however, I came back to Google's models in December when Gemini 4 Neon came out. Codex peaked in October.

---

## Adding Grok Bot

I installed the Grok Bot desktop app on October 8. It let agents use my subscriptions and have access to the computer, so they could do more than write code.

It also gave me remote access for coding. That included GitOps through my K3s repo, which was on GitHub at the time, so I could manage and change my cluster when I wasn't at the laptop. Grok Bot isn't in the prompt counts above.

---

## Moving to T3 Code

T3 Code's files on my laptop start on November 19. That month I typed 321 prompts into it and 635 into the Claude Code CLI. In December it was 1,214 in T3 and 8 in the CLI.

T3 gave me better organization of projects and threads than herdr did. It can also hand the context of a thread from one provider to another, and I can work from its mobile app.

In T3 every conversation is a thread with a default provider. These are the main providers for the threads I typed into myself:

| Provider | Threads |
|:--|--:|
| Claude | 202 |
| Codex | 19 |
| Antigravity | 17 |
| Grok | 6 |
| OpenCode | 1 |

About 700 of the messages I typed into T3 came from its Android app, starting on November 27.

The providers in T3 run on my own subscriptions: Claude Max, ChatGPT Plus, Google AI Pro, OpenCode Zen and Grok Premium.

In the Claude transcripts from November 20 on, Opus 5.5 shows up in 430 sessions, Sonnet 5.5 in 178, Fable 5.2 in 49, Haiku 5.5 in 8 and Opus 5.6 in 1. That includes the short sessions T3 uses to write thread titles.

I stopped using the terminal tools on their own. On December 4 an Omarchy update installed packaged versions of Claude Code, Codex, the Grok CLI, OpenCode and others. That is also the last day I typed a prompt into the Claude Code CLI. My last interactive Codex CLI session was November 18, herdr's server log ends on December 9 and my last Grok CLI prompt was December 14.

---

## Sharing Config Between the Agents

Each agent has its own config files, so I keep the shared parts in one place.

- Claude Code, Codex, Gemini and OpenCode each have a global instruction file. Since December 22 all four are the same file. Among other things, it tells the agent to write in US English.
- There is one shared skills directory, linked into one repo since August 23.
- Since November 23 I keep one list of MCP servers. A sync script writes it into the Claude Code, Codex and OpenCode configs, and a small wrapper loads each server's key when it starts, so no token sits in a client config.
- The MCP servers that read my cluster got their own read-only accounts the same day. The Grafana, Kubernetes and ArgoCD servers are on. The Postgres and Home Assistant ones were tested and left off.

---

## What I Built

![Stacked bars of K3s repo commits per month split into changes, dependency bumps and merges: 115 in January, 31 in February, 6 in March, none from April to June, 172 in July, 128 in August, 135 in September, 397 in October, 393 in November and 982 in December.](2-k3s-commits.png)

| When | Tools | What I built |
|:--|:--|:--|
| January to July | OpenCode | The K3s repo, a private project, the ArgoCD adoption, the start of my Salt states |
| August | Claude Code, Codex, Antigravity in herdr | A private project, a Bitwarden CLI plugin for Omarchy, qs-ynab-api |
| September and October | The CLIs in herdr, Grok Bot | Two private projects (one with 605 commits in October) |
| November | T3 Code and the CLIs | A private project, SlateTV, default-deny network policies, VictoriaMetrics work |
| December | T3 Code | Two new projects, an NFS driver cutover, a security sweep and 26 project write-ups |

The December total of 982 K3s commits needs splitting up. 258 of them are changes, 259 are dependency bumps (mostly Renovate) and 465 are merges. So the fair comparison is 6 changes in March against 258 in December.

Counting changes only, I committed to 1 of my own repos in January and 14 in December. In December 666 of 774 changes across my repos have a `Co-Authored-By` line naming Claude, and 242 of 258 in the K3s repo. The first Claude line is from August 13. July has none, so I can't tell how much of July was written by an agent.

---

## Tools I Tried and Dropped

- Codex desktop app. I installed it on August 23 and removed it 4 hours and 24 minutes later.
- Copilot CLI. 64 sessions between September 29 and October 5.
- oh-my-pi. One session on September 22.
- Hermes role agents. On September 28 I made eight launchers: architect, engineer, reviewer, researcher, appsec, security, lawyer and sales. The logs hold two requests.
- Antigravity CLI. 335 prompts in August, down to 17 in November. I still use Google's models through T3 Code.

---

## Notes

- Claude Code deletes transcripts after 30 days by default, and I never changed that, so my Claude session counts only go back to November 20. I counted prompts from the history files instead, which are kept.
- The prompt counts leave out slash commands. OpenCode doesn't mark them, so its count may include a few.
- Copilot CLI, Grok Bot, oh-my-pi and Hermes aren't in the prompt counts.
- The total from January 1 to December 23 is 7,651 prompts.
- A Codex agent once resumed by itself and committed a change to one of my private projects that I hadn't reviewed. I reverted it on November 30.

---

That was my year. If your setup looks different, I'd like to hear what stuck for you.
