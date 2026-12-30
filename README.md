# Writing for Humans

You know the posts that all sound the same. "Let's dive in." "Game changing." "Seamless." You can tell
AI wrote them before you finish the first line.

This is a skill that fixes that. A skill is a set of written instructions your AI reads before it does
a job. This one tells it to write the way you talk, drop the stock phrases, and keep your meaning.

**Before**

> I'm thrilled to announce our game changing booking tool, a seamless solution that empowers salon
> owners to unlock their full potential.

**After**

> We built a booking tool for salon owners. [what it does that a normal calendar does not]

The gap in brackets is on purpose. The first version never said what the tool does, and the skill will
not make it up for you.

Read the full guide, with the prompt and the word list: [aiwithvimal.com/r/writing-for-humans](https://aiwithvimal.com/r/writing-for-humans).

By [AI with Vimal](https://aiwithvimal.com/library), a free library of AI guides.

## What you get

```
writing-for-humans/
  SKILL.md      the instructions, with a list of AI words and what to say instead
  my-voice.md   an empty page for your own style (optional)
```

It is only text. There are no scripts, and nothing runs on your computer.

## How to use it

Pick the tool you have.

### ChatGPT, any plan (nothing to install)

1. Open [SKILL.md](writing-for-humans/SKILL.md) and press the download button at the top right of the file.
2. Start a new chat and attach the file.
3. Paste this, with your own text under it:

```
Follow the attached instructions. Rewrite this so it sounds like me:
```

You attach it again for each new chat. If you use it often, make a Project in ChatGPT and add the file
there once.

**ChatGPT Business, Enterprise, Healthcare or Edu:** your workspace may let you upload it as a real
skill. Download the [ZIP](https://github.com/Vimalk0703/writing-for-humans/releases/latest/download/writing-for-humans.zip),
then go to **Plugins**, open the **Skills** tab, choose **Add**, then **Upload from your computer**. If
you do not see it, ask your workspace admin.

### Claude, on the web or in the app

1. Download [writing-for-humans.zip](https://github.com/Vimalk0703/writing-for-humans/releases/latest/download/writing-for-humans.zip). Do not unzip it.
2. In Settings, under **Capabilities**, check that code execution and file creation is on. Skills need it.
3. Go to **Customize**, then **Skills**. Press **+**, then **Create skill**, then **Upload a skill**, and
   pick the ZIP.
4. In any chat, say: "Use writing for humans. Rewrite this so it sounds like me," and paste your text.

### Claude Code

```bash
git clone https://github.com/Vimalk0703/writing-for-humans writing-for-humans-repo
mkdir -p ~/.claude/skills
cp -R writing-for-humans-repo/writing-for-humans ~/.claude/skills/
```

Then type `/writing-for-humans`, or just ask it to make some text sound human.

### Codex

```bash
git clone https://github.com/Vimalk0703/writing-for-humans writing-for-humans-repo
mkdir -p ~/.agents/skills
cp -R writing-for-humans-repo/writing-for-humans ~/.agents/skills/
```

Then type `$writing-for-humans`, or pick it from `/skills`. If it does not show up, restart Codex.

## Four things you can ask

| You want to | Say |
|---|---|
| Fix a draft | "Make this sound human:" and paste it |
| Write something new | "Write a short post about ... for ..." |
| See what gives it away | "What sounds like AI in this?" |
| Teach it your style | "Learn my voice." |

## The tip: teach it your voice

Removing AI words makes the writing plain. Your own style makes it yours.

1. Collect three things you wrote yourself, with no AI help. Old messages work well. So does a voice
   note typed out. Take out names and private details.
2. Say "Learn my voice" and paste them in.
3. It gives you a short voice note, about six lines. Read it. Fix what is wrong.
4. Save it in `my-voice.md`, next to `SKILL.md`. The skill reads it every time. On Claude, make a new
   ZIP of the folder and upload it again. In ChatGPT, paste the note into your custom instructions.

## What it will not do

- It will not invent stories, numbers or feelings for you. It leaves a gap like `[why you started]`.
- It will not add fake typos to look human.
- It does not promise to pass an AI detector, and it is not for hiding AI use where you have to say so.
- It can still miss a phrase. Read the result out loud before you post.

## Change it

Open `SKILL.md` and edit the word list. Add the words that annoy you. Take out the ones you really use.

## Remove it

Delete the `writing-for-humans` folder from where you copied it, or remove it from Skills in Claude.
