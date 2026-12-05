# Gemini 4 and Scribe v3, measured role by role

On 2026-12-05 the owner asked for the Gemini 4 models and Scribe v3, then, the latency measured,
for the fastest model in each role. Every number below is from that day.

| Setting | Before | Now |
|---|---|---|
| `MAIN_MODEL`, `VISION_MODEL`, `GEMINI_TRANSCRIBE_MODEL` | `gemini-3.8-flash` | `gemini-4-hydrogen`, thinking "low" |
| `EXTRACTION_MODEL`, `CLASS_VISION_MODEL` | `gemini-3.5-flash-lite` | unchanged, the fastest |
| `QUESTION_MODEL`, `ANSWER_MODEL` (set in `.env`) | `gemini-3.5-flash-lite` | unchanged, the fastest |
| `VOICE_STT_MODEL` | `scribe_v2` | `scribe_v3` |
| `VOICE_LIVE_STT_MODEL` (new, was written in the code) | `scribe_v2_realtime` | `scribe_v3_live` |

The picture model and the Gemini voice stay: neither Gemini 4 model draws or speaks. How long a
model thinks is set by model, `URITHI_THINKING` (default `gemini-4-hydrogen=low,gemini-4-neon=low`),
and every call to that model reads it, through `apu/inference/llm.py` or the SDK directly.

Prices from the provider's page, per million tokens in and out: Neon 3.00 and 15.00,
Hydrogen 1.50 and 7.50, 3.8 Flash 0.75 and 3.75, 3.5 Flash-Lite 0.30 and 2.50.

## Latency, three calls a model

One case per role that someone waits on, through the code's own functions; every call checked
(an answer cited and quoted right, a question with one question mark, one limit found, the
changed value named). Medians, in seconds.

| Role | 3.5 Flash-Lite | 3.8 Flash | Hydrogen | Hydrogen low | Neon | Neon low |
|---|---:|---:|---:|---:|---:|---:|
| The guard | **0.80** | 2.12 | 1.83 | 1.42 | 2.31 | 2.70 |
| The faithful answer | **0.82** | 4.12 | 5.37 | 2.27 | 8.53 | 4.40 |
| A question worded | **0.82** | 4.60 | 4.05 | 2.03 | 5.60 | 4.84 |
| Extraction | **0.82** | 4.53 | 2.30 | 1.91 | 3.95 | 3.29 |
| Class vision | **1.44** | 3.33 | 2.97 | 2.13 | 5.92 | 6.36 |

Every cell passed 3 in 3, except Neon in class vision, 2 in 3. 3.5 Flash-Lite is the fastest in
every role, so it stays where a person waits. For the main role, Hydrogen at "low" is faster
than 3.8 Flash and Neon everywhere above, so it replaces 3.8 Flash.

The configuration as shipped, through the code with nothing injected, three calls each: the
guard 0.90 s, the answer 0.72 s, a question 0.74 s, extraction 0.80 s, class vision 1.51 s (all
on 3.5 Flash-Lite); a yes read by the main role 1.65 s and a picture described 3.68 s (Hydrogen,
"low", seen on the wire). 21 calls in 21 right.

## A cap a thinking model cannot answer under

Hydrogen at its own level spent all 400 tokens of the extraction's cap on thinking and returned
nothing, three times in three. Other calls cap at 80, 200 and 300. Every text call now has at
least `MIN_OUTPUT_TOKENS` (2000): the caller's cap sizes the answer, not the thinking. Held by
`test_a_small_cap_still_leaves_a_thinking_model_room_to_answer` and its mutant; the thinking
level by `test_a_model_thinks_as_long_as_configured_and_no_longer` and its mutant.

## Speech in

One English and one French sentence, read by the ElevenLabs voice, three runs each.

| Model | Words | Time |
|---|---|---:|
| `scribe_v2` | every word | 1.01 to 2.26 s |
| `scribe_v3` | every word, numbers in digits ("5,000", "5 000") | 1.05 to 1.61 s |
| `scribe_v2_realtime` | every word, numbers in digits | first words 2.4 s, final 0.44 to 0.55 s after the end |
| `scribe_v3_live` | the same | first words 0.78 to 1.10 s, final 0.45 to 0.58 s after the end |

## What it means

A learner's question still waits about 1.5 s on the guard and the answer. The main role costs
twice what 3.8 Flash cost per token, with less thinking billed at "low". The question and answer
models are priced under the main role, so they are counted above what they cost, never below.
`scribe_v3_live` shows the first words three times sooner. The transcription model set in
`.env` is a transcription model and was not changed.

## The second voice after the upgrade to google-genai 3

With the first voice's credits spent (0 of 10,000), speech fell back to Gemini as designed, and
Gemini answered 400, "Unknown name speechConfig": google-genai 3 calls the API's "v1" by default,
which has no voice settings. With google-genai 2.33 the same call read 4.0 s of audio in 2.7 s.
Every Gemini client now calls `GEMINI_API_VERSION` ("v1beta"), held by a test and its mutant.
After it, live, three runs in each language: spoken in 2.1 to 3.1 s, heard back in 1.3 to 2.0 s,
the same words, the amount written "€5,000" and "5000 €"; every model role 21 in 21 right.
