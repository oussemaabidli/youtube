# claude-faceless-shorts-creator

**A faceless YouTube-Shorts factory for Codex and Claude Code.**
Three production tracks in one repo — you just describe the video, and the right pipeline runs:

| You say… | Track | The pixels |
|---|---|---|
| *"make a short about the ×11 trick"* | **TSX** (`$faceless-shorts-creator:make-short`) | 100% code — a [Remotion](https://remotion.dev) composition, no footage, no stock |
| *"make an AI video short with blue-man"* | **Generative** (`$faceless-shorts-creator:make-ai-short`) | a fal video model animating a **locked recurring character** |
| *"make a vox-style short about coffee"* | **Collage** (`$faceless-shorts-creator:make-vox`) | Vox-documentary paper collage — AI-image layers, die-cuts, a traveling camera |

Every track shares the same backbone: ElevenLabs voice with **word-exact synced captions**,
frame-by-frame QA at phone scale, a reusable self-growing SFX/music library, seamless
frame-0==last-frame loops, and no dated engagement-CTA outros.

## 📖 Read the guide

I wrote up the whole system on my site, including the six-beat grammar that decides whether a
40-second short is worth finishing:
**[Make Faceless YouTube Shorts With Claude Code](https://learnwithhasan.com/guide/how-to-make-faceless-youtube-shorts-with-claude-code/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=body)**

Free to read, no login. More build guides at
**[learnwithhasan.com/guides](https://learnwithhasan.com/guides/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=body)**.

## The example videos (more coming)

**TSX shorts** (`shorts/`) — 12 complete productions; each folder has the script, beats
contract, and SFX cue sheet, and the committed composition renders the exact video:

| # | Niche | Title / hook |
|---|---|---|
| 1 | Chess | The 4-Move Checkmate — Punished |
| 2 | Math | The ×11 Trick |
| 3 | Algorithms | Bubble vs Quick: The Race |
| 4 | Dev tips | `git reflog` undoes any mistake |
| 5 | Probability | Monty Hall, Finally Intuitive |
| 6 | Excel | Excel Reads Your Mind (Flash Fill / Ctrl+E) |
| 7 | Kids story | Little Pip (AI-image storybook, ages 4–6) |
| 8 | Cybersecurity | The URL That Isn't PayPal |
| 9 | Music theory | The 4 Chords In Every Hit |
| 10 | Money math | The 1% Fee That Eats 24% Of Your Retirement |
| 11 | Geography | The Map Lied To You |
| 12 | Physics | Astronauts Aren't Weightless. They're Falling. |

**Generative** (`ai-shorts/blue-man/`) — *The Door*: a clay-render character walking through
doors across worlds, thesis "arrival is a myth". Includes the **locked character sheet**
(`character.json` + reference PNG), the model bake-off records (Seedance vs Kling vs Veo, with
derived per-second costs), and the six generated clips — committed, because video-model pixels
are not reproducible.

**Collage** (`vox-shorts/vox-1-coffee/`) — a Vox-style documentary short on coffee's journey:
generated map/archival/cutout layers (committed), a camera choreographed across scenes, and
`DESIGN.md` — the full visual-language spec of the collage engine.

Rendered videos aren't committed (they're reproducible from the repo); links to published
versions will be added here as they go live.

## How a short gets made

```
topic ──▶ script.md + beats.json      the beat grammar: HOOK (frame 0 = the thumbnail)
                │                      → SETUP → QUIZ → REVEAL → TWIST → seamless LOOP
                ▼
        the visuals                    TSX composition / video-model clips / collage layers
                │                      (per track — but always ONE Remotion timeline)
                ▼
        frame-by-frame QA              Codex or Claude Code renders PNGs at phone scale and READS them
                │
                ▼
        gen_voice.py                   ElevenLabs TTS per line → REAL per-word timestamps
                │                      → captions highlight on the exact spoken word
                ▼
        sfx-plan.json + mix_sfx.py     library-first sound design, audition mix, your ear
                │                      is the final gate (optional music bed: mix_music.py)
                ▼
        <track>/<project>/output/*-sfx.mp4
```

Five production **skills** encode the craft. Codex versions are bundled in `skills/`; the
original Claude Code versions remain in `.claude/skills/`:

- **`$faceless-shorts-creator:make-short`** — the TSX pipeline: hook grammar, no-CTA outros, caption safe areas,
  Sequence-local frame math, loop-into-intro endings.
- **`$faceless-shorts-creator:make-ai-short`** — the generative pipeline and its three iron rules: never regenerate a
  locked character from text, state the cost before spending it, loop by end-frame constraint.
- **`$faceless-shorts-creator:make-vox`** — scene dissection into layers, cheapest-source layer production
  (gen_image + rembg cutouts, HTML→PNG, SVG-in-TSX), CollageBoard camera choreography.
- **`$faceless-shorts-creator:vidtsx-2d-generator`** — the TSX authoring rules that keep Remotion renders from crashing.
- **`$faceless-shorts-creator:suggest-sfx`** — taste-encoded sound design: function-first cues, layered hero moments,
  measured audibility (RMS-diff, not hope), a library that compounds across videos.

`brand.md` is the style contract (palette, type, motion, SFX taste) — swap it for your own
brand and every future short follows it.

## Quickstart

Requirements: Codex with this plugin (or Claude Code with the original skills) · Node 18+ and
npm · Python 3.10+ · `ffmpeg` and `ffprobe` on PATH. Add an [ElevenLabs](https://elevenlabs.io)
key for voice, generated SFX, and music; a [Google Gemini](https://ai.google.dev/) key and the
`google-genai` Python package for generated images; and a [fal.ai](https://fal.ai) key for
generative video clips. The core Python tools use the standard library. Image cutouts need
`pillow` and (for the preferred matting path) `rembg`; HTML-to-PNG capture needs Playwright
and its Chromium browser. Install those optional Python packages only for the corresponding
workflow (`python -m pip install google-genai pillow rembg playwright`, then
`python -m playwright install chromium`). Remotion's Node packages are declared in
`remotion/package.json`.

```bash
git clone https://github.com/hassancs91/claude-faceless-shorts-creator
cd claude-faceless-shorts-creator
cp .env.example .env          # add only the API keys for workflows you plan to use
cd remotion && npm install && npm run gen && cd ..
```

Open this repository as the Codex workspace. It includes a repo-local marketplace entry at
`.agents/plugins/marketplace.json`. Restart the Codex desktop app, open its Plugins directory,
choose **Faceless Shorts Creator (Local)**, and select **Install**. Invoke a workflow directly,
or ask for a short in natural language and let Codex choose the matching skill. The source repo
must remain available as the workspace because the skills use its local scripts, Remotion
project, references, and media. Claude Code users can continue to open this same repository and
use the original skills in `.claude/skills/`.

### Build a ZIP for plugin submission

The ZIP is for uploading the plugin package; local installation uses the repo marketplace above.
The plugin root is this repository directory: `.codex-plugin/plugin.json` and `skills/` must
appear at the ZIP root, with no enclosing `claude-faceless-shorts-creator-main/` folder. This
small plugin ZIP contains the manifest, five skills, their reference file, the README, and the
license. Keep this full source repository checked out and open in Codex as the working project;
the skill instructions operate on its `tools/`, `remotion/`, and media files.

From this repository root, run the following in PowerShell to build a ZIP that includes the
hidden `.codex-plugin` directory and uses `/` archive paths:

```powershell
py -c "import pathlib,zipfile; root=pathlib.Path('.').resolve(); files=[root/'.codex-plugin/plugin.json',root/'README.md',root/'LICENSE']+[p for p in (root/'skills').rglob('*') if p.is_file()]; z=zipfile.ZipFile(root.parent/'faceless-shorts-creator.zip','w',zipfile.ZIP_DEFLATED); [z.write(p,p.relative_to(root).as_posix()) for p in files]; z.close()"
```

The archive should contain `.codex-plugin/plugin.json` and `skills/<skill-name>/SKILL.md`
directly at its root. Current plugin ZIP submission limits are 100 MB compressed and 512 MB
uncompressed; packaging the skills separately keeps the complete example media in this source
checkout without inflating the plugin ZIP. See [OpenAI's plugin packaging guide](https://developers.openai.com/plugins/build/plugins)
for current import and packaging requirements.

…or rebuild an example: *"re-render short-5 and regenerate its voice"*.

To just explore the compositions visually: `cd remotion && npm run studio`.

## Repo layout

```
.claude/skills/   the original Claude Code skills, kept for compatibility
skills/           Codex plugin copies of those five skills
.codex-plugin/    Codex plugin manifest
tools/            Python: gen_voice, gen_sfx, gen_music, mix_sfx, mix_music, gen_image,
                  gen_clip, bakeoff_clip, cutout, capture_web, gen_chords
remotion/         the Remotion project — shared kits in src/lib/ (incl. collage.tsx),
                  one folder per video in src/shots/
media/library/    reusable assets: SFX clips + music beds (catalogued, loudness-normalized)
media/projects/   media for one specific video — incl. committed AI clips & collage layers
shorts/           the 12 TSX example productions
ai-shorts/        the generative track: blue-man/ (locked character) + IDEAS.md (cost tables)
vox-shorts/       the collage track: vox-1-coffee/ + DESIGN.md (the visual language)
brand.md          the style contract — make it yours
IDEAS.md          the TSX-shorts niche/idea bank
```

## License

MIT — see [LICENSE](LICENSE). Bundled SFX/music clips and example AI media were generated by
the repo author (ElevenLabs / fal / Gemini) and are redistributed here; per-clip provenance is
recorded in `media/library/*/catalog.json` and the per-shot `.json` sidecars.

<!-- lwh-footer -->

---

## 📘 The free book

This repo is one thing I built with AI. The book is the system underneath it.

**[Vibe Engineering Blocks](https://learnwithhasan.com/blocks/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=footer)** is my free 74-page book.
47 building blocks for shipping real apps with AI. One block per page, each with the exact
prompt to hand your AI.

Built by **[Hasan Aboul Hasan](https://learnwithhasan.com/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=footer)**. I build real products with AI and
write down exactly how.
[Guides](https://learnwithhasan.com/guides/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=footer) &nbsp;·&nbsp;
[YouTube](https://www.youtube.com/@HasanAboulHasan) &nbsp;·&nbsp;
[Community](https://learnwithhasan.com/community/?utm_source=github&utm_medium=readme&utm_campaign=claude-faceless-shorts-creator&utm_content=footer)
