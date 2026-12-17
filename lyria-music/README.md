# Lyria 4 and Lyria 3.5 music — Flow Music API batch generation (Node.js)

Batch-generate full songs with Google's [Lyria 4 and Lyria 3.5](https://deepmind.google/models/lyria/) through the [Flow Music API](https://useapi.net/docs/api-flowmusic-v1?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api) by [useapi.net](https://useapi.net/?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api).

Listen to six Lyria 4 songs and see their requests: **[How to Generate Songs with the Lyria 4 API](https://useapi.net/docs/articles/lyria-4-api?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api)**

Step-by-step walkthrough (written for Lyria 3 Pro, the steps are the same): **[How to Generate AI Music with Lyria 3 Pro via the Flow Music API](https://useapi.net/docs/articles/flowmusic-bash?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api)**

`flowmusic.mjs` reads prompts from `prompts.json`, submits each song to [`POST /music`](https://useapi.net/docs/api-flowmusic-v1/post-flowmusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api) in async mode, polls [`GET /jobs/{jobid}`](https://useapi.net/docs/api-flowmusic-v1/get-flowmusic-jobs-jobid?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api), and downloads every finished track.

## Prerequisites

- [Node.js](https://nodejs.org) v21 or newer (no dependencies to install — uses built-in `fetch`)
- A useapi.net [API token](https://useapi.net/docs/start-here/setup-useapi?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api)
- A connected [Flow Music account](https://useapi.net/docs/start-here/setup-flowmusic?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api) email, on any Flow Music plan, including the one a Google AI subscription includes (Starter on [Google AI Plus](https://support.google.com/googleone/answer/16882689), Plus on [Google AI Pro](https://support.google.com/googleone/answer/14534406), Member on [Google AI Ultra](https://support.google.com/googleone/answer/16286513))

## Usage

```bash
node ./flowmusic.mjs <API_TOKEN> <EMAIL> [PROMPTS_FILE]
```

`PROMPTS_FILE` defaults to `prompts.json`. The script looks the account up by email before submitting.

## Prompts

`prompts.json` is an array of prompt objects — `prompt` is the only required field. The default model is `lyria-4`, Google's newest, with songs of up to 5 minutes. Set `model: "lyria-3.5"` for the one before it, `instrumental: true` for no vocals, supply your own `lyrics`, or pick a `ghostwriter` (`standard` / `pro`) for model-written lyrics. To build a song on your own recording, upload it with [POST /files](https://useapi.net/docs/api-flowmusic-v1/post-flowmusic-files?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api) and send its id as `refAudio1`. A picture goes in `refImage1`. Once you have a clip, the [music/edit](https://useapi.net/docs/api-flowmusic-v1/post-flowmusic-music-edit?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api) endpoint can cover, remix, extend, replace, apply effects, or split it into stems. Every parameter is documented on [POST /music](https://useapi.net/docs/api-flowmusic-v1/post-flowmusic-music?utm_source=github.com&utm_medium=referral&utm_campaign=flowmusic-api).

---

Support: [Discord](https://discord.gg/w28uK3cnmF) · [Telegram](https://t.me/use_api) · [YouTube](https://www.youtube.com/@useapi-net)
