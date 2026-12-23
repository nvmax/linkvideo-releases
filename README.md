<p align="center">
  <img src="docs/images/banner.png" alt="LinkVideo: AI music videos, directed on your own PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/nvmax/linkvideo-releases/releases/latest"><img src="https://img.shields.io/github/v/release/nvmax/linkvideo-releases?label=download&style=for-the-badge&color=9d86ff" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-5ea2ff?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian-e95420?style=for-the-badge&logo=linux&logoColor=white" alt="Linux: Ubuntu and Debian">
  <img src="https://img.shields.io/badge/NVIDIA-RTX-76b900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA RTX">
  <img src="https://img.shields.io/github/downloads/nvmax/linkvideo-releases/total?style=for-the-badge&color=ff7fbe" alt="Downloads">
</p>

<p align="center">
  <b>Bring a song and your characters. LinkVideo writes the story, plans every scene on the beat,<br>
  renders it with MiniMax H3 on your own graphics card, and cuts the finished music video.</b>
</p>

<p align="center">
  <a href="https://github.com/nvmax/linkvideo-releases/releases/latest"><b>⬇ Download the latest installer</b></a>
  &nbsp;·&nbsp; <a href="#-getting-started">Getting started</a>
  &nbsp;·&nbsp; <a href="docs/guide/1-song.md">Step-by-step guide</a>
  &nbsp;·&nbsp; <a href="#-requirements">Requirements</a>
  &nbsp;·&nbsp; <a href="#-troubleshooting">Troubleshooting</a>
</p>

---

<p align="center">
  <img src="docs/images/editor.jpg" alt="The LinkVideo editor: scenes on the left, the preview in the middle, the cast on the right, the timeline below" width="100%">
  <br><sub><i>The editor: scenes on the left, the preview in the middle, who is in the scene on the right, and the song, scenes, effects and sound on the timeline.</i></sub>
</p>

## ✨ What LinkVideo does

LinkVideo is a desktop studio for making music videos with AI video, built so that a whole song becomes a finished,
watchable video, with the same characters from the first scene to the last.

| | |
|---|---|
| 🎵 **Starts from your song** | Drop in a song. LinkVideo finds the beat, hears the lyrics and times every sung word. |
| 🧑‍🎤 **Your own cast** | Make characters and places from a description or a picture. Each character gets a full sheet (body, face, left and right) so they look the same in every scene. |
| 📝 **Writes the story for you** | The writing AI turns your idea into a director's script, chapters and a shot list that follows what the lyrics say. |
| 🎬 **Scenes cut on the beat** | The song is split into scenes on the beat. Each scene gets its own shots, cast and camera, with lip-sync on the lines your singer sings. |
| ⚡ **Renders on your PC** | MiniMax H3 renders every scene on your own NVIDIA card: no per-video fees and nothing uploaded. A fast first pass plus Open-H3 Regenerate for extra detail. |
| 🎨 **Finish it in the same app** | 126 colour looks, 475 effects and 26 transitions, titles, captions and sound effects, all placed on a timeline you can drag. |
| 📤 **Exports the final video** | One MP4 with the song, or just a few scenes. Up to 4K, enlarged with NVIDIA RTX Video Super Resolution. |
| 🔄 **Keeps itself up to date** | New versions are offered in the top bar and install with one click. |

<p align="center">
  <img src="docs/images/showcase.jpg" alt="Frames from scenes rendered with LinkVideo" width="80%">
  <br><sub><i>Frames from a music video made with LinkVideo: the same five characters, from a campfire level-up to a duel at the town wall.</i></sub>
</p>

---

## 💻 Requirements

| | Needed | Notes |
|---|---|---|
| **System** | Windows 10 or 11, 64-bit, or Linux (Ubuntu or Debian, x86_64) | Linux is new in 0.1.8. It was tested on Ubuntu 24.04. |
| **Graphics card** | NVIDIA **RTX 20 series or newer** | RTX 50 series runs fastest. LinkVideo was built and tested on an RTX 5090 (32 GB). A card with **24 GB** of memory or more is recommended for H3 video. |
| **NVIDIA driver** | **580 or newer** | LinkVideo checks this for you and links to the download if yours is older. |
| **Memory** | 32 GB RAM or more | 64 GB is comfortable. |
| **Disk space** | about **130 GB** free | The runtime is about 5 GB and the required models about 122 GB. Optional picture models are 17–30 GB each. An SSD helps a lot. |
| **Internet** | For the first set-up | After that, rendering works offline. A writing AI (your own server or a paid one) is needed for the story and prompts. |

> **You do not need ComfyUI, Python or CUDA installed.** LinkVideo brings its own. If you already use ComfyUI,
> you can point LinkVideo at its models folder instead of downloading everything twice.

---

## 🚀 Getting started

### 1. Install

1. Download **`LinkVideo_x.y.z_x64-setup.exe`** from the [latest release](https://github.com/nvmax/linkvideo-releases/releases/latest).
2. Run it. It installs for your Windows account only, so no administrator rights are needed.
   - Windows may show **"Windows protected your PC"** because the installer is new. Click **More info → Run anyway**.
3. Leave **Open LinkVideo** ticked and click **Finish**.

The installer adds a desktop shortcut, a Start menu entry and an entry in *Settings → Apps*.

**On Linux (Ubuntu, Debian):** download **`linkvideo_x.y.z_amd64.deb`** from the same release, then:

```
sudo apt install ./linkvideo_x.y.z_amd64.deb
linkvideo
```

The rest of the set-up is the same as on Windows. To update on Linux, install the newer package the same way:
LinkVideo does not update itself there yet.

### 2. Get ready to render

The first time LinkVideo opens, the home screen shows **Get ready to render**. Work down the list. You can plan a
video while things download.

<p align="center">
  <img src="docs/images/home.jpg" alt="The LinkVideo home screen" width="90%">
</p>

| Step | What it does | Time |
|---|---|---|
| **Graphics card and driver** | Checks your card and driver. If the driver is too old, **Get the driver** opens NVIDIA's page. | instant |
| **LinkVideo runtime** | Downloads LinkVideo's own Python, PyTorch and RTX Video Super Resolution (about 5 GB). | 5–15 min |
| **Models folder** | Choose where the models go. Pick a drive with plenty of free space. | instant |
| **Models** | Downloads the models your settings need. Downloads can be stopped and carry on later. | 1–3 h |

When everything is ready, the panel goes away. **Setup → Renderer & models → Check the engine** confirms that
the engine starts and names your graphics card.

### 3. Set up the writing AI

LinkVideo uses a language model to write the story, the scene prompts and to look at your character pictures.
Open **Setup → Writing AI** and choose one:

| Option | What you need |
|---|---|
| **Your own server** | Any OpenAI-compatible server: LM Studio, Ollama, llama.cpp, vLLM. **The address is enough**; the API key and model name are optional. |
| **OpenAI**, **Claude** or **Gemini** | An API key from that service (Setup → API keys). These charge your account; by default each job waits for your OK in the Queue. |

Click **Check the server**. LinkVideo shows the model it found and whether it **can see pictures**. A model that can
see pictures (for example Qwen-VL or Gemma 3) is needed for describing cards and checking character sheets.

### 4. Make your first music video

On the home screen, click **Music video**. LinkVideo walks you through six steps. Each has its own guide:

| | Step | What happens |
|---|---|---|
| 🎵 | **[Song](docs/guide/1-song.md)** | Drop in your song and get the lyrics timed to every sung word. |
| 🧑‍🎤 | **[Cast & places](docs/guide/2-cast.md)** | Make your characters and places, each with a sheet so they look the same everywhere. |
| 📝 | **[Director's script](docs/guide/3-directors-script.md)** | Say your idea; the AI writes the story in chapters over the song and cuts it into scenes on the beat. |
| 🎬 | **[Shots & timeline](docs/guide/4-shots-and-timeline.md)** | Every scene gets its camera shots, goes on the timeline, and renders on your card. |
| 🎨 | **[Look & sound](docs/guide/5-look-and-sound.md)** | Colour looks, effects, transitions, titles, captions and sound effects. |
| 📤 | **[Export](docs/guide/6-export.md)** | Save the finished MP4, or just a few scenes. |

> 💡 **Tip:** render two or three scenes first (a sung line, a big group shot, an action moment) and check them
> before rendering the whole song.

---

## 🧠 Models

Models are managed on **Setup → Models**. Choose where they are kept, pick which ones you want, and LinkVideo checks
every file.

| Model | What it is for | Size | |
|---|---|---|---|
| **MiniMax H3 video** | Renders every scene: the video model, its text encoder, VAEs, upscaler and Turbo LoRA | 47 GB | **Required** |
| **Open-H3 Regenerate** | The second pass that adds detail to renders | 56 GB | **Required** |
| **Krea 2** | Draws cast and places, and redraws characters from other sides (Identity Edit) | 20 GB | **Required** |
| Z-Image Turbo | Fast picture model | 21 GB | Optional |
| FLUX.2 Klein 9B | Picture model that can also redraw character views | 18 GB | Optional ¹ |
| Ernie Image Turbo | Fast picture model | 24 GB | Optional |
| MOSS Image | Picture model with editing | 18 GB | Optional |
| Qwen Image Edit 2511 | Edits pictures: character views, removing held items | 30 GB | Optional |
| Qwen Image 2.1 | Picture model that can redraw character views | 17 GB | Optional |

<sub>¹ FLUX.2 Klein is a gated download: accept its terms on Hugging Face and save a Hugging Face token under
Setup → API keys first.</sub>

**Where models are kept**

- **LinkVideo folder:** a folder of your choice. Folders for each kind are made inside it.
- **ComfyUI folder:** choose your ComfyUI's `models` folder and LinkVideo uses (and downloads into) it, so nothing
  is stored twice.

The **Model check** lists every file as *Verified*, *Partly downloaded* (with **Carry on**), *Missing* or
*Different size*, and **Download what is missing** at the top fetches everything in one go.

---

## ⚙️ Good to know

<details>
<summary><b>Render settings</b></summary>

New installs start on the settings that give the best result for the time:

- **Fast · Turbo 8 steps** for the first pass, with the ref2v Turbo LoRA.
- **Open-H3 Regenerate · more detail** as the second pass.
- Two passes: render small, enlarge, then refine. Outputs above 1080p render at half size and are enlarged with
  RTX Video Super Resolution.

If your Turbo LoRAs live somewhere else, set **Setup → Engine → Pass LoRAs → Turbo LoRA folder** and pick the LoRA
from it.
</details>

<details>
<summary><b>Watching an AI agent work</b></summary>

LinkVideo has a built-in MCP server (`http://127.0.0.1:8290/mcp`), so an AI assistant such as Claude can build a
video with you. With **Follow the agent** on (in the Queue panel), the editor jumps to whatever the agent is working
on, such as the scene whose prompt it just changed or the card it just added, and outlines it so you can watch.
</details>

<details>
<summary><b>Where your things are kept</b></summary>

| What | Where |
|---|---|
| Projects | `Documents\LinkVideo Projects` (changeable in Setup → General) |
| Settings and logs | `%APPDATA%\LinkVideo` |
| Runtime (Python, PyTorch) | `%LOCALAPPDATA%\LinkVideo\runtime` |
| Program | `%LOCALAPPDATA%\Programs\LinkVideo` |
| Models | the folder you chose on Setup → Models |
</details>

<details>
<summary><b>Updates</b></summary>

LinkVideo looks for a new version when it opens. When there is one, **Update to x.y.z** appears in the top bar;
click it and LinkVideo downloads the installer, checks its signature, installs it and opens again. Updates wait
while renders are running. You can turn the check off, or check by hand, under **Setup → General → Updates**.

Every installer is signed, and LinkVideo refuses any download whose signature does not match.
</details>

<details>
<summary><b>Uninstalling</b></summary>

Use *Settings → Apps → LinkVideo → Uninstall*, or **Uninstall LinkVideo** in the Start menu. You are asked whether
to remove the runtime too (about 5 GB). **Your projects, models and settings are never removed.**
</details>

---

## 🛠 Troubleshooting

| Problem | What to do |
|---|---|
| **"Windows protected your PC"** when installing | Click **More info → Run anyway**. The installer is new, so Windows has not seen it often yet. |
| **The driver is too old** | Update it from [nvidia.com/drivers](https://www.nvidia.com/en-us/drivers/) or the NVIDIA app, then restart LinkVideo. |
| **"LinkVideo runtime update"** on the home screen | Click **Update**. A new version needed a few new parts; only those are downloaded. |
| **Get lyrics fails** | Open the home screen and run any **runtime update** it offers. Lyrics run on the graphics card and fall back to the processor if a library is missing. |
| **A model shows "Different size"** | Another version of the file is there. Delete it and click **Download what is missing** to get the right one. |
| **"Can't see pictures"** on Writing AI | Your model is text-only. Load a vision model (Qwen-VL, Gemma 3) or use a paid service for describing cards. |
| **The engine does not answer** | Setup → Renderer & models → **Check the engine**. Its log is `engine.log` in `%APPDATA%\LinkVideo`. |
| **Renders are slow or run out of memory** | Close other programs that use the graphics card (games, ComfyUI), lower the output size, or use one pass. |

---

## 📦 Releases

Each version is listed on the [Releases page](https://github.com/nvmax/linkvideo-releases/releases) with its
installer. Download the newest one; installing it over an older version keeps your projects and settings.

<p align="center">
  <img src="docs/images/icon.png" alt="LinkVideo" width="96">
  <br>
  <sub>Made with ❤️ for music lovers and storytellers.</sub>
</p>
