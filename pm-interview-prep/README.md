# PM · AI PM · TPM Interview Framework Map

A one-page study map of how to answer every common product interview question, built from the main prep sites and AI PM guides and checked against their source pages.

<img src="framework-map.png" alt="The full framework map: 23 cards covering the interview loop, PM core questions, AI PM questions and TPM questions" width="480">

---

## 1. Business goal

Prep sites each teach a slice of the PM interview, and they overlap and contradict each other. Studying them one by one wastes the weeks before a loop. This map puts the whole interview on one page: identify the question type, pick the framework, run its steps, and know which step the interviewer weighs most. Each card names its source, so any step can be checked against the original page.

## 2. How to read a card

- **Boxes left to right** are the steps, in the order you say them out loud.
- **Pink** marks the step that matters most. Blue marks supporting steps.
- **Orange line** under the title is the one idea to remember.
- **Grey footer** lists the sources the card was built from.

## 3. Cards

The full map is [`framework-map.png`](framework-map.png). The editable source is [`framework-map.html`](framework-map.html). Each card is also a separate image in [`cards/`](cards/).

| # | Card | Track |
|---|---|---|
| 00 | The loop, and which question types each track gets | All |
| 01 | Universal answer loop (any question) + RADAR | All |
| 02 | Product sense and design | PM |
| 03 | Analytical thinking and metrics | PM |
| 04 | Prioritization and trade-offs (+ SCALE for AI features) | PM |
| 05 | Product strategy | PM |
| 06 | Estimation | PM |
| 07 | Behavioral and culture fit | PM |
| 08 | AI product sense: two formats (BUS · vibe coding) | AI PM |
| 09 | How to build an AI product | AI PM |
| 10 | Designing evals | AI PM |
| 11 | AI product metrics | AI PM |
| 12 | AI technical fluency | AI PM |
| 13 | AI incident: biased or harmful output | AI PM |
| 14 | Ship or no-ship for an AI feature | AI PM |
| 15 | Build vs buy, which AI pattern | AI PM |
| 16 | Evaluating agents, explaining AI to execs | AI PM |
| 17 | AI product strategy, operating model | AI PM |
| 18 | Agents, RAG, human in the loop | AI PM |
| 19 | Five AI frameworks worth naming in an answer | AI PM |
| 20 | TPM system design | TPM |
| 21 | TPM program sense and execution | TPM |
| 22 | What changed in 2026, and how to prep | All |

## 4. Sources

Every page the cards draw on is listed in [`SOURCES.md`](SOURCES.md): IGotAnOffer, Aced (formerly Exponent), Lenny's Newsletter (Ben Erez), Aakash Gupta, Product School, Educative, Amazon, Product Talk, Productboard, the open-source AI PM Toolkit and several Medium articles. The frameworks belong to their authors; this map only summarizes and links them.

## 5. Updating the map

Edit `framework-map.html`, then render it with headless Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new \
  --hide-scrollbars --force-device-scale-factor=2 --window-size=1492,9500 \
  --screenshot=framework-map.png "file://$PWD/framework-map.html"
```

Then crop the empty space at the bottom. The single-card images in `cards/` are each `<section class="card">` rendered on its own: 772px wide for half-width cards, 1492px for full-width ones.
