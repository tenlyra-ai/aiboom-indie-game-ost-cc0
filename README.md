# 30 Royalty-Free CC0 Indie Game Soundtrack & Ambient Loops (Suno V6 · OGG + MP3 + 60s Loops)

![30 Royalty-Free CC0 Indie Game Soundtrack & Ambient Loops](cover_1920x1080.png)

> **Free CC0 pack made with aiboom.ai — generate your own custom studio game soundtracks (2 stereo tracks for $0.081 via REST API v1 & MCP, $9/mo Wholesale Club — 60–80% cheaper than Higgsfield & Runway, 100% auto-refund, 45 free credits).**

### Live Interactive Browser Audio Player
**[Launch Interactive Audio Player on GitHub Pages →](https://tenlyra-ai.github.io/aiboom-indie-game-ost-cc0/)**
Preview all **30 mastered stereo tracks** and **30 seamless 60-second loops** live in your browser, filter by genre or BPM, inspect real audio waveforms, copy engine import snippets, and download individual OGG/MP3 tracks.

---

## Why This Pack?

A production-ready, **100% CC0 Public Domain** collection of **30 pure instrumental indie game soundtracks** (**`120` mastered stereo audio files total**, **83.99 minutes** of original music) designed for **Unity, Unreal Engine 5, Godot 4, Web Audio, itch.io, and Steam** — including a dedicated **Cyber Tokyo & Neon Rain** suite built directly for our open-world Tokyo title **`STREETFALL`**.

- **License:** `CC0-1.0` Public Domain — zero royalties, zero attribution required, safe for commercial games, trailers, YouTube devlogs, and Twitch streams.
- **Studio Loudness Mastered (`-14.0 LUFS` / `-1.5 dBTP`):** Every track passes 2-pass linear EBU R128 loudness normalization so switching between menu, exploration, and boss tracks never jars players (`measured -14.32 to -14.18 LUFS`, max true peak `-1.12 dBTP`, RMS `-17.56 to -14.04 dBFS` — **30/30 QA verified**, zero clipping, zero dead silence).
- **Dual Formats + True Seamless 60s Loops:**
  - **Full Mastered OGG Vorbis (`-q:a 5`, 44.1 kHz Stereo):** Lightweight native game-engine format (`88.61 MB` all 30 tracks)
  - **Full Mastered 192kbps MP3 (44.1 kHz Stereo):** Universal web/video/preview format (`115.39 MB` all 30 tracks)
  - **60-Second Seamless Loops (`loops_60s/`, OGG + MP3):** Envelope-matched, sample-continuous equal-power crossfade wrap for zero-click infinite looping in game engines (`31.03 MB` OGG / `40.23 MB` MP3)

---

## Download (`v1.0.0` GitHub Release)

Grab the complete all-in-one bundle or any individual genre pack from **[GitHub Release `v1.0.0`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/tag/v1.0.0)**:

| Package | Archive | Size | Contents |
|---------|---------|-----:|----------|
| **Complete 30-Track Bundle (Recommended)** | [`aiboom-indie-game-ost-complete-30-pack-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-complete-30-pack-v1.0.0.zip) | `274.89 MB` | All 30 tracks (120 audio files: Full MP3 + Full OGG + 60s Loop OGG/MP3), interactive `index.html` player, `manifest.json`, `cover_1920x1080.png`, `LICENSE` |
| **Cyber Tokyo & Neon Rain** (`01_Cyber_Tokyo_Neon_Rain`) | [`aiboom-indie-game-ost-01_Cyber_Tokyo_Neon_Rain-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-01_Cyber_Tokyo_Neon_Rain-v1.0.0.zip) | `63.28 MB` | 6 full stereo OSTs (MP3 + OGG) + 6 seamless 60s loops (MP3 + OGG) — 24 files |
| **Cozy Indie Village** (`02_Cozy_Indie_Village`) | [`aiboom-indie-game-ost-02_Cozy_Indie_Village-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-02_Cozy_Indie_Village-v1.0.0.zip) | `55.20 MB` | 6 full stereo OSTs (MP3 + OGG) + 6 seamless 60s loops (MP3 + OGG) — 24 files |
| **Boss Battle & Action** (`03_Boss_Battle_Action`) | [`aiboom-indie-game-ost-03_Boss_Battle_Action-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-03_Boss_Battle_Action-v1.0.0.zip) | `52.58 MB` | 6 full stereo OSTs (MP3 + OGG) + 6 seamless 60s loops (MP3 + OGG) — 24 files |
| **Sci-Fi & Space Ambient** (`04_SciFi_Space_Ambient`) | [`aiboom-indie-game-ost-04_SciFi_Space_Ambient-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-04_SciFi_Space_Ambient-v1.0.0.zip) | `59.25 MB` | 6 full stereo OSTs (MP3 + OGG) + 6 seamless 60s loops (MP3 + OGG) — 24 files |
| **Retro Synthwave & Arcade** (`05_Retro_Synthwave_Arcade`) | [`aiboom-indie-game-ost-05_Retro_Synthwave_Arcade-v1.0.0.zip`](https://github.com/tenlyra-ai/aiboom-indie-game-ost-cc0/releases/download/v1.0.0/aiboom-indie-game-ost-05_Retro_Synthwave_Arcade-v1.0.0.zip) | `45.55 MB` | 6 full stereo OSTs (MP3 + OGG) + 6 seamless 60s loops (MP3 + OGG) — 24 files |

---

## Game Engine Quick Import

### 1. Unity (`2022+` / `Unity 6`)
1. Drop any `dist/<Genre>/ogg/*.ogg` or `dist/<Genre>/loops_60s/*_loop.ogg` into `Assets/Audio/OST/`.
2. In the Inspector for long BGM clips, set **Load Type → Streaming** and **Compression Format → Vorbis** (`Quality: 70`).
3. Attach to an `AudioSource` with `loop = true`:
```csharp
using UnityEngine;

public class BgmPlayer : MonoBehaviour {
    public AudioClip loopClip;
    void Start() {
        var src = gameObject.AddComponent<AudioSource>();
        src.clip = loopClip;
        src.loop = true;
        src.volume = 0.8f; // Pre-mastered to -14.0 LUFS
        src.Play();
    }
}
```

### 2. Godot 4 (`4.2+` / `4.3+`)
1. Copy `*.ogg` / `*_loop.ogg` into `res://audio/ost/`.
2. Select the `.ogg` file in **FileSystem → Import Dock → check `Loop` → Reimport**.
3. Play from an `AudioStreamPlayer`:
```gdscript
extends AudioStreamPlayer

func _ready() -> void:
    stream = preload("res://audio/ost/01_shibuya_neon_rain_drift_loop.ogg")
    volume_db = -3.0
    play()
```

### 3. Unreal Engine 5 (`5.3+` / `5.5+`)
1. Drag any `.ogg` file directly into `Content/Audio/OST/` (Unreal auto-imports OGG Vorbis as a `SoundWave`).
2. Double-click the `SoundWave` asset and enable **Looping = `true`** (or route through a **MetaSound Source** Wave Player with `Loop = true`).
3. Play via Blueprint **Spawn Sound 2D** or C++ `UGameplayStatics::SpawnSound2D(this, BgmWave, 0.85f);`.

### 4. Web Audio / HTML5 Games (Phaser, PixiJS, Three.js, Canvas)
```js
const bgm = new Audio("/audio/01_shibuya_neon_rain_drift_loop.ogg");
bgm.loop = true;
bgm.volume = 0.8;
window.addEventListener("pointerdown", () => bgm.play(), { once: true });
```

---

## Complete 30-Track Catalog

### 01 · Cyber Tokyo & Neon Rain (`01_Cyber_Tokyo_Neon_Rain`)

_Rain-soaked neo-Tokyo streets, midnight expressway pursuits, and skyline rooftop ambience — built for cyberpunk open-world games and STREETFALL._

| # | Track Title | BPM | Key | Mood | Full Duration | 60s Loop | LUFS / Peak | Scene Use |
|--:|-------------|----:|-----|------|--------------:|---------:|------------:|-----------|
| 01 | **Shibuya Neon Rain Drift** | `88` | `D minor` | Atmospheric / Rainy Exploration | `3:40` | `0:56` | `-14.3 / -2.1` | Open-world rainy Shibuya streets (STREETFALL) |
| 02 | **Shibuya Wet Asphalt Reflection** | `88` | `D minor` | Atmospheric / Rainy Exploration | `3:30` | `1:03` | `-14.3 / -2.4` | Open-world rainy Shibuya streets (STREETFALL) |
| 03 | **Shinjuku Midnight Pursuit** | `134` | `F minor` | Adrenaline / High-Speed Chase | `2:46` | `0:59` | `-14.2 / -2.1` | Midnight expressway pursuit & street races (STREETFALL) |
| 04 | **Expressway Turbo Overdrive** | `134` | `F minor` | Adrenaline / High-Speed Chase | `2:56` | `1:00` | `-14.2 / -1.6` | Midnight expressway pursuit & street races (STREETFALL) |
| 05 | **Rooftop Skyline Solitude** | `74` | `A minor` | Meditative / Rooftop Safehouse | `3:38` | `0:58` | `-14.2 / -1.8` | Skyscraper rooftop vantage & safehouse menu (STREETFALL) |
| 06 | **Neon Horizon Dusk** | `74` | `A minor` | Meditative / Rooftop Safehouse | `3:43` | `1:00` | `-14.3 / -1.7` | Skyscraper rooftop vantage & safehouse menu (STREETFALL) |

### 02 · Cozy Indie Village (`02_Cozy_Indie_Village`)

_Warm acoustic guitar, upright piano, Celtic lute, and gentle evening chimes crafted for farming sims, wholesome RPG towns, and taverns._

| # | Track Title | BPM | Key | Mood | Full Duration | 60s Loop | LUFS / Peak | Scene Use |
|--:|-------------|----:|-----|------|--------------:|---------:|------------:|-----------|
| 07 | **Sunlit Harvest Meadow** | `104` | `G major` | Cheerful / Sunny Farming Town | `2:38` | `1:00` | `-14.3 / -1.6` | Morning town square, farming & foraging |
| 08 | **Morning Dew Orchard** | `104` | `G major` | Cheerful / Sunny Farming Town | `2:22` | `0:58` | `-14.3 / -1.6` | Morning town square, farming & foraging |
| 09 | **Lantern Hearth Tavern** | `116` | `D major` | Warm / Tavern & Shopkeeper | `3:02` | `0:56` | `-14.3 / -1.6` | Village inn, item shop & crafting menu |
| 10 | **Fireside Innkeeper Waltz** | `116` | `D major` | Warm / Tavern & Shopkeeper | `2:47` | `0:59` | `-14.3 / -1.6` | Village inn, item shop & crafting menu |
| 11 | **Twilight Cottage Lullaby** | `78` | `C major` | Gentle / Evening Dialogue | `2:49` | `0:55` | `-14.3 / -1.6` | Evening village stroll & story dialogue |
| 12 | **Firefly Garden Dusk** | `78` | `C major` | Gentle / Evening Dialogue | `3:03` | `0:59` | `-14.3 / -1.7` | Evening village stroll & story dialogue |

### 03 · Boss Battle & Action (`03_Boss_Battle_Action`)

_Thunderous Japanese taiko drums, aggressive brass, blazing shamisen sword-duel riffs, and sweeping orchestral climaxes for high-stakes boss fights._

| # | Track Title | BPM | Key | Mood | Full Duration | 60s Loop | LUFS / Peak | Scene Use |
|--:|-------------|----:|-----|------|--------------:|---------:|------------:|-----------|
| 13 | **Shogun Taiko Colossus** | `142` | `E minor` | Epic / Orchestral Taiko Boss | `1:48` | `0:58` | `-14.2 / -2.0` | Colossus guardian boss encounter |
| 14 | **Iron Citadel Titan** | `142` | `E minor` | Epic / Orchestral Taiko Boss | `2:02` | `1:04` | `-14.2 / -2.5` | Colossus guardian boss encounter |
| 15 | **Crimson Katana Duel** | `156` | `D minor` | Intense / Fast Sword Duel | `2:26` | `1:02` | `-14.3 / -2.2` | Rival duel & high-speed melee combat |
| 16 | **Shadow Blade Clash** | `156` | `D minor` | Intense / Fast Sword Duel | `3:06` | `0:58` | `-14.2 / -2.2` | Rival duel & high-speed melee combat |
| 17 | **Eclipse Final Reckoning** | `138` | `C minor` | Dramatic / Endgame Climax | `2:58` | `1:00` | `-14.2 / -1.8` | Final boss phase 2 & dramatic climax |
| 18 | **Shattered Crown Climax** | `138` | `C minor` | Dramatic / Endgame Climax | `3:03` | `0:59` | `-14.3 / -1.7` | Final boss phase 2 & dramatic climax |

### 04 · Sci-Fi & Space Ambient (`04_SciFi_Space_Ambient`)

_Vast modular synth nebulae, serene orbital sanctuary pads, and sleek stealth hacking pulses for galaxy maps, sci-fi hubs, and menus._

| # | Track Title | BPM | Key | Mood | Full Duration | 60s Loop | LUFS / Peak | Scene Use |
|--:|-------------|----:|-----|------|--------------:|---------:|------------:|-----------|
| 19 | **Deep Nebula Odyssey** | `68` | `F# minor` | Vast / Deep Space Exploration | `3:38` | `0:57` | `-14.3 / -2.2` | Galaxy star map & deep space exploration |
| 20 | **Starlight Drift Horizon** | `68` | `F# minor` | Vast / Deep Space Exploration | `3:39` | `0:54` | `-14.3 / -2.0` | Galaxy star map & deep space exploration |
| 21 | **Orbital Station Sanctuary** | `82` | `Bb minor` | Calm / Orbital Hub World | `3:39` | `0:59` | `-14.3 / -1.7` | Space station hub, bridge & loadout screen |
| 22 | **Cryo Deck Serenity** | `82` | `Bb minor` | Calm / Orbital Hub World | `3:18` | `0:56` | `-14.3 / -1.7` | Space station hub, bridge & loadout screen |
| 23 | **Neural Grid Protocol** | `108` | `C# minor` | Sleek / Stealth & Main Menu | `2:18` | `1:00` | `-14.3 / -2.2` | Main title screen, hacking terminal & stealth |
| 24 | **Mainframe Stealth Pulse** | `108` | `C# minor` | Sleek / Stealth & Main Menu | `2:12` | `1:02` | `-14.3 / -2.8` | Main title screen, hacking terminal & stealth |

### 05 · Retro Synthwave & Arcade (`05_Retro_Synthwave_Arcade`)

_80s gated-reverb outrun driving anthems, upbeat 16-bit chiptune overworld themes, and funky neon arcade character-select grooves._

| # | Track Title | BPM | Key | Mood | Full Duration | 60s Loop | LUFS / Peak | Scene Use |
|--:|-------------|----:|-----|------|--------------:|---------:|------------:|-----------|
| 25 | **Sunset Outrun Highway** | `122` | `A minor` | Nostalgic / 80s Outrun Racing | `3:05` | `0:57` | `-14.3 / -1.9` | Retro arcade racer & night cruise level |
| 26 | **Chrome Turbo Midnight** | `122` | `A minor` | Nostalgic / 80s Outrun Racing | `2:50` | `0:57` | `-14.3 / -1.7` | Retro arcade racer & night cruise level |
| 27 | **Pixel Kingdom Quest** | `132` | `C major` | Joyful / 16-Bit Pixel Adventure | `1:01` | `0:54` | `-14.3 / -2.4` | Pixel platformer stage & RPG overworld |
| 28 | **Emerald Bit Overworld** | `132` | `C major` | Joyful / 16-Bit Pixel Adventure | `1:12` | `0:56` | `-14.3 / -1.6` | Pixel platformer stage & RPG overworld |
| 29 | **Neon Arcade Select** | `118` | `G minor` | Groovy / Arcade Select Screen | `2:14` | `0:58` | `-14.2 / -2.0` | Character select, multiplayer lobby & shop |
| 30 | **Insert Coin Lobby** | `118` | `G minor` | Groovy / Arcade Select Screen | `2:36` | `0:57` | `-14.2 / -2.2` | Character select, multiplayer lobby & shop |


---

## Automated Audio QA Audit Summary

Every file is verified programmatically via FFmpeg EBU R128 + Python/NumPy (`build_report.json`):

| Check | Target | Measured Result | Status |
|-------|--------|-----------------|--------|
| Track Count | `30` stereo tracks (`120` files) | `30/30` mastered | PASS |
| Integrated Loudness | `-14.0 LUFS` (`±1.0`) | `-14.32` to `-14.18 LUFS` | PASS |
| True Peak Ceiling | `<= -1.0 dBTP` (zero clipping) | Max `-1.12 dBTP` | PASS |
| Non-Silent RMS | `> -30.0 dBFS` | `-17.56` to `-14.04 dBFS` | PASS |
| Sample Rate & Channels | `44,100 Hz` Stereo (`2 ch`) | `100%` `44.1 kHz` Stereo | PASS |
| Seamless 60s Loops | Sample-continuous equal-power wrap | `30/30` verified | PASS |

---

## Generate Your Own Custom Game Soundtracks

Need boss music in 7/8 time, lo-fi fishing mini-game loops, or custom adaptive stems for your game?

**[aiboom.ai](https://aiboom.ai)** gives game developers direct **REST API v1 & MCP** access to **Suno V6** (`2` stereo tracks per run for **`$0.081`**) plus 55+ video and image models inside the **`$9/mo` Wholesale Club** (60–80% cheaper than Higgsfield & Runway, 100% auto-refund on failed runs, 45 free credits on sign-in).

---

## License

Dedicated to the Public Domain under **[CC0 1.0 Universal](LICENSE)**. Use it anywhere, commercially or personally, forever.
