# Muse

A small command line writing partner. It gives you a daily prompt then works on your story
with you. It keeps a story bible in memory, your premise, your characters and your recent
beats, so its prompts and its feedback actually fit what you are writing. With no model key
set it still gives you a prompt a day and keeps your story safe.

Muse works from your own writing, so it needs no outside data feed. The only key you add is
a free Gemini key for live feedback and tailored prompts.

## Setup

```
cd muse
py -3 -m pip install -r requirements.txt
py -3 -m muse init           # creates config.toml
notepad config.toml          # paste your free Gemini key under [keys]
```

Get a free Gemini key at https://aistudio.google.com/apikey.

## Run it

```
py -3 -m muse prompt                         # today's writing prompt
py -3 -m muse premise "a thief of memories"  # set your story's premise
py -3 -m muse character "Mara: tired cop"    # add or update a character
py -3 -m muse write "She opened the letter." # add a beat and get feedback
py -3 -m muse bible                          # show your story bible
py -3 -m muse recap                          # recap the story so far
```

## Everyday skills

It also does the shared assistant skills: `ask`, `weather`, `remember`, `notes`, and
`profile`. See `python -m muse --help`.

## How it is built

```
muse/
  core.py      config, web requests, the model write up, logging
  sources.py   none needed; Muse works from your own story
  abilities.py the shared everyday skills (ask, weather, notes)
  learn.py     the learning layer: your story bible lives here
  brain.py     Muse's identity, the prompt, and the writing commands
  cli.py       the commands
```

## Licence

Released for personal and educational use.
