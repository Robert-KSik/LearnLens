# Devpost Submission Text (copy and paste into each field)

**Project name:** LearnLens

**Tagline:** Turn any dense reading into a summary, flashcards and a quiz, at your reading level, free.

**Track:** Education

## Inspiration
Students with dyslexia, ESL learners and anyone without a tutor are handed dense reading and no help studying from it. Most study tools need subscriptions or paid AI credits, which shuts out the students who need them most.

## What it does
Paste any text and LearnLens produces a plain-language summary, key terms with definitions, flip flashcards, and a self-grading quiz with explanations. Users choose a reading level (Simple, Standard, Advanced). Accessibility features include read-aloud, dyslexia-friendly text, high-contrast mode and full keyboard support.

## How we built it
A dependency-free single-page web app (HTML, CSS, JavaScript).
- **AI mode:** calls the Claude API (`claude-haiku-5-5`) with a prompt that returns structured JSON for the summary, terms and quiz, grounded only in the user's text.
- **Offline mode:** a built-in extractive engine (word-frequency sentence ranking, key-term extraction, cloze-style quiz generation) so the tool works with no API key and no data leaving the device.
- Automatic fallback to offline mode if the AI call fails. All output is rendered via `textContent` to prevent HTML injection.

## Challenges we ran into
Getting reliable structured JSON from the model, building decent quiz distractors without AI, and keeping the app useful with zero credits.

## Accomplishments that we're proud of
A fully working tool that is genuinely useful even with no AI credits, with accessibility built in from the start.

## What we learned
Equity and access are design constraints, not afterthoughts. A graceful offline fallback made the project stronger, not weaker.

## What's next
PDF upload, spaced-repetition flashcards, multilingual output, a teacher dashboard, and a classroom pilot for real user feedback.

## Built with
html, css, javascript, claude-api, web-speech-api

## AI tools disclosure
- **Claude (Anthropic)** was used as an AI coding assistant to generate the initial app code, README, this description and the presentation script. The team reviewed, tested and adapted it.
- **Claude API (`claude-haiku-5-5`)** powers the AI mode inside the working project.

## Try it / links
- Code repository: _paste your GitHub link here_
- Live demo: _paste your GitHub Pages / Netlify link here_
- Demo video: _paste your video link here_
