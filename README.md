<p align="center">
  <img src="banner-crest.svg" alt="Ayan Salmani Banner" width="100%" />
</p>

# Hey, I’m Ayan. Most people call me Kayas.

Newest: [Speaking up in time](https://github.com/kayas881/speaking-up-in-time), a voice tutor that interrupts when a step in spoken maths is wrong. [Watch the video](https://kayas-portfolio.vercel.app/?project=speaking-up-in-time).

I’ve wanted to give my computer a spoken instruction and watch it figure
out what to do for a long time. That’s how I ended up spending evenings
working on a Windows assistant. Getting a model to return a tool call was
one part of it. Getting it to find the right button in an actual app was
where things got interesting.

[Kayas Assistant](https://github.com/kayas881/kayas_Assistant) is where
I work on that. If you like implementation details, start with the
[perception engine](https://github.com/kayas881/kayas_Assistant/blob/HEAD/src/executors/perception_engine.py).
It can use Windows UI Automation, app-specific interfaces, image matching
and OCR. The route depends on the action and the application. I’ve tried
both local and remote model setups.

## Questions I tested

Working on the assistant left me with a narrower question. Can a voice
assistant catch a spoken arithmetic mistake while there is still time to
say so? I ran a small evaluation study,
[CPI Research](https://github.com/kayas881/cpi-research), to find out. A replay gives a streaming recognizer only the audio it
would have heard at each moment. On 48 recordings from one speaker, a
matching number arrived in time for 3 of 11 opportunities, and 4 with
the recognizer’s processing time removed. The design needed 7, so the
result ruled it out. The
[technical report](https://github.com/kayas881/cpi-research/blob/v0.1.0/paper/report.pdf),
the replay tools and
[three datasets](https://huggingface.co/collections/kayas/causal-proactive-intervention-cpi)
are published, and the
[case study](https://kayas-portfolio.vercel.app/?case=cpi-research)
covers what is still useful.

That test depends on the transcript keeping the speaker’s mistake, which
led to a second study,
[Numerical ASR Fidelity](https://github.com/kayas881/numerical-asr-fidelity).
Does a recognizer write the number that was said, or the number the sum
makes correct? One recording of a wrong answer follows two different
sums. On clean synthetic speech, Whisper, Qwen3-ASR and Canary-Qwen kept
the spoken number in all 358 answers that could be located. No
recognizer passed a counting control under noise, so the arithmetic test
under noise was not run. You can
[listen to the recordings](https://kayas-portfolio.vercel.app/?project=numerical-asr-fidelity),
read the
[technical report](https://github.com/kayas881/numerical-asr-fidelity/blob/v1.0.1/report/main.pdf)
or use the
[transcripts and audio](https://huggingface.co/collections/kayas/numerical-asr-fidelity).

Then I came back to the question I started with. When should an AI
interrupt? [Speaking up in time](https://github.com/kayas881/speaking-up-in-time)
is a voice tutor that listens to spoken maths. It checks a suspicious
number again, waits a few seconds so the student can fix it, and then
says one sentence. On 600 recordings of an AI voice, not live, it
corrected 115 of 300 wrong solutions in time and raised a false alarm
on 23 of 300 right ones, by an AI judge’s count. No real student has
used it. There is a
[video](https://kayas-portfolio.vercel.app/?project=speaking-up-in-time),
the [paper](https://github.com/kayas881/speaking-up-in-time/releases/download/v1.0/report.pdf)
and a [case study](https://kayas-portfolio.vercel.app/?case=speaking-up-in-time).

CPI and Numerical ASR Fidelity are small evaluation studies of speech
recognition, with AI-assisted implementation, design and drafting. I set
the questions and made the go/no-go decisions, and for CPI I recorded
the 48 test clips myself. For the tutor, Claude did most of the work,
including all of the code and the video. I set the goals and the limits,
chose between options, approved the protocol before the run, checked the
sources and read 60 of the corrections. The reports state who did what.

## A few things you can dig into

- **[heardcheck](https://github.com/kayas881/heardcheck)** checks recorded voice-agent calls. When a caller interrupts, the agent has to guess how much of its reply was heard. This tool compares that guess with the recording. It began with a bug in LiveKit Agents: after a number, the agent remembered words that were never played. I [reported it](https://github.com/livekit/agents/issues/9466) and opened [PR #9467](https://github.com/livekit/agents/pull/9467) with a fix and tests, which is awaiting review. I used AI help for both.

- **[ElevenLabs CLI](https://github.com/elevenlabs/cli/pull/237)**. While
  using the tool I found that three `add` commands ignored `--dry-run`,
  so a dry run of `agents add` created a real agent. I reported it and
  opened [PR #237](https://github.com/elevenlabs/cli/pull/237) with the
  fix and six integration tests ([issue #234](https://github.com/elevenlabs/cli/issues/234)).
  It is open, awaiting maintainer review. I also reported a docs error,
  [issue #235](https://github.com/elevenlabs/cli/issues/235), which the
  maintainers fixed the same day.

- **[Saral Watch](https://github.com/kayas881/kayas-watch)** is a website
  monitor I work on at Saral Infosoft. One detail worth opening is the
  [refresh-job test](https://github.com/kayas881/kayas-watch/blob/HEAD/server/src/services/monitorRefreshJob.test.ts).
  It checks what happens when two refreshes overlap and whether a failed
  refresh leaves the next one stuck.

- **[Gymnos](https://github.com/kayas881/gym-app)** started with
  handwritten receipts at my local gym. For the Meta Global AI Developer
  Hackathon, I added a way to speak a workout set between lifts. The
  [voice implementation](https://github.com/kayas881/gym-app/tree/hackathon/gymnos-in-session-copilot)
  shows how the audio becomes an editable draft and how a retry avoids
  recording the same set twice.

- **[Dental Lab Management](https://github.com/kayas881/Dental-system-management)**
  was a freelance project. I worked through the requirements with the
  client and deployed the app on Vercel. The lab has used it every day
  since, and [a year of daily use](https://kayas-portfolio.vercel.app/?case=dental-lab)
  found problems I had not planned for.

- **[Race-OS](https://github.com/kayas881/Race-OS)** is a finance
  workspace for freelancers, [live at raceos.me](https://raceos.me).
  Transactions, client invoices and quarterly tax estimates sit in one
  signed-in app.

## Things I’ve tried because I was curious

My laptop took hours to generate an image. That gave me a pretty good
reason to learn what I could run on Kaggle. I adapted
[WanGP for a T4 notebook](https://github.com/kayas881/Wangp-new-kaggle),
including the dependency setup and where the checkpoints go when storage
is tight. The generation software is [upstream Wan2GP](https://github.com/deepbeepmeep/Wan2GP).

I also published [AgentRecover-500](https://huggingface.co/datasets/kayas/agent-recover-500),
500 tool-calling conversations in which a call fails and the assistant
has to recover.

For my final-year diploma project, I worked on a
[college assistant](https://github.com/kayas881/College-assistant-chatbot)
that retrieves passages from academic documents to answer questions.
An earlier project I still have a soft spot for is
[Ayaka](https://github.com/kayas881/ayaka-discord-bot), a Discord game
with collectible characters and player profile cards.

Lately I’m interested in what voice systems do when the words are clear
but the instruction is still ambiguous. If you’ve built something in
that space, I’d enjoy comparing notes.

[Portfolio](https://kayas-portfolio.vercel.app) ·
[Hugging Face](https://huggingface.co/kayas) ·
[Résumé](https://kayas-portfolio.vercel.app/Ayan-Salmani-Resume.pdf) ·
[LinkedIn](https://www.linkedin.com/in/ayan-salmani-aa8a9a27b/)
