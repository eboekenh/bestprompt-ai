# 🧠 CareerPromptAI

Enter a career goal and get ChatGPT prompts for it. Edit a prompt, run it, explore similar ones, or export the list as CSV or Markdown. The interface is available in English and Turkish.

**Live demo:** [careerpromptaiv2.netlify.app](https://careerpromptaiv2.netlify.app/)

## Use it with your own Gemini API key

1. Create a key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Paste it into the field **Gemini API Key**.
3. Describe your goal and click **Create ChatGPT Prompts**.

## What happens to the key

- The app contains no key and has no server.
- Your key is stored only in your browser and sent only to Google.
- **Delete** removes it from the browser. Do this on a shared computer.
- Requests count towards your own Google account and its limits.

## Run it locally

Open `index.html` in a browser. Nothing has to be installed.

## Tech

HTML · JavaScript · Tailwind CSS · Gemini API (`gemini-3.6-flash`, set in `index.html`)

## How "Explore similar" works

The prompts are written by the AI, not collected from the web. For each prompt the AI suggests a search phrase, and the link opens a normal web search with it. The results are a starting point for your own research, not the source of the prompt.

An earlier version showed an AI-written "source" for each prompt. It looked like a citation but was not checked, so it was replaced.
