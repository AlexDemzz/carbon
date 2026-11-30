# Carbon

Meeting transcripts that stay on your Mac.

Carbon is a free, native macOS app that sits in your menu bar and turns every meeting into a Markdown file on your Mac, ready for any AI agent. No sign-in, no bot, no cloud.

**[Download Carbon for Mac](https://carbon.alexandrejoly.me/download)** · [carbon.alexandrejoly.me](https://carbon.alexandrejoly.me)

<img src="docs/images/carbon-window.png" width="800" alt="Carbon's window: a list of Meetings on the left, and on the right the Meeting “Weekly design sync” with its date, length, app, language and participants, then its transcript by Speaker.">

## Why

On a call you want to listen, not take notes. When it ends, what was decided and who said they'd do what is gone, unless you let a note taker bot into the call or upload the audio to someone's cloud.

I wanted the transcript without the bot, as a plain file I could hand to an AI agent, so I built Carbon.

## How it works

- **It starts on its own.** When Zoom, Google Meet, Teams, Webex, FaceTime or any other meeting app starts using your microphone, Carbon starts transcribing. A notification says so, and for the whole meeting its menu bar icon becomes three bars that move with your microphone. Stop on that notification discards everything.
- **It hears both sides.** Carbon records your microphone as "Me" and the call's audio as the other participants, and transcribes both on your Mac with Apple's SpeechTranscriber.
- **It tells voices apart.** The other participants become Speaker A, Speaker B, Speaker C. Name a speaker once and Carbon remembers their Voice Print, so it names them in later meetings. On headphones, your microphone hears only you, so it stays Me, and Carbon learns your voice from it. When the sound plays on speakers, your microphone may be shared, as in a meeting room: each voice on it becomes its own Speaker, the call heard back through the speakers is left out, and Carbon recognizes you as Me from the voice it learnt on headphones. When it can't tell the voices apart, it falls back to Me and Them.
- **It hears which language you speak.** Carbon starts with your Mac's languages, which you can change in Settings. With several, it reads what it transcribes, all meeting long, and switches the meeting to the one you speak, on your Mac. You can still switch by hand from the menu bar.
- **It names the meeting.** With calendar access, Carbon takes the title and participants from the matching event.
- **It files a Markdown file.** When the call ends, each meeting becomes one file in `~/Carbon`, organized by year. Until the file is written, the meeting sits at the top of Carbon's window with a spinner and "Finishing…". Press <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>C</kbd> to copy its path and paste it into Claude Code, Codex or whatever you use.

Everything in this diagram happens on your Mac:

```mermaid
flowchart LR
    subgraph mac["On your Mac"]
        mic["Microphone<br/>(Me)"]
        them["Call audio<br/>(Them)"]
        stt["Live transcription<br/>Apple SpeechTranscriber"]
        diar["CarbonDiarizer helper<br/>FluidAudio, models included in the app"]
        prints[("Voice Prints")]
        cal["Calendar"]
        file["Markdown file<br/>~/Carbon"]
    end
    mic --> stt
    them --> stt
    mic -- "after the call" --> diar
    them -- "after the call" --> diar
    stt -- "words" --> file
    diar -- "Speaker A, B, C" --> file
    prints -. "names known voices" .-> file
    cal -. "title, participants" .-> file
```

Apple's SpeechTranscriber, built into macOS 26, writes the words as people speak. When the call ends, a small helper app inside Carbon, CarbonDiarizer, splits the other side's recorded audio into Speakers, and your microphone's too unless the whole meeting played on headphones. It uses [FluidAudio](https://github.com/FluidInference/FluidAudio), an open-source Swift library by Fluid Inference that runs speaker diarization models with Core ML. Those models were first published on Hugging Face under CC BY 4.0 and now ship inside Carbon, so diarization downloads nothing and your audio never leaves your Mac. For the little network traffic Carbon does make, see [Privacy](#privacy).

A meeting file looks like this:

```markdown
---
provider: Google Meet
id: 6F1C2B8E-0A51-4C3A-9E0B-1F2D3C4B5A61
date: 2026-10-27T10:00:00-04:00
title: Remote control kickoff
duration: 42:10
language: en-US
participants:
  - Dana Whitfield <dana@example.com>
  - Marcus Lee <marcus@example.com>
---

## Transcript

**Me** [0:00] Thanks for joining, let's get started with the remote control.

**Speaker A** [0:19] We met at the café last week and sketched the button layout.
```

Edit the file as you like. Carbon never rewrites your text: renaming a speaker or a meeting only touches the speaker labels or the title.

## Webhook

Off by default. Turn it on in Settings › Webhook, and when a meeting's file is first written, Carbon posts its details to your URL, so your own agent or n8n can start on it at once. A meeting Carbon recovers after quitting unexpectedly is sent at the next launch. Renaming, editing or deleting a meeting sends nothing, and turning the webhook on sends nothing for meetings already in your Library. An optional header authenticates Carbon: paste it whole, such as `Authorization: Bearer …`. It's kept in your Keychain. Send Test posts a sample `webhook.test` event, marked `"test": true`.

```http
POST <your URL>
Content-Type: application/json
webhook-id: msg_2D7A0C4E-91B3-4F6E-8C1D-5A9B3E7F2C10
webhook-timestamp: 1768485730
```

```json
{
  "type": "meeting.transcribed",
  "timestamp": "2026-01-15T15:02:10+01:00",
  "data": {
    "id": "6F1C2B8E-0A51-4C3A-9E0B-1F2D3C4B5A61",
    "title": "Remote control kickoff",
    "provider": "Google Meet",
    "start": "2026-01-15T14:30:00+01:00",
    "end": "2026-01-15T15:02:10+01:00",
    "durationSeconds": 1930,
    "language": "en-US",
    "participants": [{ "name": "Dana Whitfield", "email": "dana@example.com" }],
    "path": "2026/2026-01-15-remote-control-kickoff.md",
    "absolutePath": "/Users/you/Carbon/2026/2026-01-15-remote-control-kickoff.md"
  }
}
```

- The transcript isn't in the event: read the file at `absolutePath`, or at `path` inside your Library folder. The `id` is also in the file's frontmatter, and stays its key if you move the file.
- Reply with a 2xx status straight away and do the work afterwards. Anything else, a redirect or no answer within 30 seconds is a failure.
- Carbon retries a failed delivery for about 3 days, holding it while your Mac sleeps, is offline or Carbon is quit, then drops it and notifies you; a 410 drops it at once. Settings shows the last delivery. Changing the URL or turning the webhook off drops what's still waiting.
- The same event can arrive twice, for instance after a timeout. `webhook-id` stays the same on every retry: ignore an id you've already handled.
- `http://` works only on your local network, such as `http://192.168.1.10:5678`, and macOS asks once to let Carbon reach it. Anywhere else, use `https://`.

## Privacy

- Audio is processed only on your Mac, and deleted once the transcript is written, unless you turn on "Keep audio".
- Transcripts are plain files in a folder you choose. Voice Prints are numeric voice signatures stored only on your Mac, and you can delete them, or turn voice recognition off, in Settings.
- Debug mode, off by default, saves for each meeting every word heard, with its timings and the speaker it went to, in `~/Library/Application Support/Carbon/Debug`, out of your transcripts folder. Those files stay on your Mac; Settings shows them in the Finder, and deleting a meeting deletes its file.
- There's no account, no analytics and no server. The only network traffic is Sparkle checking for updates, Apple's own speech model downloads and, if you turn it on, the [webhook](#webhook) you set, which receives each meeting's details, such as its title, times, participants and file path, never its transcript.

You're responsible for telling others they're being recorded.

## Install

Requires macOS 26 or later on a Mac with Apple silicon.

1. [Download the DMG](https://carbon.alexandrejoly.me/download). It's signed and notarized.
2. Drag Carbon to Applications and open it. It shows up in your menu bar.
3. Allow microphone, system audio recording and calendar access when macOS asks.

Carbon updates itself with [Sparkle](https://sparkle-project.org).

## Build from source

You need macOS 26 or later on Apple silicon, Xcode 26 or later and [XcodeGen](https://github.com/yonaskolb/XcodeGen) 2.46 or later, the first to pass package traits to Xcode. `Carbon.xcodeproj` is generated from `project.yml`.

```sh
brew install xcodegen
xcodegen generate
open Carbon.xcodeproj
```

Every rule and file format lives in the `CarbonCore` Swift package, which you can test without the app:

```sh
cd CarbonCore && swift test
```

The release pipeline's own pieces have their own tests: the appcast script in `scripts/release` (`python3 -m unittest`) and the download Worker in `worker/` (`npm ci && npm test`).

Try system audio capture from the built app, not from a terminal: launched from a terminal, Carbon's audio permission belongs to the terminal.

## Acknowledgements

Speaker diarization by [FluidAudio](https://github.com/FluidInference/FluidAudio). Its models ship inside Carbon (`App/DiarizationModels`): [Fluid Inference's Core ML conversion](https://huggingface.co/FluidInference/speaker-diarization-coreml) of pyannote's [speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1), modified for Apple platforms, with work by pyannote, WeSpeaker and BUT Speech@FIT. The models are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see `App/DiarizationModels/speaker-diarization/NOTICE.md`.

Speech is told from music and noise, to count how many words the transcript should hold per second of speech when identifying the Meeting Language, by [Silero VAD](https://github.com/snakers4/silero-vad) in [Fluid Inference's Core ML conversion](https://huggingface.co/FluidInference/silero-vad-coreml), licensed MIT. It ships inside Carbon (`App/SpeechGateModel`).

## License

Carbon is released under the [MIT License](LICENSE). The bundled diarization models keep their own CC BY 4.0 licence, and the speech gate model its MIT licence, as noted above.
