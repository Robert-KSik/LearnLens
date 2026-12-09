# LearnLens

**Track:** Education (learning, accessibility, tutoring, academic organization)

LearnLens turns any dense reading into a study kit: a plain-language summary, key terms, flashcards and a self-grading quiz. It is built for students who struggle with long texts, including students with dyslexia, ESL learners and anyone short on time.

## The problem
Students are handed pages of dense material and no help turning it into something they can study from. Tutoring is expensive, and most study tools need accounts, subscriptions or paid AI credits.

## What it does
- **Reading level control:** Simple, Standard or Advanced explanations.
- **Study kit:** summary, key terms, flip flashcards, multiple-choice quiz with instant feedback and score.
- **Accessibility:** read-aloud (Web Speech API), dyslexia-friendly text mode, high-contrast mode, full keyboard support, ARIA labels.
- **Two modes:**
  - **AI mode:** uses the Claude API (`claude-haiku-5-5`) to write level-appropriate summaries, definitions and quiz questions grounded in your text.
  - **Offline mode:** free, no key, no data leaves your device. Uses a built-in extractive engine (word-frequency sentence scoring, key-term extraction, cloze-style quiz generation). This keeps the tool usable for students without API credits.
- If an AI call fails, the app automatically falls back to offline mode.

## Run it
No build step, no dependencies.
1. Open `index.html` in any modern browser (or host it on GitHub Pages / Netlify drop).
2. Click **Load sample**, then **Generate study kit**.
3. For AI mode, choose "AI", paste your own Anthropic API key. It is stored only in your browser's localStorage and sent only to `api.anthropic.com`.

## Privacy and safety
- Text is rendered with `textContent` only, so pasted content cannot inject HTML.
- Offline mode sends nothing anywhere.
- AI mode sends only the text you paste, only when you choose it.
- Note for production: a browser-held API key is fine for a demo; a real deployment should proxy requests through a backend.

## Limitations (honest)
- Offline mode is extractive: it picks existing sentences rather than rewriting them, and ignores reading level beyond summary length.
- Very long text is truncated to 12,000 characters in AI mode.
- Quiz quality depends on input quality; AI mode produces better distractors.

## Roadmap
PDF upload, spaced-repetition scheduling for flashcards, multilingual output, teacher dashboard for class reading lists.

## AI disclosure
- **Claude (Anthropic)** was used as an AI coding assistant to generate the initial code for the app, the README, the Devpost description and the presentation script. The team reviewed, tested and adapted the output.
- **Claude API (`claude-haiku-5-5`)** powers the in-app AI mode at runtime.

## Team
_Add names here._

## License
MIT
