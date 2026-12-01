<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" alt="Quirón, an AI humanizer skill that measures its own work: an AI-written draft hands over to its rewrite, and on the meter five measures of the text (long words, word length, nominalizations, lists of three, plain words) move from the AI side into the human band, 13 of 23 becoming 23 of 23." width="100%">
  </picture>
</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

<h1 align="center">Quirón: an AI humanizer skill that measures its own work</h1>

<p align="center"><b>Remove AI slop from a draft, then check it against real human writing.</b></p>

<p align="center">
  <img alt="Python 3 standard library only" src="https://img.shields.io/badge/python-3%20stdlib%20only-17191C?style=flat-square">
  <img alt="Registers: blog, fiction, Spanish" src="https://img.shields.io/badge/registers-blog%20%C2%B7%20fiction%20%C2%B7%20es-C8401E?style=flat-square">
  <img alt="Claude Code skill" src="https://img.shields.io/badge/Claude%20Code-skill-F3F1EC?style=flat-square&labelColor=17191C">
  <a href="https://skills.sh/illien-dev/quiron/quiron"><img alt="skills.sh installs" src="https://skills.sh/b/illien-dev/quiron"></a>
  <a href="https://quiron.illien.dev/"><img alt="Website" src="https://img.shields.io/badge/website-quiron.illien.dev-C8401E?style=flat-square"></a>
</p>

<p align="center"><a href="#the-signs-of-ai-writing-it-catches">What it catches</a> · <a href="#how-it-measures-the-rewrite">How it measures</a> · <a href="#make-ai-text-sound-human-start-from-your-notes">Your notes</a> · <a href="#install">Install</a> · <a href="#use">Use</a> · <a href="#faq">FAQ</a></p>

---

**A Claude Code skill to humanize AI text.** Quirón also runs in Codex and Cursor. It
finds the signs of AI writing in a chatbot's draft and rewrites the prose so it reads like
a person wrote it. When it needs details only you have, it asks for your notes. Then a script measures the result
against posts people wrote before ChatGPT, so you know whether the text landed in the human
range or went too far.

<a id="what-it-catches"></a>
## The signs of AI writing it catches

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/catch-dark.svg">
  <img src="assets/readme/catch-light.svg" alt="A five-line draft written by an assistant. A marker reads down the margin and underlines three signs of AI writing in turn, each with a label: em dash, list of three, announces the post." width="100%">
</picture></p>

The draft in the picture is a tutorial an assistant wrote, taken from this repo's test set.
The checklist in `scripts/audit.py` underlines the AI writing patterns readers learn to
spot, like an em dash where a comma would do or a post that announces what it will cover.
It knows 33 of them, from "it's not just X, it's Y" to a summary section at the end. The
whole list, with where each one comes from, is in [`references/patterns.md`](references/patterns.md).

On that draft the meter put 13 of its 23 measures in the human band. The rewrite built from
the author's notes scores 23 of 23.

## How it measures the rewrite

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/measure-dark.svg">
  <img src="assets/readme/measure-light.svg" alt="One measure, long words per thousand, on a scale. Dots are human posts and a shaded band holds most of them. The draft's marker starts on the AI side at 354, swings past the band to the overshot side, then settles inside it at 196, and the verdict changes to in the band." width="100%">
</picture></p>

1. **It asks for your material first.** What happened, the real names, the numbers you know,
   what you think.
2. **It rewrites against the checklist.** It may only use facts from your text or your notes.
3. **A script measures 23 rates.** Each one, such as long words per thousand, is compared
   with the range most of 167 posts written before ChatGPT fall in.
4. **Too far fails as well.** Told to write like a person, a model tends to go choppier and
   plainer than people write. The meter flags that overshoot as loudly as the AI side.

Two or three passes of the meter is normal. How the bands were built, and which Claude and
GPT texts they were tested on, is in [`eval/README.md`](eval/README.md).

## Make AI text sound human: start from your notes

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/judges-dark.svg">
  <img src="assets/readme/judges-light.svg" alt="Four rows of twelve posts read by blind judges. Human originals: none judged AI. A rewrite that fixed only the style: twelve of twelve judged AI. The same with two posts by the writer: still twelve. With the writer's notes, nine posts turn to judged human and three of twelve stay judged AI." width="100%">
</picture></p>

Style edits alone did not fool the judges, four Claude Opus models reading each post
blind. A rewrite that put every rate inside the human
band was still judged AI 12 times out of 12, and adding two real posts by the author as
voice samples changed nothing.

The author's notes did. With what actually happened, the
real names and links and the author's opinions, 3 of 12 were judged AI. In two later rounds
7 of 12 and then 8 of 8 were still judged AI, so notes help a lot and still guarantee nothing. The full
table is in [`SKILL.md`](SKILL.md).

So start from something real, your notes or a rough draft, and say what you think. A model
can't supply that without making it up.

## Install

```bash
npx skills add illien-dev/quiron
```

That installs it for Claude Code and the other agents the [skills](https://skills.sh) CLI
supports. It needs no API key, because it runs on the model you already use, and the
scripts need nothing beyond Python 3.

<details><summary><b>As a Claude Code plugin</b></summary>

Run these two commands inside Claude Code, then call the skill as `/quiron:quiron`:

```text
/plugin marketplace add illien-dev/quiron
/plugin install quiron@quiron
```

</details>

## Use

Ask your agent in plain words, or call `/quiron`:

```text
Humanize this post: [paste the text]
Make docs/launch.md sound less like ChatGPT. Here are my notes: [notes]
Check this email for AI tells, don't rewrite it yet.
```

Besides blog posts it has human baselines for fiction, Spanish, pull requests, commit
messages, READMEs, work email and the narration of video scripts. What each one was
measured on, and what was not proven for scripts, is in
[`references/numbers.md`](references/numbers.md). Other languages get the checklist as a
best effort.

> [!IMPORTANT]
> **Use it responsibly.** It is for text you write for yourself or your own team, so that it
> reads close and easy, not to pass AI writing off as human where the reader has a right to
> know who wrote it: published articles, schoolwork, reviews, job applications. Never use it
> to deceive anyone.

<details><summary><b>Run the scripts on their own</b></summary>

From a clone of this repository:

```bash
python3 scripts/aimeter.py FILE        # 23 rates against the human bands
python3 scripts/audit.py --brief FILE  # the pattern checklist
scripts/check.sh FILE                  # one pass of the full loop
```

For fiction or Spanish, set `QUIRON_BANDS=scripts/bands-fiction.json` or
`scripts/bands-es.json`. Texts under about 120 words get no measurement.

</details>

## How it differs from other humanizer skills

The best-known humanizer skills, [humanizer](https://github.com/blader/humanizer) and
[stop-slop](https://github.com/hardikpandya/stop-slop), give the model a list of AI writing
patterns to remove, and they work. So does [no-ai-slop](https://github.com/petergyang/no-ai-slop).
Stop-slop also has the model score its own draft from 1 to 10.

Quirón has a pattern list too, but the model doesn't grade itself. A script compares the
text with human writing, and that catches a failure a checklist can't see: the rewrite that
overshoots.

## FAQ

<details><summary><b>Does it get text past AI detectors like GPTZero or Turnitin?</b></summary>

No. Those tools read token probabilities, and Quirón doesn't touch them. It works only on
what a human reader notices.

</details>

<details><summary><b>Which models does it work with?</b></summary>

Any model behind an agent that loads skills. It was tested on text from ten Claude and GPT
models, four from September 2026 and six from November.

</details>

<details><summary><b>Does it make things up to sound human?</b></summary>

Its instructions forbid it. A rewrite may use only facts from your text or your notes, and
`scripts/factdiff.py` lists the numbers and links in the rewrite that the source doesn't
have. When it needs detail it lacks, it asks.

</details>

<details><summary><b>Is "delve" still a sign of AI writing?</b></summary>

Not anymore. On this repo's 2026 run it turned up in 1% of assistant posts or fewer, about
as often as in human ones. The words that give 2026 models away are ordinary ones used at
many times the human rate, listed in [`references/word-choice.md`](references/word-choice.md).
The other half of the signal is what's missing: models rarely write *very* or *able*, and
people use both all the time.

</details>

<details><summary><b>Is it free?</b></summary>

Yes. The skill and its scripts are open source under the AGPL v3, and they run on the model
you already pay for.

</details>

## The name

<p align="center"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/name-dark.svg">
  <img src="assets/readme/name-light.svg" alt="The Quirón mark, a capital Q drawn with a broad pen. Its tail is a gauge needle that swings past a short scale and settles on it. Labels name the bowl, the needle and the scale of human writing." width="100%">
</picture></p>

Chiron (*Quirón* in Spanish) was the wise centaur of Greek myth, the one who taught Achilles,
Asclepius and Jason. This skill teaches a model how people write. The logo is a Q whose
tail is the needle of a gauge, resting on a short scale that stands for human writing. The
brand files are in [`assets/brand`](assets/brand/README.md).

## License

Free to use and change, under the [GNU AGPL v3](LICENSE) with one added term
in [`NOTICE`](NOTICE). Any work built on Quirón has to stay open under the same license,
including a modified version offered as a network service, and has to credit the
original: "Based on Quirón by illien", with a link to this repository.
