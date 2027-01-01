# Skills

Four skills I use for design work, built for [Claude Code](https://claude.com/claude-code) and any agent that reads the skills format. Two of them keep what a project would otherwise forget. The other two make and review videos of a web page, and they need [Second Unit](https://github.com/mizanshk/second-unit).

## Install

```bash
npx skills@latest add mizanshk/skills
```

It asks which ones you want. To get just one, name it:

```bash
npx skills@latest add mizanshk/skills --skill design-log
```

Or copy any folder under `skills/` straight into `~/.claude/skills/` and skip the CLI.

## What a project forgets

Most of what matters on a project never gets written down: why a value is what it is, what got tried and killed, which parts of the prototype are real and which are faked with mock data. It's all clear while you're in the work. It's gone a few months later, or the moment someone else has to build from it. These two skills catch that detail at the two points it's easiest to lose: while the work happens, and when it hands off to engineering.

I wrote about the workflow behind these: [Build fast, forget faster](https://mizanshaikh.com/writing/build-fast-forget-faster).

### design-log

A dated, verbatim record of decisions, iterations, critique, AI use, and constraints, kept while the work is happening. It holds what was actually said and chosen, not a tidy summary of it, so you can query it later instead of trusting a recap.

Fidelity is the whole point. Quotes stay in quotation marks, attributed and dated. Values stay literal: `450ms cubic-bezier(0.34, 1.56, 0.64, 1)`, not "a spring curve." Three decisions in one session stay three entries, not one paragraph. Left to itself, an LLM smooths all of that away, which is exactly the texture you were keeping the log for. The skill exists to stop it.

Useful for defending a decision a stakeholder reopened, ramping a teammate onto why things are the way they are, your own recall, and as raw material when you write the case study later.

Triggers on "log this", "update the design log", "document this decision".

### dev-handoff-notes

Notes a developer reads alongside a high-fidelity prototype while building the real product: the rules, states, edge cases, and exact copy that aren't obvious from clicking through it, what the prototype fakes, and what it doesn't build. Anything they can see at a glance, like layout, isn't in there.

Where the log keeps history, this keeps what is. It describes the present and stays true to it: when the prototype changes, you rewrite the stale part instead of appending a note about the change. It leaves out the reasons too. A bullet says `The default window is Last 30 days.` and ends there. Why it's 30 days belongs in the design log, and the code that sets it is already in the repo, so file paths, component names, and hex values stay out.

It also works as build context for an AI coding assistant. The prototype plus this doc is close to what an agent needs to build the real thing.

There's a [finished example](skills/dev-handoff-notes/examples/booking-pages-DEV-HANDOFF-NOTES.md) for a scheduling app's booking pages. The skill copies the structure and level of detail of whatever sits in `examples/`, so you can swap in one of your own handoffs.

Triggers on "write the handoff", "update the handoff doc", "what does eng need to know about this".

### Why two

They're opposites, which is the reason they sit together. The log is chronological and keeps the why. The handoff is a present-tense spec and keeps the what. A project produces both kinds of knowledge and loses them the same way, so I catch them with separate tools.

## Videos of a web page

Second Unit is a tool I made for the Mac. Your agent makes a video of your web app or website, filmed through a real camera lens, and then you change it by hand. Its tools tell an agent how to point the camera. These two skills tell it what to show, and how to judge what came out. They do nothing without Second Unit.

If you use Claude Code or Codex, `npx second-unit` already installs both for you, and `npx second-unit@latest` updates them. Take them from here if you use another agent.

### second-unit

Directs a short video of a real, running page: what it should say in one sentence, which scenes it needs, how close the camera goes, and how long each scene stays on screen.

You get a storyboard of still pictures first, and the agent waits for your yes before it records anything that moves. A still takes seconds to change and a recorded scene takes minutes, so that's the moment to say you don't like it.

There's a [worked example](skills/second-unit/examples/planner.md): one whole video of an invented recipe site, with every call the agent makes.

Triggers on "make a video of this project", "launch video", "product demo".

### review-video

Judges a video made with Second Unit from its pictures and says what to change, five findings at most, with the most damaging one first.

An agent that made a video knows what every picture is meant to say, so it's a bad judge of whether they say it. Where your app can start a second agent, the skill gives it only the pictures and asks what the product does. If the answer is wrong, the scenes are the problem, and moving the camera won't fix it.

On its own it only reviews and changes nothing. After a video made with `second-unit`, the agent also repairs what it finds and looks again, two rounds at most.

Triggers on "is this video good", "what's wrong with my video", "review it".

## License

MIT for everything in this repo. Use them, change them, ship your own. Second Unit itself has [its own license](https://github.com/mizanshk/second-unit/blob/main/LICENSE).
