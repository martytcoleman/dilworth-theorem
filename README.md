# Dilworth Demo: Incomparability Graph & Prerequisite Poset

An interactive, single-page demo illustrating **Dilworth’s theorem** using a small prerequisite poset on Dartmouth-style course labels. Two views of the same poset: an **incomparability graph** (left) and a **prerequisite poset** (right).

## What it shows

- **Left panel — Incomparability graph**  
  Vertices are courses; an edge means “no prerequisite relation in either direction.” So **cliques** in this graph are exactly **antichains** in the poset. The demo can highlight a maximum clique (= maximum antichain).

- **Right panel — Prerequisite poset**  
  Arrows are prerequisites (e.g. MATH8 → MATH13). You can toggle:
  - **Max antichain** (largest set of pairwise incomparable courses).
  - **Minimum chain cover** (prerequisite “tracks”); by Dilworth, the number of chains equals the size of a maximum antichain.

**Dilworth’s theorem:** *Maximum antichain size = minimum number of chains needed to cover the poset.*

## Running locally

No build step. Use any static server or open the file:

```bash
# Option 1: Python
cd /path/to/dilworth
python3 -m http.server 8080
# Open http://localhost:8080/dilworth.html

# Option 2: Open directly
open dilworth.html
```

## Deploy (e.g. Vercel)

```bash
npx vercel
```

Or connect this repo to [Vercel](https://vercel.com); it will serve the static files. Root URL redirects to the demo via `index.html`.

## Repo structure

| Path | Description |
|------|-------------|
| `dilworth.html` | Main demo (HTML, CSS, JS in one file) |
| `index.html`    | Redirects to `dilworth.html` for a short root URL |
| `assets/`       | Images (e.g. Dartmouth logo) |

## Controls

- **Left:** “Toggle highlight: Max antichain (⇔ max clique)” — highlight a max clique in the incomparability graph. “Shuffle layout” randomizes node positions.
- **Right:** “Toggle highlight: Max antichain” and “Toggle highlight: Chain cover (tracks)” — show a max antichain and a minimum chain cover on the poset. “Shuffle layout” randomizes the poset layout.

All highlights start **off**; use the toggles to turn them on.

## Author

Marty Coleman
