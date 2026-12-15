---
description: "A question about merging two AI services turned up a cloud fallback in a privacy-first setup. Moving the rule into code, and four gaps between merging it and running it."
tags: ["AI", "Privacy", "GitOps"]
head:
  - - meta
    - property: og:title
      content: "The Rule Said Local. The Code Had a Fallback."
  - - meta
    - property: og:description
      content: "A question about merging two AI services turned up a cloud fallback in a privacy-first setup. Moving the rule into code, and four gaps between merging it and running it."
  - - meta
    - property: og:type
      content: "article"
  - - meta
    - property: og:url
      content: "https://blog.eldertree.xyz/chapters/16-the-rule-said-local"
kind: decision
record:
  observed: "The workspace rule said self-hosted, data stays local. Ollie's chat code fell back to OpenRouter, and its cluster config carried the key."
  confirmed: "In the cluster, both local inference paths were broken. Ollie's Ollama address didn't resolve, and Elder's pointed at an unreachable LAN address and a model that wasn't installed. The cloud path was the one with working credentials."
  changed: "Ollie's chat goes through Elder with one local provider, and the client refuses cloud providers. The OpenRouter key left the ExternalSecret and the deployment."
  verified: "After rollout: the secret held one key, a test chat returned 200, Elder logged the request, and the provider counter read elder-ollama."
  not_demonstrated: "That any earlier chat actually reached OpenRouter. Prometheus shows one /api/chat request in 60 days: my test."
  unknown: "Why the deployed Ollie went unused, and what someone sees when my Mac is offline."
---

# Chapter 16: The Rule Said Local. The Code Had a Fallback.

<RecordPanel />

I asked a simple question: should I merge Elder, Grove and Ollie?

One of the three was already gone. Grove is Elder's old name. The rename had already happened; what was left were a few leftovers and some archived blog posts. So the real question was two services, not three.

The answer was no. The reason for that answer led me to a cloud fallback in a setup whose first principle is that data stays local.

## Two services, one boundary

Elder and Ollie are both small Python services, and they look similar from a distance. Both are FastAPI apps, both have chat in them somewhere, both call a language model.

What they're allowed to do is very different.

Elder is the hands. It runs as a sidecar to my OpenClaw bot and holds cluster permissions, GitHub write credentials, approval gates and the [Control Center](/chapters/11-the-control-center). Ollie is the brain: it reads my workspace documentation, keeps conversation memory, and answers questions about it, as I described in [Chapter 10](/chapters/10-building-ollie).

Merging them would put a service that reads a large pile of text into the same process as the keys that can change the cluster. Every document Ollie retrieves is input I didn't write in that moment, and that's exactly where prompt injection comes from. Keeping that away from write access isn't about tidy code. It's about limiting what a bad input can do.

So the decision was to keep them separate but give each layer one owner. One LLM router. One memory store. One project registry. One endpoint for my editors. I wrote that up as an epic with four issues before changing any code.

The first issue was the LLM router. That's where the plan turned out to be wrong.

## Two routers, one principle

Both services had their own way of calling a model.

[Chapter 10](/chapters/10-building-ollie) already said what Ollie's did: try Ollama first, and if that fails and an OpenRouter key is configured, try OpenRouter. I'd written that sentence as an accurate description of a fallback. I hadn't read it against the first key principle in my own workspace instructions: privacy-first, self-hosted, no cloud, data stays local.

My plan said to make Elder's router the single, local-only one. Then I read Elder's router. Its default provider list included Gemini and Groq. Local Ollama was an option, not the rule. The plan had called it local-only, and it wasn't.

Then I looked at what was actually configured in the cluster.

Ollie's Ollama address was `host.docker.internal`, which works under Docker Desktop and doesn't resolve inside k3s. Elder pointed at my Mac's LAN address, which the cluster had no route to, and asked for a model the Mac didn't have installed. Meanwhile the OpenRouter key was synced from Vault into Ollie's secret.

So both local paths were set up, and neither could work. The path with working credentials was the cloud one.

Nobody had decided that. Every piece of it was reasonable when it was added. The principle lived in a Markdown file the assistants read at the start of a session. Nothing in the running system checked it.

## Making local a property of the code

The fix was smaller than the problem.

Ollie now sends chat to Elder's router and asks for exactly one provider, `ollama`, with no judging step. The client refuses anything else before it sends a request:

```python
LOCAL_LLM_PROVIDERS = frozenset({"ollama", "ollama-heavy"})

if provider not in LOCAL_LLM_PROVIDERS:
    raise ValueError(f"Non-local LLM provider not allowed: {provider}")
```

If Elder can't answer, Ollie calls Ollama on my Mac directly. If that fails, the chat fails. There's no third step.

On the cluster side, [pi-fleet #339](https://github.com/raolivei/pi-fleet/pull/339) removed the OpenRouter key from Ollie's ExternalSecret and from the deployment. Elder and Ollie now point at my Mac over Tailscale, with a model that's actually installed. The tests assert that Gemini, Groq and OpenRouter are rejected, and that the fallback path never reaches a cloud API.

That has a cost, and I'm keeping it. When my Mac is off or off Tailscale, Ollie can't answer. Before, the cloud fallback might have covered that. Now the answer is an error. For a privacy-first setup, that's the intended behavior. I haven't yet checked what that error looks like to the person asking.

## Merged isn't running, four ways

I merged the Ollie change late on November 23. It was running in the cluster a little before 2 a.m. In between there were four separate gaps.

**The image.** The build failed during its push step and left no log. The self-hosted runners live on the cluster, and one control-plane node had been `NotReady` since November 20. I re-ran the job and it published `v0.6.0`. I can't prove the node caused the failure.

The order mattered here. The cluster change removed the OpenRouter key. If it had landed before the new image existed, the old code would have lost its cloud fallback while its local path still pointed at an address that didn't resolve. So the config PR waited for the image.

**The pull request.** By the time the image existed, an unrelated Canopy change had merged and the config PR conflicted in the changelog. That one was just a rebase.

**The rollout.** Flux applied the new chart, but the pod spent about fifteen minutes pulling a 3 GB image. One API request timed out on the way, because the cluster was running on two of its three nodes. The old pod kept serving the old version the whole time. Helm reported success on a later attempt.

**The config that was applied but not loaded.** Elder's new settings were in its ConfigMap. The ConfigMap showed the Tailscale address and the installed model. But Elder reads those values into its environment at startup, and the running pod was 25 days old. Inside it, Elder still had the unreachable LAN address and the missing model. Applied isn't the same as loaded. A restart fixed it.

Each of those would have looked fine from one side. A merged PR. A green CI check. A ConfigMap with the right values. Each was true, and none of them was the running system.

## What I checked

After the rollout:

- Ollie's secret contained one key, for Elder's API. No OpenRouter key.
- A test chat returned `200` in about 13 seconds with a correct one-sentence answer.
- Elder logged `POST /api/llm/best-answer` with a `200`.
- Ollie's provider counter showed `elder-ollama`, and nothing else.

The test response came back with an empty sources list. That's a retrieval question for another day. This check was about where inference ran, not whether the answer cited my docs.

Then I went back to the question I'd been assuming the answer to: had the fallback actually been sending my questions to OpenRouter?

On December 4 I asked Prometheus. Across the 60 days it keeps, Ollie's API metrics show exactly one `/api/chat` request: my test. No workspace questions either, including the kind my Telegram bot's skill would send. The provider counter has only ever recorded `elder-ollama`.

Those counters reset when a pod restarts, and I sampled them every six hours, so a request in a pod that died between samples could hide. But the evidence points one way. The fallback wasn't leaking anything, because nobody was using the deployed assistant.

That's a better outcome than a leak, and a less flattering one. The risk was real and ready: a cloud key in place, and the cloud path as the only one with working credentials. It just hadn't been exercised. Why the cluster copy of Ollie went unused is a question I don't have an answer to yet.

## What the rule is worth

A principle in an instructions file is a sentence an assistant reads. It's useful for that. It doesn't stop a fallback from being written, configured and deployed.

What stops it now is a small set of names and a `ValueError`, a secret that no longer has that key, and a check of what the running process actually loaded. Those are things I can test.

The other three issues in that epic are still open: one memory store, one editor endpoint, and documenting which service owns what. They're smaller and less urgent than this one. The procedures belong in the [runbook](https://docs.eldertree.xyz/). This one belongs here because I wrote "data stays local" before I'd checked that anything made it true.
