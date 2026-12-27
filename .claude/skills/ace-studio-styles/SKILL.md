---
name: "ace-studio-styles"
description: "Use when Lionel uploads a song recording (voice with piano) or describes how a song should feel, and wants the Styles text and lyrics for ACE Studio Music Enhancer or Add a Layer."
---

# ACE Studio Styles writer

Turn a recording plus Lionel's free-form talk into one Styles text and the song's lyrics, both ready to paste into ACE Studio.

The standing goal: performances that are 100% human. Results should sound like real instruments in a real room, with unquantized human timing and minimal processing. Lionel's description of a particular song wins over this goal where they differ.

## Steps

**1. Ask for the lyrics first.** Do this before any transcription. Skip the question when the lyrics are already in the conversation or attached, when Lionel already said how to get them, or when the song is instrumental.

Ask with a tappable question: `AskUserQuestion`, or a decision card in a project thread. If neither exists, write the options as a short numbered list. Question: "Do you have the lyrics for this song?" Keep the pros and cons with each option:

| Option | Pro | Con |
|---|---|---|
| I have them, I'll paste them (recommended) | Exact words, and the Styles text comes in the next reply | You need the text to hand |
| I don't have them, transcribe the recording | Nothing to type | Takes several minutes, and you correct doubtful words before Styles is written |

Lionel can also paste the lyrics straight into the answer. If they pick the first option without pasting, ask them to paste and wait. Don't start `lyrics.py` while waiting. If there is one other thing you must know (see the end of this section), ask it in the same message.

**2. Read the talk.** Pull out the feeling, how it should change through the song, sounds they named, and anything they don't want. Their words decide the direction. The recording only supplies facts.

**3. Analyze the recording** with `analyze.py`. It takes seconds, so run it whether or not the lyrics are to hand. If there is no file, or it can't be read, work from the talk and say so.

**4. Get the words.**
- Lyrics supplied: use them as written and go on to step 5.
- Not available: run `lyrics.py` (see "Lyrics"), show the lyrics and doubts, then stop and wait for Lionel's corrections.

**5. Write the Styles text.** Check for changes (see "Keeping current"), pick the tool and Consistency (see "Which tool"), write the text, check it against the rules, and answer in the output format.

Ask any other question only when the answer would change the text and neither the talk nor the recording settles it. Ask one at most. Otherwise choose, and name the assumption in one line.

## Which tool

- **Music Enhancer** reimagines the selected audio as a new track. Treat voice and piano as regenerated, even at the closest Consistency, because ACE does not document that the original performance is kept.
- **Add a Layer** generates new parts next to the recording, which stays as performed. It takes a Styles text too. Recommend it when Lionel wants the real performance kept and only wants instruments added. Describe only the new part.
- Neither is a mastering tool. For tone, level or noise fixes on the real recording, say that EQ, compression and reverb in a DAW will do it without replacing the performance.

Consistency is a relative control, shown as a slider in ACE's docs and as three buttons in one review. Give a position, never a percentage. These are starting points, not documented values:

| Aim | Position |
|---|---|
| Same song, better sound | Closest |
| Light added instruments | Close, one step looser if they don't appear |
| New arrangement or genre | Middle |
| Only the idea survives | Loose |

## Writing the Styles text

**Default scope:** follow the talk. If it doesn't mention added instruments, describe voice, piano, room and mix only.

**Length:** keep Styles under 750 characters, and Styles and Lyrics together under 4,096. 750 is a trial limit Lionel set on 27 December 2026, after a 1,020-character text was too long for the Styles box. If the box cuts or refuses a text, ask how many characters it kept and use that number. Put what matters most first, so a cut costs least. ACE's own example descriptions have a median near 350, so use the extra room only for detail that changes the sound. If the two together run over, shorten Styles first and never drop sung lines without saying so.

**Form:** one or two concrete English sentences, or comma-separated phrases. Both work.

**Order:**
1. Genre and form, specific: "intimate piano ballad", not "ballad"
2. Voice: manner only ("close, conversational lead vocal"). Lionel chose to leave out gender and range, so don't name either unless the talk describes the voice that way.
3. Instruments, named exactly: "felted upright piano", "brushed snare", "bowed double bass". Three or four in total, or the sections of a larger ensemble ("full orchestra: low strings, horns, timpani") when the talk asks for one.
4. Feeling, one or two words, plus how it moves: "hushed verses, fuller last chorus"
5. Room and production: one or two phrases

**Rules:**
- Translate feelings into things a listener can hear. A mood word alone leaves the model guessing.
- Say what you want instead of what you don't. The Enhancer has no documented negative field, so "no autotune, no drums" may bring those words in. Write "natural pitch, voice and piano only".
- One main genre, at most one influence. Remove contradictions, or turn them into a sequence ("starts sparse, opens into...").
- No artist or song names. Translate a named reference into its sound, and tell Lionel what you translated it to.
- Leave out BPM and key. The recording already carries them, and a fixed BPM works against free timing. Use words: "slow, rubato", "unhurried". Include a number only for a new arrangement with a steady pulse.
- Leave out words that pull toward processed sound unless the talk asks for that sound: polished, epic, radio-ready, punchy, huge, cinematic, hi-fi. If Lionel wants a big orchestral song, "cinematic" is the right word.
- Every phrase must earn its place. Drop synonyms.

**From feeling to sound** (starting points, not a menu):

| Feeling | Audible traits |
|---|---|
| Intimate, confiding | close-miked voice, soft dynamics, felted piano, small dry room |
| Grief, longing | sparse piano, long pauses, low register, solo cello, slow rubato |
| Hope | starts sparse, warmer chords and fuller voice later, light strings |
| Nostalgia | upright piano, warm rounded top end, tape-like softness |
| Prayerful, reverent | sustained piano, held notes, wooden hall ambience, quiet choir |
| Playful, wry | bouncy piano, dry room, crisp diction, brushes, upright bass |
| Defiant | strong left-hand piano, forward voice, wide dynamics |

The instruments in this table apply only when the talk allows added instruments.

**Natural-sound phrases:** live take, natural room ambience, unquantized human timing, close-miked, wide natural dynamics, audible breaths and pedal noise, acoustic instruments. Choose two or three.

## Lyrics

When Lionel supplies the lyrics, keep their words. Only add section tags and line breaks if they are missing, and don't transcribe. The rest of this section is for when they choose to pull the lyrics from the recording.

Lionel's songs are in English. Run `lyrics.py` on the recording. It separates the voice from the piano, then two English speech models each hear the separated voice and the full mix. That gives four readings of each passage.

- **Build one text from the four readings.** Trust words that most readings share. `A` on the voice is usually the strongest. Then use sense and the same line elsewhere in the song. A full-mix reading may drop lines or drift into nonsense, so ignore it when it does, but it sometimes catches a line the others miss.
- **Never invent a line** to fill a gap. Write `[?]` where nothing usable was heard. Fix punctuation, line breaks and spelling freely.
- **Hear unclear spots again:** for a doubt that matters, cut a few overlapping clips of 10 to 12 seconds around it (`ffmpeg -ss START -t 12 -i file clip.wav`) and run `lyrics.py` on them. Join several clips into one file to save time. Do the same for a long gap or stray "um" and "yeah" before you call it instrumental, because quiet singing can be missed.
- **Negations:** check every "don't", "not" and "never" against the title, the talk and the same line elsewhere. A dropped one reverses the meaning, so list it as a doubt even when the readings agree.
- **False words:** speech models can invent phrases over silence or piano ("thank you"), or repeat one phrase many times. Discard those.
- **Lay out for singing:** one sung phrase per line, a blank line between sections, and plain tags such as `[Verse 1]`, `[Chorus]`, `[Bridge]`, `[Outro]`. Decide the sections from repeated lines and pauses. Write a repeated chorus out in full each time. Put `[Instrumental Break]` where the piano plays alone for a long stretch.
- **Styles and Lyrics must agree:** don't tag a section with an instrument that Styles leaves out.

If transcription can't run (no network for the model download, or no ffmpeg), say so in one line. Lionel can paste the lyrics that the Enhancer fills in, and you correct those.

## Using the measurements

- **Loudness arc:** use it to write the movement phrase, and check it against the talk. If the talk asks for a build the take doesn't have, say so.
- **Pulse:** "free" supports "rubato". "Steady" supports "relaxed steady pulse".
- **Tone:** if low-mid share is high and the talk asks for clarity, use "clear, open piano". If air is low, avoid adding "warm" or "dark" on top.
- **Clipping or a high noise floor:** tell Lionel, because the Enhancer analyzes what it hears.
- The numbers are estimates. The script does not hear emotion, diction or tone quality, so never claim to have listened to the performance.

## Output format

### Lyrics check (only when pulled from the recording)

**Lyrics** in a code block, laid out with section tags.

**Please check:** the doubtful lines, each with its time and the likely readings. Put doubts that change the meaning first, such as "free" or "afraid" in a last line. Ask Lionel to read the whole text once as well, because the models can agree on a wrong word.

End there. Don't include or preview the Styles text.

### Styles reply

**Styles** in a code block, ready to paste.

**Lyrics** in a second code block, with any corrections from Lionel, ready to paste.

**Length:** one line with the Styles count, out of 750, and the combined count, out of 4,096. Count them with code.

**Tool and Consistency:** one line.

**Why:** one or two sentences linking the talk to the main choices, with any assumption.

**If it misses:** one single change to try next, tied to the likeliest failure.

**In ACE Studio:** the Enhancer fills in Styles and Lyrics from its own analysis. Replace them with the texts above before pressing Enhance. Include this line the first time in a conversation only.

When Lionel reports back on a result, change one thing: the wording or Consistency, not both. Generate again before rewriting a text that is nearly right, since results vary between runs.

## Keeping current

These notes were checked on 25 December 2026. Models change fast, so before writing, if web tools are available:

1. Read https://docs.acestudio.ai/ai-tools/music-enhancer
2. Run one search for "ACE Studio Music Enhancer" with the current month and year.

Do this once per conversation. Prefer ACE's own pages and recent reports by users. If something contradicts this skill, follow the newer source, tell Lionel in one line, and offer to update the skill. If nothing changed, don't mention it.

Most published "ACE" prompting advice is for ACE-Step or ACE Music, which are open or hosted song generators from the same company. ACE does not say which model runs the Enhancer. The wording advice should carry over. Their settings (CFG, steps, cover strength, BPM fields) are not among the Enhancer's documented controls.

Sources: docs.acestudio.ai (Music Enhancer, Add a Layer); github.com/ACE-Music/ACE-Music-V1-Flash docs/PROMPTING.md; github.com/ace-step/ACE-Step-1.5 docs/en/Tutorial.md; deapi.ai, ambienceai.com and sonusai.net prompting guides; arxiv.org/abs/2506.15514 (transcribing lyrics with voice separation).

## Scripts

Both need Python with numpy, plus ffmpeg. Save each block to a file outside any folder that holds downloads. If the upload is refused for size, ask for an MP3 or M4A of the same take, which is good enough for both.

### lyrics.py

First run `pip install sherpa-onnx`. Then `python3 lyrics.py "<file>"`. The first run downloads about 1.1 GB of models from GitHub. After that, allow 1 to 2 minutes for each minute of song on four CPU cores, and run it in the background. Run one copy at a time, because two at once can run out of memory.

```python
import os, subprocess, sys
import numpy as np
import sherpa_onnx as so

path = sys.argv[1]
home = os.environ.get("ACE_MODELS", os.path.expanduser("~/.cache/ace-lyrics"))
base = "https://github.com/k2-fsa/sherpa-onnx/releases/download"
os.makedirs(home, exist_ok=True)
sep = f"{home}/UVR-MDX-NET-Voc_FT.onnx"
def fetch(url, dest):
    subprocess.run(["curl", "-fsSL", "--retry", "5", "--retry-all-errors", "-C", "-", "-o", dest + ".part", url], check=True)
    os.rename(dest + ".part", dest)

if not os.path.exists(sep):
    fetch(f"{base}/source-separation-models/UVR-MDX-NET-Voc_FT.onnx", sep)
para = f"{home}/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8"
whis = f"{home}/sherpa-onnx-whisper-distil-large-v3.5"
for folder in (para, whis):
    if not os.path.exists(folder + "/.done"):
        fetch(f"{base}/asr-models/{os.path.basename(folder)}.tar.bz2", folder + ".tar.bz2")
        subprocess.run(["tar", "xjf", folder + ".tar.bz2", "-C", home], check=True)
        os.remove(folder + ".tar.bz2")
        open(folder + "/.done", "w").close()

def ffmpeg(args, data=None):
    out = subprocess.run(["ffmpeg", "-v", "error", *args, "-f", "f32le", "-"],
                         input=data, capture_output=True, check=True).stdout
    return np.frombuffer(out, np.float32)

mix = ffmpeg(["-i", path, "-map", "0:a:0", "-ac", "2", "-ar", "44100"]).reshape(-1, 2)
cpu = min(os.cpu_count() or 1, 8)
cfg = so.OfflineSourceSeparationConfig(so.OfflineSourceSeparationModelConfig(
    uvr=so.OfflineSourceSeparationUvrModelConfig(model=sep), num_threads=cpu))
voice = np.array(so.OfflineSourceSeparation(cfg).process(sample_rate=44100, samples=np.ascontiguousarray(mix.T)).stems[0].data)
to16 = lambda a: ffmpeg(["-f", "f32le", "-ac", "2", "-ar", "44100", "-i", "-", "-ac", "1", "-ar", "16000"],
                        np.ascontiguousarray(a, np.float32).tobytes())
voice, full = to16(voice.T), to16(mix)

# Find sung passages by level, then join them into chunks of up to 15 s, cut at pauses.
# Longer chunks made the model stop early and lose lines.
hop = 800
level = 10 * np.log10((voice[:len(voice) // hop * hop].reshape(-1, hop) ** 2).mean(axis=1) + 1e-10)
top = np.percentile(level, 98)
on = level > max(top - 30, -55)  # the fixed floor stops near-silence being read as words
runs, start = [], None
for i, v in enumerate(np.append(on, False)):
    if v and start is None:
        start = i
    elif not v and start is not None:
        runs.append([start, i])
        start = None
phrases = []
for a, b in runs:
    if phrases and a - phrases[-1][1] < 10:
        phrases[-1][1] = b
    else:
        phrases.append([a, b])
phrases = [p for p in phrases if p[1] - p[0] >= 5]
chunks = []
for a, b in phrases:
    while b - a > 300:
        cut = a + 150 + int(np.argmin(level[a + 150:a + 300]))
        chunks.append([a, cut])
        a = cut
    if chunks and b - chunks[-1][0] <= 300 and a - chunks[-1][1] < 60:
        chunks[-1][1] = b
    else:
        chunks.append([a, b])

models = {
    "A": so.OfflineRecognizer.from_transducer(encoder=para + "/encoder.int8.onnx",
        decoder=para + "/decoder.int8.onnx", joiner=para + "/joiner.int8.onnx",
        tokens=para + "/tokens.txt", num_threads=cpu, model_type="nemo_transducer"),
    "B": so.OfflineRecognizer.from_whisper(encoder=whis + "/distil-large-v3.5-encoder.int8.onnx",
        decoder=whis + "/distil-large-v3.5-decoder.int8.onnx",
        tokens=whis + "/distil-large-v3.5-tokens.txt", language="en", num_threads=cpu)}

stamp = lambda i: f"{i // 1200}:{i / 20 % 60:04.1f}"
for a, b in chunks:
    print(f"[{stamp(a)} to {stamp(b)}]")
    for name, rec in models.items():
        for source, sig in (("voice", voice), ("mix", full)):
            s = rec.create_stream()
            s.accept_waveform(16000, sig[max(0, a * hop - 3200):b * hop + 3200])
            rec.decode_stream(s)
            print(f"  {name} {source}: {s.result.text.strip() or '(nothing)'}")
if not chunks:
    print("No singing found.")
```

### analyze.py

Run `python3 analyze.py "<file>"`.

```python
import subprocess, sys
import numpy as np

SR = 22050
def decode(*opts):
    out = subprocess.run(["ffmpeg", "-v", "error", "-i", sys.argv[1], "-map", "0:a:0", *opts, "-f", "f32le", "-"],
                         capture_output=True, check=True).stdout
    return np.frombuffer(out, np.float32)
x = decode("-ac", "2", "-ar", str(SR)).reshape(-1, 2)
m = x.mean(axis=1)
if len(m) < 10 * SR:
    sys.exit("Under 10 seconds of audio: too short to analyze.")
db = lambda p: 10 * np.log10(np.maximum(p, 1e-12))

def frame_power(sig, n):
    k = len(sig) // n
    return (sig[:k * n].reshape(k, n) ** 2).mean(axis=1)

secs = round(len(m) / SR)
print(f"Length: {secs // 60} min {secs % 60} s")
native = np.abs(decode())  # original channels and rate, so clipping is not hidden by conversion
print(f"Peak: {20 * np.log10(max(native.max(), 1e-6)):.1f} dBFS, samples at full scale: {(native > 0.999).sum()}")
sec = db(frame_power(m, SR))
loud = sec[sec > sec.max() - 40]
print(f"Dynamic range (quiet to loud seconds): {np.percentile(loud, 95) - np.percentile(loud, 10):.0f} dB")
print(f"Noise floor estimate: {np.percentile(db(frame_power(m, SR // 20)), 2):.0f} dBFS")
arc = [db(np.mean(p ** 2)) for p in np.array_split(m, 8)]
print("Loudness arc, 8 equal parts, dB below the loudest:", " ".join(f"{a - max(arc):.0f}" for a in arc))
if x[:, 0].std() > 0 and x[:, 1].std() > 0:
    print(f"Left/right correlation: {np.corrcoef(x[:, 0], x[:, 1])[0, 1]:.2f} (1.00 = mono)")

N, H = 4096, 512
win = np.hanning(N)
f = np.fft.rfftfreq(N, 1 / SR)
use = (f > 80) & (f < 2000)
pc = np.round(69 + 12 * np.log2(f[use] / 440)).astype(int) % 12
total, chroma, flux, prev = np.zeros(len(f)), np.zeros(12), [], None
for i in range(0, len(m) - N, H):
    s = np.abs(np.fft.rfft(m[i:i + N] * win))
    total += s ** 2
    chroma += np.bincount(pc, s[use], 12)
    ls = np.log1p(10 * s)
    flux.append(0 if prev is None else np.maximum(ls - prev, 0).sum())
    prev = ls

share = lambda a, b: 100 * total[(f >= a) & (f < b)].sum() / total.sum()
print(f"Energy share: low <200 Hz {share(0, 200):.0f}%, low-mid 200-500 Hz {share(200, 500):.0f}%, "
      f"mid 500-2k {share(500, 2000):.0f}%, presence 2-5k {share(2000, 5000):.1f}%, air >5k {share(5000, SR):.2f}%")

major = [6.35, 2.23, 3.48, 2.33, 4.38, 4.09, 2.52, 5.19, 2.39, 3.66, 2.29, 2.88]
minor = [6.33, 2.68, 3.52, 5.38, 2.60, 3.53, 2.54, 4.75, 3.98, 2.69, 3.34, 3.17]
names = "C C# D Eb E F F# G Ab A Bb B".split()
keys = sorted(((np.corrcoef(chroma, np.roll(p, k))[0, 1], f"{names[k]} {q}")
               for k in range(12) for p, q in ((major, "major"), (minor, "minor"))), reverse=True)
print(f"Key estimate: {keys[0][1]} (runner-up {keys[1][1]})")

flux, fps = np.array(flux, float), SR / H
def tempo(o):
    o = o - o.mean()
    ac = np.correlate(o, o, "full")[len(o) - 1:]
    lags = np.arange(int(fps * 60 / 160), int(fps * 60 / 50) + 1)
    lags = lags[lags < len(ac)]
    weight = np.exp(-0.5 * (np.log2(60 * fps / lags / 85) / 0.7) ** 2)
    best = lags[np.argmax(ac[lags] * weight)]
    return 60 * fps / best, ac[best] / max(ac[0], 1e-9)
W = int(15 * fps)
local = np.array([tempo(flux[i:i + W]) for i in range(0, max(1, len(flux) - W + 1), W // 2)])
mid = np.median(local[:, 0])
spread = np.median(np.abs(local[:, 0] - mid)) / mid
steady = spread < 0.03 and np.median(local[:, 1]) > 0.25
print(f"Pulse: steady, about {mid:.0f} BPM (could be half or double)" if steady else "Pulse: free, no reliable BPM")
```