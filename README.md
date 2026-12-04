This is the official repo for miku ai made for discord.
This has way too much functionality and it took around a week of development.
Thanks to forbidden403x for giving prompt structure and image generation feature.

MADE BY INGNITEMC-HASH

## setup

you need mongodb running on `127.0.0.1:27017` and ffmpeg installed.

```sh
pip install -r requirements.txt
```

then set these env vars and start the bot:

```sh
# windows powershell
$env:DISCORD_TOKEN="your discord bot token"
$env:GROQ_API_KEY="your groq api key"
python main.py
```

```sh
# linux / mac
export DISCORD_TOKEN="your discord bot token"
export GROQ_API_KEY="your groq api key"
python main.py
```

if you want a different groq model you can also set `GROQ_MODEL`
(defaults to `llama-3.1-8b-instant`).

## docker

```sh
docker build -f miku-ai.dockerfile -t miku-ai .
docker run --rm -e DISCORD_TOKEN="..." -e GROQ_API_KEY="..." miku-ai
```

note: the old groq key that was hardcoded in `main.py` was removed. if you
cloned this repo before the fix, rotate that key because it was public.
