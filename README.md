# 🧠 CareerPromptAI

Enter a career goal and get ChatGPT prompts for it. Edit a prompt, run it, or export the list as CSV or Markdown.

**Live demo:** [careerpromptaiv2.netlify.app](https://careerpromptaiv2.netlify.app/)

## Use it with your own Gemini API key

1. Create a key in [Google AI Studio](https://aistudio.google.com/app/apikey).
2. Paste it into the field **Gemini API Key**.
3. Describe your goal and click **Find ChatGPT Prompts**.

## What happens to the key

- The app contains no key and has no server.
- Your key is stored only in your browser and sent only to Google.
- **Delete** removes it from the browser. Do this on a shared computer.
- Requests count towards your own Google account and its limits.

## Run it locally

Open `index.html` in a browser. Nothing has to be installed.

## Tech

HTML · JavaScript · Tailwind CSS · Gemini API (`gemini-3.6-flash`, set in `index.html`)

## Limitation

The prompts and the sources shown with them are written by the AI. The app does not search the web, so a source can be invented.
