# User Feedback and User Stories

This page shows how feedback becomes a change in BestPromptAI: feedback, user story, acceptance criteria, check, acceptance.

**Source:** a person from the target group, using the app on a phone on 26 December 2026. This person is also the product owner (internal testing, "dogfooding"). Feedback from external users is the next step.

**Target group:** people who use ChatGPT for everyday or work goals and are not prompt engineers.

## Overview

| No. | Feedback | Story | Built and checked | Accepted by product owner |
| --- | --- | --- | --- | --- |
| 1 | The demo video still shows the old address. | [US-1](#us-1-reach-the-app-from-the-video) | Yes | Open |
| 2 | The app names techniques such as meta prompting, but does not say what they are. | [US-2](#us-2-understand-the-technique) | Yes | Open |
| 3 | The copy option is hard to notice. An icon alone is not intuitive. | [US-3](#us-3-copy-a-prompt) | Yes | Open |
| 4 | The text that Gemini creates cannot be copied. | [US-4](#us-4-copy-the-answer) | Yes | Open |

"Built and checked" means that the acceptance criteria passed in a browser test. The tests used simulated Gemini answers, no real key. "Accepted" is set after a test with a real key on the live site.

## US-1: Reach the app from the video

As a person who watches the demo, I want to see the current address, so that I can open the app.

- [x] Given the video or the GIF, when the last screen appears, then it shows `bestprompt-ai.netlify.app`.
- [x] Given this address, when it is opened, then the app loads.

## US-2: Understand the technique

As a person without prompt engineering knowledge, I want a short explanation of the technique, so that I understand why the prompt is written this way.

- [x] Given a prompt card, when I tap the technique name, then an explanation in plain words opens on the card.
- [x] Given the open explanation, when I tap the guide link, then a page about this technique opens.
- [x] Given the Turkish interface, when a guide exists only in English, then the link says so.
- [x] Given an unknown technique in the AI answer, when the card is shown, then the technique line is left out.

## US-3: Copy a prompt

As a person who wants to use a prompt in ChatGPT, I want to see at once how to copy it, so that I do not have to select the text by hand.

- [x] Given a prompt card, when it is shown, then a button with the words "Copy prompt" is visible without hovering.
- [x] Given this button, when I tap it, then the complete prompt is in the clipboard and the button says "Copied" for two seconds.
- [x] Given an edited prompt in the window, when I tap "Copy prompt", then the edited version is copied.
- [x] Given a browser that refuses copying, when I tap the button, then it says "Could not copy".

**Design decision:** a visible label next to the icon, and the confirmation on the button itself. Nielsen Norman Group recommends [visible text labels for icons](https://www.nngroup.com/articles/icon-usability/), and labels that appear only on hover do not work on phones.

## US-4: Copy the answer

As a person who runs a prompt in the app, I want to copy the answer, so that I can use it in a document or message.

- [x] Given a finished answer, when it is shown, then a "Copy answer" button is visible.
- [x] Given this button, when I tap it, then the complete answer is in the clipboard. Programs that accept formatted text also get headings and lists.
- [x] Given an answer that is still loading or an error, when the window is open, then there is no copy button for it.

**Known limit:** apps that accept only plain text receive the answer with its Markdown signs, for example `**bold**`.
