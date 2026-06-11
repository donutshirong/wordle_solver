# Wordle Solver

An information-optimal Wordle assistant. Tell it the colours real Wordle showed you, and it recommends the guess that shrinks the remaining possibilities the most — measured in bits of information (Shannon entropy).

**Live demo:** https://YOUR-USERNAME.github.io/wordle-solver/

## How it works

After each guess, the solver tracks every word still possible given your clues. To pick the next guess it scores all 12,947 NYT-accepted words: for each one it simulates the colour pattern against every remaining possible answer, groups the answers by pattern, and scores how evenly the guess splits them (entropy, in bits). The highest-scoring word wins, with a tiebreak toward words that could themselves be the answer. This greedy strategy solves the average puzzle in about 3.45 guesses and effectively never fails.

There's also a hard-mode toggle (only suggests still-possible answers).

## Running it

It's a single static HTML file — no build step, no server, no dependencies to install. Just open `index.html` in any modern browser, or visit the live demo. All word lists are embedded and every calculation runs locally in your browser.

## Word lists

Built on the New York Times Wordle word lists (2,309 solutions and 10,638 additional accepted guesses), sourced from the [stuartpb/wordles](https://github.com/stuartpb/wordles) project, which scrapes them directly from the game. Common English word lists like these are generally considered public domain.

## License

Released under the MIT License — see [LICENSE](LICENSE).
