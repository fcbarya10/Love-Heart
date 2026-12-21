# 💖 Love Heart

**A glowing 3D heart made entirely of "I love you", written in 28 languages, spinning slowly in the dark.**

Hundreds of phrases are scattered across the screen. They swirl inwards and gather into a puffy 3D heart, while stars fly in with them and a sheen of light sweeps across. Then the heart turns slowly, pausing a moment each time it faces you. The words lean and squash as they turn edge-on, the back of the heart fades into shadow, and sparkles flash across its surface in a soft neon pink glow. Everything is drawn from real text, in one Python file.

<p align="center">
  <img src="assets/preview.webp" width="360" alt="Animated preview of the love heart: phrases swirl in and gather into a 3D heart that spins in a pink glow">
</p>

<p align="center"><sub>Preview at reduced size and frame rate. The real render is 1440×2560 at 30 FPS.</sub></p>

## The 15-second loop

| Scatter | Swirl | Gather | Sheen | Turn | Edge-on |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="assets/1-scatter.png" width="130" alt="Phrases scattered across the screen"> | <img src="assets/2-swirl.png" width="130" alt="Phrases swirling inwards"> | <img src="assets/3-gather.png" width="130" alt="The phrases gathering into a heart"> | <img src="assets/4-sheen.png" width="130" alt="A sheen of light sweeping across the finished heart"> | <img src="assets/5-turn.png" width="130" alt="The heart turning to one side"> | <img src="assets/6-edge.png" width="130" alt="The heart seen edge-on"> |
| Phrases are scattered in the dark | They swirl inwards | They gather into a heart | A sheen of light sweeps across | The heart turns | It passes edge-on and comes round again |

The first 3 seconds gather the words into the heart. In the 12-second loop the heart makes a half turn, lingering briefly when it faces you. Its back is a mirror image of its front, so it ends facing you again and the video loops seamlessly.

## 28 ways to say "I love you"

| | | | |
| --- | --- | --- | --- |
| I love you | Te amo | Je t'aime | Ti amo |
| Ich liebe dich | Eu te amo | Amo te | Σ' αγαπώ |
| Я тебя люблю | 愛してる | 사랑해요 | 我爱你 |
| أحبك | אני אוהב אותך | मैं तुमसे प्यार करता हूँ | ฉันรักคุณ |
| Ik hou van jou | Jag älskar dig | Kocham cię | Səni sevirəm |
| Nakupenda | Rakastan sinua | Te iubesc | Szeretlek |
| Ég elska þig | Is breá liom thú | Я тебе кохаю | Anh yêu em |

English, Spanish, French, Italian, German, Portuguese, Latin, Greek, Russian, Japanese, Korean, Chinese, Arabic, Hebrew, Hindi, Thai, Dutch, Swedish, Polish, Azerbaijani, Swahili, Finnish, Romanian, Hungarian, Icelandic, Irish, Ukrainian and Vietnamese.

<p align="center">
  <img src="assets/closeup-words.png" width="420" alt="Close-up of the heart's surface covered in phrases in many languages">
  <img src="assets/closeup-scripts.png" width="420" alt="Close-up showing Thai, Arabic, Hebrew, Hindi and Japanese phrases among the others">
</p>

<p align="center"><sub>Close-ups at full resolution. Latin, Cyrillic, Greek, Arabic, Hebrew, Devanagari, Thai, Japanese, Korean and Chinese scripts sit side by side.</sub></p>

## Features

- **Made of real text.** Every word is rendered in the right font for its script, with proper shaping for Hindi, Thai, Japanese, Korean and Chinese.
- **A puffy 3D heart.** The words are packed row by row into a classic heart outline, on a front and a back face that bulge outwards like a cushion. A second, dimmer layer sits beneath, and a rim of smaller words runs around the edge.
- **Real perspective.** Words grow as they come towards you, squash as they turn edge-on, and fade into shadow on the far side, with soft lighting from the upper left.
- **A swirling entrance.** Every phrase and 120 stars spiral in from a scattered cloud and settle into place, followed by a sweeping sheen of light.
- **Sparkles and glow.** 70 stars twinkle around the heart, 180 glints flash across its surface, and a neon pink glow spreads around it.
- **Seamless spin.** The back of the heart mirrors the front, so a half turn brings it back to facing you, with a slight pause at the front, and the video loops without a jump.
- **Live preview and video export.** Watch it in a resizable window, or save an MP4 that's ready for Instagram, TikTok or YouTube Shorts.

## Requirements

- Python 3 (tested with Python 3.13)
- [NumPy](https://numpy.org/), [pygame-ce](https://pyga.me/) and [imageio with ffmpeg](https://imageio.readthedocs.io/)
- Fonts for all the scripts (see [Fonts](#fonts))

## Setup

```bash
py -m pip install numpy pygame-ce "imageio[ffmpeg]"
```

Or install from the requirements file:

```bash
py -m pip install -r requirements.txt
```

> On macOS or Linux, use `python3` in place of `py`.

## Live preview

```bash
py python/love_heart.py
```

The animation plays straight away, drawn live. You can resize the window and it redraws to fit.

| Key | Action |
| --- | --- |
| `Space` | Pause or resume |
| `R` | Restart from the beginning |
| `S` | Record a lossless video |
| `Shift` + `S` | Record a video for social media |
| `Esc` | Cancel a recording, or quit |

While recording, the window shows each frame as it's saved at full size, with the progress in the title bar.

## Record the video

```bash
py python/love_heart.py --export social
```

This renders the full 15-second loop without opening a window and saves it to `video/love_heart.mp4`, showing the frame count as it goes.

| Option | What it does |
| --- | --- |
| `--export social` | High-quality H.264 MP4 (yuv420p, CRF 14, fast start), plays everywhere and is ready to upload |
| `--export lossless` | Lossless H.264 RGB MP4 for editing, saved as `video/love_heart_lossless.mp4` |
| `--scale 2` | Render at 4K (2160×3840). Any value from 0.2 to 4 works. The default is 1.333 (1440×2560). |

For example, a 4K social video:

```bash
py python/love_heart.py --export social --scale 2
```

## Fonts

On Windows the script uses the built-in fonts: Segoe UI, Yu Gothic, Malgun Gothic, Microsoft YaHei, Nirmala UI and Leelawadee UI. On macOS and Linux it looks for alternatives such as Hiragino, Apple Gothic, PingFang or Noto Sans.

If some phrases show up as empty boxes, a font for that script is missing. Installing the free [Noto fonts](https://fonts.google.com/noto) fixes it. On Ubuntu or Debian:

```bash
sudo apt install fonts-noto-core fonts-noto-cjk
```

> The images in this README were rendered on Linux with Noto fonts, so the lettering looks slightly different from a render on Windows.

## How it works

1. **Shape the heart.** A smooth heart outline is computed from the classic heart curve. Each phrase is measured in its own font, then phrases are packed row by row inside the outline, front and back, with a rim of words around the edge.
2. **Give it depth.** Each word sits on a surface that bulges outwards towards the middle of the heart, so the heart looks puffy, and each word gets a surface direction for lighting.
3. **Animate it.** During the intro each word flies along a spiral from a scattered position into its place. Afterwards the whole heart turns around its vertical axis.
4. **Project and light it.** Every word is projected with perspective, sized and squashed by how it faces the camera, shaded by a soft key light, and dimmed on the far side.
5. **Draw it.** Words are drawn from back to front as tinted text, then the sheen, the sparkles and a two-layer neon glow are added on top.

## Make it your own

All the settings are plain constants at the top of `python/love_heart.py`. A few worth playing with:

| Setting | What it changes |
| --- | --- |
| `USERNAME` | The signature in the bottom-left corner |
| `PHRASES` | The phrases and which font group each uses. Add your own, like a name or a message. |
| `PALETTE`, `NEON_GLOW`, `STAR_COLOR` | Colours of the words, the glow and the sparkles |
| `PHRASE_SIZE` | Size of the words. Smaller means more of them. |
| `THICKNESS` | How puffy the heart is |
| `LOOP_SECONDS`, `FRONT_LINGER` | How fast the heart turns, and how long it pauses at the front |
| `GLITTER_STARS`, `AMBIENT_STARS`, `GATHER_STARS` | How many sparkles on the surface, around the heart and in the entrance |
| `GLOW`, `GLOW_WIDE` | Strength of the neon glow |
| `INTRO_SECONDS`, `FPS` | Length of the entrance and the frame rate |

## Project structure

```
love-heart/
├── python/
│   └── love_heart.py   # the whole animation: heart layout, 3D spin, glow, preview, export
├── assets/             # images used in this README
├── video/              # exported videos are saved here (not committed)
├── requirements.txt
├── LICENSE
└── README.md
```

## Notes

- The messages the script prints in the terminal are in Turkish.
- Exported videos go to the `video/` folder next to `python/`, which `.gitignore` keeps out of the repository.

## License

Released under the [MIT License](LICENSE). You're free to use, change and share this project, including in your own work, as long as you keep the copyright notice.
