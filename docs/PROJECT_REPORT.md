# Project Report: BestPromptAI

Author: Ecem Bökenheide

## 1. Why it was needed

Good prompts are spread across forums, blogs and prompt collections. Finding one that fits a specific goal takes time, and it usually has to be adapted.

BestPromptAI works like a prompt engineer: it turns a goal, written in plain words, into ready to use prompts, explains why they work and links to places where similar ones are discussed. The project started as CareerPromptAI, for career questions only. It now works for any topic.

## 2. What I built

- **Prompts for a goal:** 3 to 5 prompts that are ready to send. The role, context, task and answer format are derived from the goal, so there is nothing to fill in.
- **Why it works:** one sentence per prompt, so users also learn how to write prompts.
- **Technique explained:** the main technique of each prompt opens a short explanation and a link to a guide.
- **Edit and run:** a prompt can be changed and answered inside the app.
- **Copy:** a labelled button copies the prompt or the answer and confirms it.
- **Similar on the internet:** each prompt links to Reddit discussions, similar prompts and guides.
- **Export:** CSV and Markdown.
- **Two languages:** English and Turkish.
- **Own API key:** visitors use their own Gemini key.

## 3. Architecture

```mermaid
flowchart LR
    U[User: goal and own API key] --> A[Web page in the browser]
    A -- goal, JSON schema --> G[Gemini API]
    G -- prompts and search topic --> A
    A --> E[CSV and Markdown export]
    A -- link, opened by the user --> S[Google Search: Reddit, prompts, guides]
    A -. stores the key locally .-> L[Browser storage]
```

| Part | Choice | Reason |
| --- | --- | --- |
| Frontend | One HTML file with JavaScript and Tailwind CSS | No build step, easy to host and to read |
| Model | `gemini-3.6-flash` | Text generation is available in the free tier |
| Output | JSON schema | The page can rely on fixed fields |
| Hosting | Netlify, static | No server to run or pay for |

## 4. Challenges

### Searching the web with a free API

**Goal:** the app should search the internet by itself and show real discussions and examples for each prompt.

**Problem:** Gemini offers this as "Grounding with Google Search", but for `gemini-3.6-flash` it is not part of the free tier. Projects with billing get 5,000 search requests per month, then pay $14 per 1,000 requests ([Gemini API pricing](https://aistudio.google.com/docs/pricing), checked on 19 December 2026). Visitors bring their own key, so every visitor would have to set up billing first.

**Solution:** the model returns a short search topic for each prompt. The app builds three Google searches from it: one limited to Reddit, one for prompt examples and one for guides. The search runs when the user opens the link.

**Alternative considered:** a separate search service such as Tavily has a [free plan](https://www.tavily.com/pricing), but every visitor would need a second API key. One key and no costs were more important than showing results inside the app.

**Trade-off:** the results are real and current, and the feature is free. However, the app does not read the pages, so the prompts are not based on them.

### Technical terms without an explanation

**Problem:** the AI named techniques such as "meta prompting", but beginners did not know what they mean.

**Solution:** the AI picks one of nine techniques from a fixed list. The app adds an explanation in English or Turkish and a guide link that was tested.

**Alternative considered:** letting the AI write the explanation and the link. It could invent addresses, and the same technique would be explained differently each time.

**Trade-off:** techniques outside the list are not shown, and the links have to be checked from time to time.

### An API key in a page without a server

Everything in a static page is visible to its visitors, so a shared key cannot be hidden there. Each visitor enters their own key. It stays in the browser, is sent only to Google and can be deleted.

### Untrusted answers

Model answers are text from outside and could contain code. They are escaped before they are shown, so they cannot read the stored key.

## 5. Decisions

| Decision | Benefit | Cost |
| --- | --- | --- |
| Search links instead of built-in web search | Free for every visitor | One more click, pages are not analysed |
| Own key instead of a server | No running costs, no shared secret | Visitors need a key before they can start |
| Fixed list of techniques | Same explanation every time, no invented links | New techniques have to be added by hand |
| One HTML file | Simple to open and deploy | Harder to test and extend as it grows |

## 6. Limits and next steps

- There are no automated tests in the repository yet.
- Showing search results inside the app, for visitors whose key has billing enabled.
