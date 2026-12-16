<p align="center">
  <img src="banner-crest.svg" alt="Ayan Salmani Banner" width="100%" />
</p>

# Hey, I’m Ayan. Most people call me Kayas.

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

## A question I tested and closed

Working on the assistant left me with a narrower question. Can a voice
assistant catch a spoken arithmetic mistake while there is still time to
say so? I tested it in [CPI Research](https://github.com/kayas881/cpi-research)
on 48 recordings from one speaker. Taking the recognizer’s processing
time out of the replay raised timely number matches from 3 to 4 of 11.
The design needed 7, so I closed it and published the negative result:
the [technical report](https://github.com/kayas881/cpi-research/blob/v0.1.0/paper/report.pdf),
[three datasets](https://huggingface.co/collections/kayas/causal-proactive-intervention-cpi)
and [why I stopped](https://kayas-portfolio.vercel.app/?case=cpi-research).

## A few things you can dig into

- **[ElevenLabs CLI](https://github.com/elevenlabs/cli/pull/237)**. While
  using the tool I found that three `add` commands ignored `--dry-run`,
  so a dry run of `agents add` created a real agent. I reported it and
  opened a pull request with the fix and six integration tests. It is
  open and nobody has reviewed it yet.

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
