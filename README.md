# Обсерваторія лексикону

A single-page vocabulary observatory: a word map, a dictionary, word and grammar trees for each language, copying words and whole branches between languages, and PDF study sheets.

## Run it

Open `index.html` in any modern browser. No build step or server is needed.

To publish it as a website, turn on **GitHub Pages** in the repository: Settings → Pages → Source: *Deploy from a branch* → Branch `main`, folder `/ (root)`. The site then opens at `https://radovius23.github.io/lexicon-observatory2/`.

## Where the data is kept

Everything you add is stored in the browser's `localStorage` on the device you use:

- `obs-lexicon-v1` holds the word map and the dictionary.
- `obs-genome-<language>` and `obs-ggenome-<language>` hold the generated word and grammar trees.

Data does not move between browsers or devices automatically. Data entered in the claude.ai version stays there.

## The tree-building assistant

The assistant that grows a language's word or grammar tree calls Claude through `window.claude`, which exists only when the page runs inside claude.ai. On GitHub Pages or a local copy, everything else works, but the assistant does not.
