# LearnLens: 3-Minute Demo Day Script

Speak slowly. Bracketed lines are actions. Practice once out loud, it should land near 3:00.

---

### 0:00 - Hook (15s)
"Raise your hand if you have ever stared at a page of textbook and had no idea where to start. [pause] Now imagine that is every page, every day, and reading itself is hard for you."

### 0:15 - Problem (25s)
"Millions of students have dyslexia, learn in a second language, or simply can't afford a tutor. They get dense reading and no help turning it into something they can study. Existing study tools need subscriptions, accounts or paid AI credits. The students who need help most are the ones locked out."

### 0:40 - Solution (20s)
"We built **LearnLens**. Paste any text and in seconds you get a plain-language summary, key terms, flashcards, and a quiz that grades you. You pick the reading level: simple, standard or advanced."

### 1:00 - Live demo (60s)
[Open the app. Click **Load sample**.]
"This is a paragraph about photosynthesis. Reading level: Simple. Generate."
[Summary appears.] "Plain language. Now I hit **Read aloud**, so students who struggle with text can listen." [click]
[Click **Key terms**.] "Every key term with its definition from the text."
[Click **Flashcards**, flip one.] "Flip cards for revision."
[Click **Quiz**, answer one right, one wrong.] "Instant feedback and an explanation, so it teaches, not just tests."
[Tick **Dyslexia-friendly** and **High contrast**.] "And accessibility is built in, not bolted on."

### 2:00 - How it works and why it's different (30s)
"LearnLens has two modes. In **AI mode**, it calls the Claude API to write level-appropriate explanations and quiz questions grounded only in your text. In **Offline mode**, a built-in engine does it with no key, no cost, and no data leaving your device. If the AI call ever fails, we fall back automatically. So a student with zero API credits still gets a working tool. That's the point: access."

### 2:30 - Impact and next steps (20s)
"Next we'll add PDF upload, spaced repetition, and more languages, and pilot it with a classroom teacher for real feedback. LearnLens turns reading from a wall into a path."

### 2:50 - Close (10s)
"Learning shouldn't depend on your budget or how your brain reads. **LearnLens: study smarter, for everyone.** Thank you."

---

## Likely judge questions
- **How do you make sure the AI doesn't invent facts?** The prompt restricts it to facts in the pasted text, and the quiz shows the source explanation. Offline mode only reuses sentences from the text.
- **Why offline mode?** Equity. Not every student or school has API credits or reliable accounts.
- **Is the API key safe?** Stored only in the user's browser, sent only to Anthropic. For production we'd add a backend proxy.
- **How would you validate it?** Test with students and teachers: measure quiz scores and time-to-understand before and after.
- **What did AI tools build vs. you?** Claude helped generate the code and docs; we reviewed, tested and refined it, and disclosed this in the README.
