# The setup page: full reference

Start it with `scripts\win\ui.bat` (Windows) or `./scripts/unix/ui.sh` (Linux / macOS; double-click
`scripts/mac/ui.command`). `launchpad` opens the same page. It prints its address (normally `http://127.0.0.1:8765/`)
and opens your browser. Back to the [README](../README.md).

## Get a model

- Answers *"What will you use it for?"*, picks the model that fits your CPU/GPU/RAM, downloads it (resumable) and runs
  a speed test.
- Every download (page, `model-setup`, `radar --download`) is checked against the SHA-256 Hugging Face publishes for the
  file; a file that does not match is not kept. When Hugging Face gives no checksum, only the size is checked, and it
  says so.

## How will you use it? (presets)

Before starting, pick a preset:

| Preset | Flags |
| --- | --- |
| *Short chats* | `-c 4096` |
| *Long documents* | `-c 32768`, 8-bit key cache |
| *Fastest replies* | `-c 2048 -ngl 99`, only with a usable graphics card |
| *Let llama.cpp decide* | no flags; the default when your llama-server has `--fit` |

Each shows its exact command and the memory it needs (the model's weights + its context cache, worked out from the
model file's own header, + overhead), and whether that fits your graphics card or memory. A preset is offered only when
your llama-server lists its flags in `--help`. Advanced users can type a context length. The settings you start with are
remembered for that model, and the serve scripts use them too (before `EXTRA_ARGS`, so your own flags still win).

### Extras (optional)

Two choices sit under the presets and combine with any of them. Every command on the page includes what you chose, built
by the server, so what you see is what runs. They are remembered per model like the preset.

| Extra | Flags | What it is for |
| --- | --- | --- |
| *Faster replies when the answer repeats the input* | `--spec-type ngram-mod` | The server guesses the next words by finding the same words earlier in the conversation, so no second model is needed. It helps when the reply copies from what you gave the model: rewriting a text, explaining or editing code, summaries that quote. It does little for open conversation. |
| *Thinking models: think less, answer sooner* | `--reasoning-budget 1024` (*Think briefly*), `--reasoning-budget 0` (*Skip thinking*); *Let the model decide* passes nothing | Only for models that think before they answer; other models ignore it. A limit makes the answer come sooner but it can be less careful on hard questions. |

How much the first one helps depends on what you ask. **The page does not measure it** (the speed test runs
`llama-bench` on a made-up prompt and passes no `llama-server` flags), so try it on your own task and leave it off if it
does not help you.

Each is offered only when your `llama-server` lists what it needs in `--help`: `--spec-type` with `ngram-mod` among its
values, and `--reasoning-budget`. A build that does not shows the reason on the page instead (an older build may list
`--spec-type` without `ngram-mod`), and the command never contains the flag. A remembered extra that your current
`llama-server` no longer lists is left out when you start from the serve scripts; the rest of the saved settings are
still used.

## Explanations on the page

- **Why is it slow?** After a speed test under 15 tokens/s, the done screen names the cause it can check on this
  computer: a graphics card your llama.cpp build cannot use, a model too big for the card, a model that takes most of
  your memory, or a run far below what this kind of computer usually manages.
- **What do these mean?** The recommended model's card explains its quantization (e.g. what 4-bit costs and saves),
  the memory it needs, and its speed in words per second against reading speed.
- **Image support:** for a vision model whose Hugging Face repository has a projector file (`mmproj`), the done screen
  offers *Add image support*; the chat then starts with `--mmproj` (also from the serve scripts).

## Start chatting

- The done screen starts `llama-server` with that model and shows the exact command first
  (`llama-server -m MODEL --port PORT`, plus `EXTRA_ARGS`, as the serve scripts do; `PORT` and `EXTRA_ARGS` come from
  the environment the page was started in).
- It shows *starting*, *running* (with an **Open the chat** link), *stopped*, or *failed* with llama-server's own
  output.
- **Stop** stops only the server this page started; closing the page's window stops it too.
- If port 8080 is taken, the page says which program holds it and offers the next free port.
- **Use it from other programs:** while a chat runs, the page shows the address, key and model name for any
  OpenAI-API program, Open WebUI's connection settings, a Continue `config.yaml`, and the aider command (only when
  aider is installed).

## Get llama.cpp (`/#llama`)

Offered when no working `llama-server` is found (looked for in `LLAMA_SERVER`, your PATH, `bin/`,
`~/llama.cpp/build/bin`), or when the one found cannot use your graphics card.

- *Windows, Linux:* downloads the official build for this machine from
  [github.com/ggml-org/llama.cpp/releases](https://github.com/ggml-org/llama.cpp/releases) over HTTPS into `bin/`:
  - CUDA for NVIDIA, with its CUDA runtime archive, and never newer than the CUDA your driver runs (`nvidia-smi` shows
    it); if the driver is too old for every CUDA build, Vulkan, with a note that a driver update gets CUDA;
  - Vulkan for AMD graphics (Windows and Linux), Intel Arc (Windows, found by name) or a GPU you declared with
    `LP_VRAM_MB`. Integrated Intel graphics keep the CPU build: they rarely run models faster than the processor;
  - otherwise CPU.

  No admin rights; nothing outside `bin/` changes. It checks the size, the SHA-256 when GitHub publishes one (and says
  so when it does not), and that `llama-server --version` runs before anything is moved into `bin/`. If a GPU build
  does not start, it offers the CPU build.
- *macOS:* runs `brew install llama.cpp` if Homebrew is installed; otherwise it shows the steps.
- If another `llama-server` comes first in the lookup order (`LLAMA_SERVER` or your PATH), the page says so: the serve
  scripts would use that one, not the copy in `bin/`.

### Is there a newer llama.cpp?

When a working `llama-server` is found, the page compares its build number (`llama-server --version` prints
`version: 5123 (abc1234)`) with the newest llama.cpp release tag (`b5200`), and says one of:

- *Update available: b5123 → b5200.* What comes with it depends on where the copy in use is:
  - in `bin/` (Windows, Linux): an **Update llama.cpp** button, which is the same download and checks as above. The
    newer build named is the one that download would install for this computer (its OS, chip and graphics card), so a
    brand-new release that has no archive for you yet is not announced;
  - installed by Homebrew: `brew upgrade llama.cpp`, only if `brew` was found;
  - installed by winget: `winget upgrade ggml.llamacpp`, only if `winget` was found;
  - any other copy: just the two builds. The page does not touch a program it did not install.

  For the last three the newer build is the newest release, and the page labels it "(newest release)".
- *Up to date.* A local build newer than the newest release (built from source) counts as up to date.
- *Could not check*, with the reason: no `llama-server` found, `--version` failed or printed no build number, or the
  release list on api.github.com could not be reached (including "timed out"). The page never guesses.

The release lookup is made when this view opens (not by the other screens), waits at most 8 seconds (one timeout
ends the lookup), is remembered for an hour (five minutes after a failure), and is not repeated while you watch an
install. `GET /api/llama` returns it as `update`, with the
places it looked.

## Model radar (`/#radar`) and What changed (`/#history`)

Trending and new GGUF models on Hugging Face, checked against your memory. Speeds are labelled as estimates until a
model is downloaded and tested.

## My models (`/#models`)

What is in the models folder, with size, origin, architecture and free disk space.

- A file that ends before its last tensor (an interrupted download copied in, a full disk) is shown as
  *Incomplete file: 1.6 GB of 23.4 GB*, read from the tensor table in its header. It cannot be compared or served;
  delete it or get the model again. `python utils/gguf.py FILE` says the same and exits with 1.

- *Delete* asks first, then removes the model's files (only files inside the models folder).
- *Compare*: pick two or three models; they answer the same prompts one after another (only one is in memory at a
  time), and the answers are shown side by side with llama-server's own speed figures. There is no quality score: a
  few prompts cannot rank models, so you judge the answers.
- *Serve all my models*: one llama-server for every model, in llama.cpp's router mode (`--models-preset`,
  `--models-max 1`). A program asks for a model by name and llama.cpp loads it, one at a time. Needs a llama.cpp recent
  enough to have router mode; the page says so otherwise. When this llama.cpp lists `--sleep-idle-seconds` in its
  `--help`, the command also has `--sleep-idle-seconds 600`: after 10 minutes without a request llama-server goes to
  sleep, and the next request wakes it. The page says so only when the flag is in the command it shows; an older build
  keeps the model loaded until you stop the server, and the server log notes that the flag was not used.
  `--models-memory-margin` is not used: it would only unload models when memory runs short, with no way for this tool
  to know a safe margin, so one model at a time stays the rule.

## Installed tools (`/#tools`)

Ollama, llama.cpp, LM Studio and Unsloth: found or not, version, location, and how to start or install each one.

## Behaviour that applies everywhere

- **Every command shown is for your OS** and only uses programs that were found: `scripts\win\...bat` and `curl.exe`
  on Windows, `./scripts/unix/...sh` elsewhere, `winget` / `brew` / `pip` only when they are installed.
- **Works on phones, tablets and desktops**, light and dark, keyboard and screen reader friendly; browser Back/Forward
  work, and each view has its own address you can bookmark.
- **Local & private:** listens only on `127.0.0.1`, loads nothing from the internet into the page, needs no npm or pip
  packages. Everything that changes something (download, install, start, stop) is a POST that needs the page's own
  token.
