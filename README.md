# Trainer

A small command line fitness coach. It builds you a routine then logs each session and nudges
the weight up when you hit your rep target, so you actually progress week to week. It remembers
your lifts and shows your history. With no key set it still prints the workout plainly.

The exercise data is free and needs no key. The only key you add is a free Gemini key for the
coached session.

## Sources

| Signal | Source | Key |
|---|---|---|
| Exercises | wger open fitness database (wger.de) | none |
| Coached session | Google Gemini (free tier), Claude optional | free |

## Setup

```
cd trainer
py -3 -m pip install -r requirements.txt
py -3 -m trainer init         # creates config.toml
notepad config.toml           # set kg or lb and paste your Gemini key
py -3 -m trainer routine      # build your starting routine
```

## Run it

```
py -3 -m trainer today            # today's workout with suggested loads
py -3 -m trainer log squat 60 8   # log a set (exercise, weight, reps)
py -3 -m trainer progress squat   # your history on one lift
py -3 -m trainer routine          # build or show your routine
```

Hit your rep target and Trainer bumps the weight next time. Miss it and it holds the weight so
you chase the reps first.

## Everyday skills

It also does the shared assistant skills: `ask`, `weather`, `remember`, `notes`, `profile`.

## How it is built

```
trainer/
  core.py      config, web requests, the model write up, logging
  sources.py   the wger exercise lookup (with a built in fallback routine)
  abilities.py the shared everyday skills (ask, weather, notes)
  learn.py     the learning layer: your routine, logs and last loads
  brain.py     Trainer's identity, today's plan, and the training commands
  cli.py       the commands
```

Trainer coaches lifting only. It does not give medical advice. If something hurts, the answer
is always to stop and rest.

## Licence

Released for personal and educational use.
