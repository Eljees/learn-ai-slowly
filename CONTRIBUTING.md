# Contributing

Thanks for helping people learn AI slowly, in simple words.

## The one big rule

Write like you are explaining to a smart friend who is new to AI. Short sentences. No jargon without explaining it. If a 12-year-old would get stuck, simplify.

## Add a glossary word

1. Open `data.js` and find the `words` list.
2. Add an entry like this:

```js
{ term: "prompt", category: "Basics", meaning: "The instruction or question you give to an AI model.", example: "'Summarise this in 3 lines' is a prompt." }
```

3. Categories are: `Basics`, `LLMs`, `Building`, `Agents`, `Evals`.
4. Keep the meaning to one or two short sentences, and always add a real-life example.

## Add or improve a lesson

1. Open `data.js` and find the `stages` list.
2. Each lesson needs: `title`, `minutes` (4 or 5), `explanation` (2–3 simple sentences), `analogy` (one everyday comparison), and `tryIt` (one small exercise the reader can do in a minute).
3. Keep lessons in order: each one should build gently on the ones before it.

## Update the Latest snapshot

1. In `data.js`, update `latestSnapshotDate` and the `latest` list.
2. Each item needs a headline, what happened, why it matters, one new word with its meaning, and a source name plus the exact source URL.
3. Only use claims you can point to in the source. When in doubt, leave it out.

## Before you open a pull request

- Open `index.html` in your browser and check your change looks right on a phone-sized window too.
- Make sure the JavaScript still runs: no red errors in the browser console.
- One change per pull request, with a short, clear title.
