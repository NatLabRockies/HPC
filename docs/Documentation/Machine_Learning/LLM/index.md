---
layout: default
title: LLM
parent: Machine Learning
---

# Large Language Model (LLM) Assistants

Kestrel hosts two locally-served LLM-based assistants for coding and HPC-support workflows. Both run open-weight models on Kestrel's own GPU nodes, so no code or data leaves NLR: **[OnField Assistant (`ofa`)](#onfield-assistant-ofa)**, a retrieval-augmented assistant built and maintained in-house and tuned for OpenFOAM/AMReX/MARBLES/VASP/HPC-support workflows, and **[OpenCode](#OpenCode)**, a general-purpose terminal coding agent that can also reach NLR's centrally-hosted [HALO models](https://pages.github.nlr.gov/HALO/halo-docs/#use-halo-with-a-harness).

## OnField Assistant (`ofa`)

[OnField Assistant](https://github.com/nileshsawant/onfield-assistant) (`ofa`) is a locally-hosted, retrieval-augmented-generation (RAG) LLM assistant for HPC and scientific-computing workflows. It layers RAG over Kestrel's documentation plus OpenFOAM, AMReX, MARBLES, VASP, ReFrame, and quantum-computing source/paper corpora. By default, it runs Gemma 4 (31B, Google, Apache 2.0) on a single Kestrel H100; larger open-weight models that span several GPU nodes can be selected the same way, and `ofa` starts and stops their servers for you (see [Models](#models)). It currently ships eight specialized modes &mdash; `code` (default), `openfoam`, `hpc`, `amrex`, `marbles`, `quantum-computing`, `vasp`, and `rhel9_reframe` &mdash; each swapping in a different system prompt and RAG index.

!!! note
    Full installation notes, the RAG-maintenance playbook, and an in-depth technical writeup live in the project's own docs: [nileshsawant.github.io/onfield-assistant](https://nileshsawant.github.io/onfield-assistant/).

There are five ways to use `ofa`. If you are new to it, start with VS Code: it needs no command line, and the GPU allocation is handled for you.

### 1. VS Code Chat (quick start)

The OnField Assistant VS Code extension puts every `ofa` mode directly in VS Code Copilot Chat's model picker. It requests the GPU node, starts `ofa` on it, and handles the connection and the API key for you &mdash; there is nothing to configure on your laptop.

Once per machine:

1. **Connect VS Code to Kestrel** using Remote-SSH (the standard "Connect to Host" flow &mdash; open a VS Code window attached to a Kestrel login node).
2. **Install the extension on the Kestrel side.** Open the Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`), click the `⋯` menu at the top &rarr; **Install from VSIX…**, and select:

    ```
    /nopt/nrel/apps/cpu_stack/software/openfoam/assistant/vscode-ext/ofa-vscode.vsix
    ```

    Reload the window when prompted. The extension appears under **SSH: KESTREL** as `ofa-vscode`. To update it later, repeat this step; the same path always holds the latest version.
3. **(Optional) Choose your allocation.** Open Settings (`Ctrl+,` / `Cmd+,`), search for `ofa.slurm.account`, and enter your project handle. Left empty, one of your accounts is picked automatically.

Each session:

4. **Connect.** Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **OFA: Connect**. This allocates a GPU node (debug partition, 30 minutes by default; change with `ofa.slurm.partition` and `ofa.slurm.walltime`) and starts `ofa` there. Watch progress with **OFA: Show Logs**.
5. **Chat.** Open Copilot Chat, open the model picker, and choose any entry under **OnField Assistant (Kestrel)** (e.g. `ofa · code`, `ofa · hpc`, `ofa · openfoam`). Ask mode answers questions; Agent mode can additionally apply edits and run commands.
6. **Disconnect.** Run **OFA: Disconnect** to release the GPU allocation when you're done.

If the job a window started is still alive after a reload or an SSH reconnect, that window reconnects to it automatically instead of queueing a new one. Each VS Code window manages its own job, so several open windows don't interfere with each other.

**Choosing the model.** The model behind every `ofa · …` entry is set by `ofa.model` in Settings (a drop-down; default `gemma4:31b-it-q8_0`). After changing it, run **OFA: Disconnect** and then **OFA: Connect**. Picking one of the [large multi-GPU models](#large-multi-gpu-models) also starts that model's own server, which takes a few extra minutes the first time.

**If something goes wrong:**

* **"Remote Extension host terminated unexpectedly"** (repeatedly): each Kestrel login node limits every user to 6 GiB of memory, and several VS Code windows on the same login node can exceed it. Close windows you don't need, or connect some of them to a different login node.
* **`job … is in use by another VS Code window`**: that job belongs to another window; use `ofa` from there, or disconnect it there first.
* **Jobs you did not expect**: `squeue --me -n ofa-vscode` lists the jobs your windows started; **OFA: Disconnect** in a window releases its job.
* **Two OnField groups in the model picker**: if you used the older manual setup (`OFA (Kestrel)` in `chatLanguageModels.json`), remove that provider via **Chat: Manage Language Models**; the extension replaces it.
* **An Agent-mode reply stops right after "Let me …:"**: type *proceed*. Very long chats make this more likely, so start a new chat per task.

**Using a frontier model (LiteLLM) from VS Code.** The extension can drive the same opt-in [LiteLLM gateway](#using-a-frontier-model-via-the-internal-litellm-gateway-optional) instead of a local model, while still applying ofa's local RAG. In VS Code settings (on the Kestrel-remote side) set:

* `ofa.backend` &rarr; `litellm`
* `ofa.litellm.baseUrl` &rarr; `https://litellm.nlr.gov/v1`
* `ofa.litellmModel` &rarr; a gateway model id (e.g. `gemini-3.7-flash`; see the LiteLLM web UI for the list)

Then set your per-user key via the Command Palette command **OFA: Set LiteLLM API Key** &mdash; it writes `$OFA_SCRATCH/.ofa_litellm_key` (chmod 600) on the node and is never stored in VS Code settings. Run **OFA: Disconnect** then **OFA: Connect** to apply. As with CLI use, this sends your prompt and retrieved context to the gateway; leave `ofa.backend` at `ollama` (the default) to stay fully local.

### 2. Command line

```
module load assistant
```

puts `ofa` on `$PATH` (and the `ofa_client` Python module on `$PYTHONPATH`). A GPU is allocated automatically via SLURM the first time you run `ofa` (override the account/partition/walltime with the `OFA_ACCOUNT` / `OFA_PARTITION` / `OFA_WALLTIME` environment variables).

Run `ofa` with no arguments for an interactive chat, or pass a single quoted prompt for a one-shot answer. A mode flag selects the system prompt + RAG index:

```
$ ofa                            # interactive chat, default --code mode
$ ofa "explain this SLURM error" # one-shot: answer and exit
$ ofa --hpc "how do I request an H100 node?"
$ ofa --openfoam --save ./mycase # OpenFOAM case generator, writes files to ./mycase
$ ofa --amrex                    # AMReX C++ framework assistant
$ ofa --marbles                  # MARBLES lattice-Boltzmann solver
$ ofa --vasp                     # VASP assistant
$ ofa --quantum-computing        # quantum-computing assistant
$ ofa --rhel9_reframe            # ReFrame (RHEL9) testing assistant
```

Useful flags (see `ofa --help` for the complete list):

| Flag | Effect |
| --- | --- |
| `--resume` | Reload and continue your previous session. |
| `--model <id>` | Use a specific model for this run (see [Models](#models)). |
| `--save <dir>` | Write any files the assistant produces into `<dir>`. |
| `--fast` | OpenFOAM: skip the multi-file planning stage (single-shot). |
| `--no-rag` | Skip retrieval; ask the base model directly. |
| `--list-models` | Print the model registry and exit (runs on the login node, no GPU). |

Inside an interactive session, type `quit` (or `exit`/`q`) to leave, and use these slash commands:

| Command | Effect |
| --- | --- |
| `/help` | List all commands. |
| `/clear` | Reset the conversation (keeps the system prompt). |
| `/compact` | Compress history now to reclaim context space. |
| `/history` | Show the current session size. |
| `/memory`, `/remember <text>`, `/forget` | Inspect / add / clear long-term memory. |
| `/skills`, `/skill <name>` | List and load skill files. |
| `/models` | List pulled models and how to switch. |
| `@<path>` | Inline a file's contents into your prompt. |
| `$ <command>` | Run a shell command without leaving the chat. |
| `save <dir>` | Save the last response into `<dir>`. |

`ofa` remembers durable preferences you state in conversation (e.g. "always use 4-space indentation") across sessions, and auto-compresses long sessions so extended debugging runs don't lose earlier context.

### 3. Python (`ofa_client`)

`ofa_client` is a stdlib-only Python module (no extra packages to install) that talks to a running `ofa --serve` over HTTP. Start the server once in your allocation, then call it from any Python process on the same node:

```bash
module load assistant
ofa --serve            # leave running; auto-allocates a GPU node if needed
```

```python
from ofa_client import ask

# One-shot question
text = ask("what is a good turbulence model for cavity flow at Re=1e4?")

# Pick a mode with model=, e.g. the OpenFOAM or HPC assistant
text = ask("draft a controlDict for a 2s transient run", model="ofa-openfoam")
```

The client auto-detects the server URL and API token from `$OFA_SCRATCH`, so no configuration is needed when it runs alongside the server. `ask()` also accepts optional context:

```python
# Attach a text file (last 32 KB by default; full_file=True for all of it)
ask("why did this solver diverge?", file="log.simpleFoam")

# Attach an image — great for having a running job summarise a plot mid-run
ask("summarise the pressure field", image="output/step_0100.png")

# Inline arbitrary text context
ask("is this residual trend converging?", context=my_residual_table)
```

For multi-turn conversations, use a `Session`, which keeps history client-side so follow-up questions see earlier turns:

```python
from ofa_client import Session

sess = Session(model="ofa-code")
sess.ask("what turbulence model for cavity flow?")
sess.ask("now show me a controlDict for that")   # remembers the first answer
```

A common pattern is a long-running simulation that periodically asks `ofa` to interpret its own output &mdash; e.g. summarise a freshly written plot or diagnose a crash &mdash; and logs the reply, all without leaving the node.

### 4. As the LLM backend for other agent frameworks

Because `ofa --serve` speaks the standard OpenAI `/v1/chat/completions` API, any existing agent framework that supports a custom `base_url` + `api_key` can use `ofa` as its backend LLM. For example, [AMReX Agent](https://github.com/AMReX-Codes/amrex-agent) has a `litellm` provider for exactly this; pointed at `ofa`:

```bash
module load assistant
ofa --serve --serve-enable-tools
export LITELLM_BASE_URL="http://localhost:$(cat $OFA_SCRATCH/.ofa_serve_port)/v1"
export LITELLM_API_KEY="$(cat $OFA_SCRATCH/.ofa_api_key)"
export LITELLM_MODEL="ofa-code"
```

See ofa's [Bring your own agent](https://github.com/nileshsawant/onfield-assistant#bring-your-own-agent) section for the full recipe and other integrations.

### 5. Build your own agent (index your own data)

You can point `ofa` at your **own** files &mdash; notes, papers, a codebase, documentation &mdash; and it will retrieve from them automatically in every mode, alongside the shared corpora. This effectively turns `ofa` into an assistant grounded in your material, and requires no write access to the shared install:

```bash
ofa --add-private ~/my-notes                 # index a directory
ofa --add-private ~/papers --private-name lit-review   # give it a name
ofa --list-private                           # see what you've indexed
ofa --forget-private lit-review              # remove one (or 'all')
```

Then just ask `ofa` a question &mdash; from the command line, from VS Code, or through any of the other access methods above &mdash; and answers will draw on your indexed material where relevant.

Supported inputs are text and code files, `.pdf`, and Office `.docx`/`.xlsx`. For scanned or equation-dense PDFs, `ofa` automatically re-reads hard-to-parse pages with the local vision model (rendering each page to an image and transcribing it, including equations) &mdash; on by default, using a vision-capable model such as the default Gemma 4. Your indexed data is stored per-user under `$OFA_SCRATCH` with owner-only permissions and never written to the shared install. Everything stays on Kestrel; as with any `ofa` use, keep in mind that answers (which may quote your indexed content) are returned to whichever client you're using.

### Models

All of the models below are open-weight models running on Kestrel's own GPU nodes &mdash; nothing leaves Kestrel. The default is **`gemma4:31b-it-q8_0`**. Switch models per run with `ofa --model <id>`, per session with the `/models` slash command, globally with the `OFA_MODEL` environment variable, or in VS Code with the `ofa.model` setting. Run `ofa --list-models` to see the live list (no GPU needed). Context sizes are the limits `ofa` uses (K = 1,024 tokens).

#### Single-GPU models

These run via Ollama on the one H100 that `ofa` allocates for your session.

| Model (`--model` id) | Params / notes | Context | Vision | Tools |
| --- | --- | --- | --- | --- |
| `gemma4:31b-it-q8_0` | Google Gemma 4, 31B, Q8_0 (~34 GB). **Default.** | 256K | ✅ | ✅ |
| `gemma4:31b` | Google Gemma 4, 31B, Q4_K_M (~19 GB, lighter). | 64K | ✅ | ✅ |
| `gemma4:26b` | Google Gemma 4, 26B. | 64K | ✅ | ✅ |
| `muse-glimmer-1.5:30b` | Meta Muse Glimmer 1.5, 30B dense, agentic + coding + vision + thinking (Apache 2.0). Fast: ~230 tokens/s with its built-in draft model. | 1M | ✅ | ✅ |
| `nemotron-3.5-bolt:74b-a9b` | NVIDIA Nemotron 3.5 Bolt, 74B hybrid Mamba-MoE (9B active), 2-bit (~24 GB), thinking. Fast: ~136 tokens/s with its built-in draft model. | 256K | ✅ | ✅ |
| `nemotron-3.5-lightning:30b-a3b-q8_0` | NVIDIA Nemotron 3.5 Lightning, 30B MoE (3B active), fast agentic + thinking. | 1M | ❌ | ✅ |
| `laguna-xs-2.1:q8_0` | Poolside Laguna XS 2.1, 33B MoE (3B active), Q8_0 (~36 GB), agentic coding + thinking (OpenMDW-1.1). Fast: ~120–160 tokens/s. | 256K | ❌ | ✅ |
| `llama4:scout` | Meta Llama 4 Scout (MoE). | 128K | ✅ | ✅ |
| `llama3.3:70b` | Meta Llama 3.3, 70B dense. | 32K | ❌ | ✅ |
| `granite4:32b-a9b-h` | IBM Granite 4, ~19 GB MoE. | 128K | ❌ | ✅ |
| `gpt-oss:120b` | OpenAI gpt-oss, 116.8B MoE (~5B active, ~65 GB). | 64K | ❌ | ✅ |
| `phi4:14b` | Microsoft phi-4, strong small reasoning model (no tool-calling). | 16K | ❌ | ❌ |

`ofa`'s destructive-command safety guards are validated against the two Gemma 4 defaults; other models work but trigger a one-time "untested model" warning at startup.

#### Large multi-GPU models

These models are too large for one GPU. You select them exactly like the models above, and `ofa` runs each one on its own [vLLM](https://docs.vllm.ai) server on whole GPU nodes (4 &times; H100 each). RAG, prompts, and tools still run in your normal `ofa` session; only the model itself runs on the extra nodes.

| Model (`--model` id) | Params / notes | GPU nodes | Context | Vision | Tools |
| --- | --- | --- | --- | --- | --- |
| `nemotron-3.5-super-vl:120b-a12b` | NVIDIA Nemotron 3.5 Super VL, 120B MoE (12B active), thinking (OpenMDW-1.1). | 1 | 1M | ✅ | ✅ |
| `trinity-large-thinking:fp8` | Arcee Trinity Large Thinking, FP8, thinking (OpenMDW-1.1). | 2 | 256K | ❌ | ✅ |
| `inkling-2-small:594b-a17b` | Thinking Machines Inkling 2 Small, 594B MoE (17B active), thinking (Apache 2.0). | 2 | 384K | ✅ | ✅ |
| `ergo:1.1t-a55b` | Amazon Ergo, 1.1T MoE (55B active), tuned for coding and agentic work, always thinks (Amazon Ergo Open-Weights License). | 4 | 1M | ❌ | ✅ |
| `laguna-s-2.1:118b-a8b` | Poolside Laguna S 2.1, 118B MoE (8B active), FP8, agentic coding + thinking (OpenMDW-1.1). Fast: ~215 tokens/s. | 1 | 1M | ❌ | ✅ |

```
ofa --model nemotron-3.5-super-vl:120b-a12b         # 1 GPU node
ofa --model trinity-large-thinking:fp8 --hpc        # any mode works
export OFA_MODEL=nemotron-3.5-super-vl:120b-a12b    # or make it your default
```

What to expect:

* **Starting.** The first time, `ofa` submits a server job named `ofa-vllm-<model>` on the `gpu-h100s` partition, charged to the same account as your session, and shows its progress. It is usually ready 3&ndash;6 minutes after the nodes are granted, but waiting for 2 or 4 free GPU nodes can take much longer on a busy day. Pressing `Ctrl+C` stops waiting but leaves the server starting; run the same command again to connect.
* **Reuse.** Later sessions &mdash; CLI or VS Code &mdash; reuse your running server instantly. Each model has its own server, so switching models starts another one.
* **Two jobs.** A session with a large model uses two jobs: the model server and your usual `ofa` (or `ofa-vscode`) job. Exiting `ofa` or **OFA: Disconnect** ends only the second.
* **Stopping.** The server stops by itself after **60 minutes without requests** (or at its 4-hour walltime). These servers use whole GPU nodes, so please stop one early when you are done: `scancel -n ofa-vllm-<model>`, with `:` replaced by `_` (e.g. `scancel -n ofa-vllm-ergo_1.1t-a55b`). `squeue --me` shows them. Server logs are in `$OFA_SCRATCH/ofa-vllm-logs/`.
* **Long chats and images.** If a conversation outgrows the model's context, `ofa` says so; start a new chat or switch to a model with a larger context. Text-only models receive a short note in place of any images.

Amazon Ergo comes with an acceptable-use policy (for example, it may not be used by anyone under 18 or to try to circumvent its safety training). Because it needs **4 GPU nodes** per server, start it only when you need it and stop it when done.

### Using a frontier model via the internal LiteLLM gateway (optional)

By default `ofa` runs **fully locally** (see [Models](#models) above) and no data leaves the node. For hard cases you can optionally route the model call to NLR's internal **LiteLLM** gateway (`https://litellm.nlr.gov`) instead of the local model, while `ofa` still applies its local RAG, prompts, and agent loop. This is **opt-in** and needs a per-user key.

!!! warning
    Unlike normal (local-only) use, this sends your prompt **and the retrieved RAG context** to the gateway. Don't use it for data you need to keep on-node.

Run `ofa --litellm` once and it prints the one-time setup steps (base URL + your key). Following what it prints:

```bash
# 1. Base URL (must include /v1)
export OFA_LITELLM_BASE_URL=https://litellm.nlr.gov/v1

# 2. Your per-user API key — write it to a private file
umask 077; printf %s 'YOUR_KEY' > $OFA_SCRATCH/.ofa_litellm_key
chmod 600 $OFA_SCRATCH/.ofa_litellm_key
#    (or, per-shell: export OFA_LITELLM_API_KEY=YOUR_KEY)

# 3. Pick a model (see the LiteLLM web UI for the list)
export OFA_MODEL=gemini-3.7-flash

# 4. Launch in LiteLLM mode — --litellm composes with any mode
ofa --litellm
ofa --litellm --amrex
```

`--litellm` is equivalent to `export OFA_BACKEND=litellm`. Because compute nodes can reach the gateway, it works inside a normal GPU allocation. Running `ofa --litellm` again once configured shows the current base URL, model, and key source.

## OpenCode

[OpenCode](https://opencode.ai) is a terminal-native, open-source coding agent (also available as a desktop app / IDE extension). OpenCode is available to NLR HPC users via the `opencode` module on Kestrel, which is configured to communicate with two collections of open weight models:

* **NLR HALO Models** (`nlr-halo`): NLR-managed [HALO models](https://pages.github.nrel.gov/HALO/halo-docs/) hosted centrally on OpenStack within NLR's datacenter. Kestrel's `opencode` module currently supports access to the HALO-hosted models Laguna S 2.1, Devstral 2 123B, GPT-OSS 120B, Gemma 4 31B, Nemotron 3 Super 120B, and Nemotron 3 Nano 30B, all with tool-calling enabled.
* **Local Ollama Models** (`local-ollama`): models you run yourself via Ollama as part of a GPU job. Currently supported models include `laguna-xs-2.1`, `gpt-oss:120b`, and `gemma4:31b`, which are each able to easily fit within the memory constraints of a single 80GB H100 GPU for local inference.

!!! note
    OpenCode's Kestrel rules instruct it to warn you if it is about to run a local Ollama model from a login node (and since no Ollama server is available on the login nodes, the endpoint could not be connected to anyway). Instead, that workload requires a GPU job with at least one GPU available (via `salloc`/`sbatch`). Only NLR HALO models can be used through OpenCode on login nodes.

### Running OpenCode on Kestrel

The `opencode` module is only available on Kestrel's GPU nodes. OpenCode is not currently available on CPU nodes:

```
$ ssh kestrel-gpu.hpc.nlr.gov
$ module load opencode
$ opencode
```

!!! warning
    As of 10 December 2026, a known bug exists on `kl5` that prevents users from launching any container (which includes `opencode`) on the login node. Kestrel users should instead connect to HALO models on `kl6` until this issue is resolved.

After loading the module, run `opencode models` to see the most up-to-date list of LLMs available to use in OpenCode:

```
$ opencode models
[ ... ]
local-ollama/gemma4:31b
local-ollama/gpt-oss:120b
local-ollama/laguna-xs-2.1
nlr-halo/laguna-s/poolside/laguna-s-2.1
nlr-halo/trtllm-nano-gh200/NVIDIA-Nemotron-3-Nano-30B-A3B-FP8
nlr-halo/vllm-devstral/mistralai/Devstral-2-123B-Instruct-2512
nlr-halo/vllm-gemma-4/google/gemma-4-31b-it
nlr-halo/vllm-gpt-oss/openai/gpt-oss-120b
nlr-halo/vllm-nemotron-3-super/nvidia/nemotron-3-super
```

In the above output, each available model is prefixed with the serving provider, which is one of `local-ollama` (which can be directly run on a Kestrel GPU compute node) or `nlr-halo` (one of the NLR-managed [HALO models](https://pages.github.nlr.gov/HALO/halo-docs/)).

Each time you load the module, it generates a per-user config at `~/.cache/opencode/opencode.json` with both providers above pre-wired and a conservative [default permission policy](#safety-and-permissions-considerations). This configuration file is generated upon each launch so that the user is always provided the most up-to-date list of supported LLMs to access. Additionally, when running [node-local models](#compute-node-access-node-local-model-serving-and-halo-models), when OpenCode is launched, the configuration file is automatically updated with an available port through which Ollama may use for serving. 

Ongoing work aims to integrate the OpenCode module with `ofa` as a provider, which would give you the entire `ofa` model family alongside OpenCode's built-in providers in the same model picker.

#### Running OpenCode on Login Nodes and within Interactive Jobs

OpenCode can be launched with varying degrees of interactivity on login nodes and within interactive jobs on compute nodes. 

!!! Note
    Kestrel users are **strongly encouraged** to run OpenCode on compute nodes instead of login nodes whenever possible.
    
    Although `local-ollama` (i.e., node-local) models may appear in the "Recent" list, attempting to connect to them on a login node will fail with an error. Usage of OpenCode on a login node is restricted to connecting to models from the `nlr-halo` provider.


##### Interactive Prompting via the Terminal User Interface (TUI)

OpenCode can be used interactively via its built-in terminal user interface (TUI) by simply launching the command `opencode`. Once inside of the TUI, you can type `/` in the interactive prompt, which will allow you to configure a variety of options for the session such as the `agent` ("build" or "plan"), the `model`, `automation` definitions, etc. 

This example reflects requesting an interactive debug job for one hour to launch the `local-ollama/laguna-xs-2.1` model via OpenCode's TUI on a single H100 device:

```{bash}
[local computer] $ ssh kestrel-gpu.hpc.nlr.gov
[USER@kl6 agent-tests] GPU $ salloc -A <project-handle> -p debug -t 01:00:00 -c 32 -n 1 --mem=85G --gres=gpu:1
[USER@x3100c0s5b0n0 agent-tests] GPU $ module load opencode
[USER@x3100c0s5b0n0 agent-tests] GPU $ opencode --model local-ollama/laguna-xs-2.1
```

This example launches OpenCode's TUI on a GPU login node to connect to the Laguna S 2.1 model provided by NLR HALO:

```{bash}
[local computer] $ ssh kestrel-gpu.hpc.nlr.gov
[USER@kl6 agent-tests] GPU $ module load opencode
opencode --model nlr-halo/laguna-s/poolside/laguna-s-2.1
```
##### One-Shot Prompting via the Command Line

OpenCode can also be supplied with a single prompt directly on the command line. This is achieved via `opencode run "<prompt>" --model "<model>"`. The example below reflects prompting the `local-ollama/laguna-xs-2.1` directly on a Kestrel GPU node within an interactive job:

```{bash}
[USER@x3100c0s5b0n0 agent-tests] GPU $ opencode run "What are the contents of this folder?" --model local-ollama/laguna-xs-2.1
🕰️  [2026-12-04 17:03:52] 🏃 Running OpenCode on a compute node
🕰️  [2026-12-04 17:03:52] ℹ️  Ollama server is already running on port 58499 (http://127.0.0.1:58499)

> build · laguna-xs-2.1
I'll check the contents of the current working directory for you.
→ Read .
> build · laguna-xs-2.1
The current folder contains:

**AGENTS.md** - This is the main instructions file that tells OpenCode how to behave in this directory. Looking at the working directory path `/projects/esifapps/mselensk/hpc-software/opencode/agent-tests`, it appears to be a special test directory for OpenCode agent functionality.

The AGENTS.md file contains important instructions including:
- Using `lfs find` instead of `find` (since this system uses Lustre filesystem)
- Information about the working directory being a test area for OpenCode agents

Would you like me to read the contents of the AGENTS.md file for more details, or is there something specific you'd like to know about this folder?
```

#### Running OpenCode within Batch Jobs

[One-shot prompting](#one-shot-prompting-via-the-command-line) can also be performed within a batch job submitted to Slurm.

??? example "OpenCode Slurm script"

    This example Slurm script requests one-quarter of a Kestrel GPU node to run `local-ollama/laguna-xs-2.1` on a single H100 device.

    ```{bash}
    #!/bin/bash
    #SBATCH -A <allocation handle>
    #SBATCH -p debug
    #SBATCH -t 00:10:00
    #SBATCH --gres=gpu:1
    #SBATCH --mem=85G
    #SBATCH -N 1
    #SBATCH -n 1
    #SBATCH -c 32
    #SBATCH --job-name=opencode
    #SBATCH -o %x-%j.log

    ml restore
    ml opencode

    opencode run "What are the contents of this folder?" --model local-ollama/laguna-xs-2.1
    ```

### Useful tidbits

- **Project-level instructions**: Write an [`AGENTS.md` file](https://opencode.ai/docs/instructions/) in the folder from which you launch OpenCode to define project-level instructions for the agent.
- **Prompt history**: The file `/home/${USER}/.local/state/opencode/prompt-history.jsonl` will log every one of your OpenCode prompts on Kestrel. 
- **Usage history summary**: Run `opencode stats`, which calls `/home/${USER}/.local/share/opencode/opencode.db`. Note that this `.db` file can get quite large depending on your usage of OpenCode. Run `opencode stats --help` for more information about this tool.

### Safety and permissions considerations

The OpenCode module on Kestrel is designed to prevent the agent from mistakenly moving, deleting, or otherwise changing files on the user's behalf without the user's knowledge. To that end, the OpenCode module is deployed as a container and is given **read-only access** to Kestrel's filesystem **except for the directory from which the agent is launched**, which also has write access. Users are encouraged to keep the agent focused on the current working directory (as opposed to multiple /projects folders, for example), as it will only be able to write or modify files there. Additionally, `git push`, `chmod`/`chown`, and `rm` require confirmation from the user in each session or are denied outright.
