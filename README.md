# 🧠 BestPromptAI

Your AI prompt engineer. Describe what you want to do, for example learn, write, plan or apply for a job. The app writes ChatGPT prompts for it, explains why each one works, and links to places where similar prompts are discussed. Edit a prompt, run it, or export the list as CSV or Markdown. The interface is available in English, Turkish and German.

**Live demo:** [bestprompt-ai.netlify.app](https://bestprompt-ai.netlify.app/) · [Video, 24 seconds](docs/demo.mp4)

![BestPromptAI turns the goal "Learn about AI agents" into four prompts and exports them](docs/demo.gif)

Recorded on a phone with a real Gemini key. Typing is faster and waiting time is cut.

## Use it with your own Gemini API key

1. Create a key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Paste it into the field **Gemini API Key**.
3. Describe what you want to do and click **Create ChatGPT Prompts**.

## What happens to the key

- The app contains no key and has no server.
- Your key is stored only in your browser and sent only to Google.
- **Delete** removes it from the browser. Do this on a shared computer.
- Requests count towards your own Google account and its limits.

## Run it locally

Open `index.html` in a browser. Nothing has to be installed.

## Tech

HTML · JavaScript · Tailwind CSS · Gemini API (`gemini-3.6-flash`, set in `index.html`)

## How the similar prompts work

The prompts are written by the AI, not collected from the web. Each prompt comes with three links that open a Google search on its topic: Reddit discussions, similar prompts and guides. The results are real pages on the same topic, not the source of the prompt.

Why the app does not search the web by itself, and which other decisions were made, is described in the [project report](docs/PROJECT_REPORT.md).

## How the techniques are explained

Each prompt shows the technique it mainly uses, for example role prompting or chain of thought. A tap on the name opens a short explanation in plain words and a link to a guide. The AI only picks from a fixed list of nine techniques. The explanations and links are part of the app, so they are not made up.

## User feedback

Feedback is turned into user stories with acceptance criteria. See [user feedback and user stories](docs/USER_FEEDBACK.md).

## Background

The project started as CareerPromptAI, for career questions only. It now works for any topic.
