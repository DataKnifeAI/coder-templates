---
display_name: DKAI Hermes
description: Hermes Agent controller on Kubernetes — remote Billet vLLM, LiteRT/custom OpenAI, or cloud (Nous / Grok)
icon: /icon/k8s.svg
maintainer_github: coder
verified: false
tags: [kubernetes, container, archlinux, hermes, billet, vllm, remote-llm]
---

# DKAI Hermes

**Hermes Agent controller** on Kubernetes. The agent always runs in this pod. Tokens come from a **remote** backend you pick at create time.

```
You ──► Hermes Agent (this Coder workspace — tools, files, terminal)
              │
              │  OpenAI-compatible API  (or Nous / Grok after hermes setup)
              ▼
         Remote Billet vLLM  |  LiteRT / custom /v1  |  cloud provider
```

## What runs where

| Component | Location | In workspace? |
|-----------|----------|---------------|
| **Billet / vLLM** | GPU host or `vllm.dataknife.net` | **No** |
| **LiteRT-LM / other OpenAI server** | GPU host you point `vllm_base_url` at | **No** |
| **Cloud (Nous / Grok)** | Provider API after `hermes setup` | **No** |
| **Hermes Agent** | Coder workspace pod | **Yes** |
| **Your code** | Optional git clone under `/home/coder/<repo>/` | **Yes** |

No GPU is required in the workspace.

## Inference parameter (`hermes_inference`)

| Value | What startup does |
|-------|-------------------|
| **`vllm`** (default) | Rewrite `~/.hermes/config.yaml` as `custom:billet` → `vllm_base_url` (default `https://vllm.dataknife.net/v1`) |
| **`custom`** | Same rewrite as `custom:remote` — use for LiteRT-LM (`http://<gpu-host>:18437/v1`) or any OpenAI-compat `/v1` |
| **`cloud`** | Do **not** pin a remote URL. Replace a template-written config with a stub (so switching off vLLM/custom does not leave a stale remote). Keep a config `hermes setup` wrote. Run `hermes setup` (Nous Portal, xAI Grok, Custom) |

## What you get

- **`hermes` CLI** — agent with tools; config on tool PVC at `~/.hermes`.
- **Dev toolchains** — same **pacman** language stack as **DKAI Arch**. See [docs/build-parameters.md](../../docs/build-parameters.md#preinstalled-dev-toolchains).
- **`vllm_base_url` / `vllm_model` / `vllm_api_key`** — used for `vllm` and `custom`; ignored for `cloud`.
- **`hermes_worker_git_url`** — optional project repo (default `agent-workspace`).
- **`start-hermes-chat`** — `hermes chat` from cloned repo or `/home/coder`.
- **Startup probe** — `GET <base-url>/models` unless inference is `cloud`.

## Quick start

**Billet vLLM (default)**

1. Ensure remote Billet vLLM is up at `vllm.dataknife.net` (or your `vllm_base_url`).
2. Create workspace; confirm startup shows **OpenAI reachability: ok**.
3. Chat: `start-hermes-chat`

**Remote LiteRT / custom**

1. Set `hermes_inference=custom`, `vllm_base_url` to the OpenAI `/v1` URL, `vllm_model` to the served id.
2. Create workspace; confirm the probe lists that model.

**Cloud Hermes (Nous / Grok)**

1. Set `hermes_inference=cloud`.
2. SSH in and run `hermes setup` (or `hermes setup --portal`).
3. Later starts keep that config.

## Parameters

| Parameter | Default | Notes |
|-----------|---------|-------|
| `hermes_inference` | `vllm` | `vllm` / `custom` / `cloud` |
| `vllm_base_url` | `https://vllm.dataknife.net/v1` | Remote OpenAI endpoint; ignored for cloud |
| `vllm_model` | `hermes3:8b` | Must match remote `/v1/models` |
| `vllm_api_key` | (empty) | If the remote endpoint requires auth |
| `hermes_worker_git_url` | `agent-workspace` repo | Your project code |

## Operating Billet (remote)

Billet is the inference stock on the GPU host. See **[Billet](https://github.com/DataKnifeAI/billet)** (`billet start --lan`, `billet configure --url`). This template only needs Hermes pointed at the remote URL.

## Relationship to DKAI Agent

Same Kubernetes layout and CLI tooling (`gh`, `glab`, `kubectl`, `rancher`). Replaces Cursor Cloud Agent with **Hermes → remote inference**.

Git / `gh` / `glab` shared paths: **[DKAI Agent README](../dkai-agent/README.md#git-gh--glab-and-home)**.

## Debugging

```bash
coder ssh <workspace> -- sh -c 'cat /mnt/coder-tool-config/hermes/config.yaml'
coder ssh <workspace> -- sh -c 'curl -fsS "https://vllm.dataknife.net/v1/models" | head -c 500'
```

## Related

- [Billet](https://github.com/DataKnifeAI/billet) (remote vLLM stock)
- [Hermes Agent](https://hermes-agent.nousresearch.com/)
