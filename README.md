# BITMAZE//256

**Every Bitcoin address is a maze no one has ever seen.**
**Ogni indirizzo Bitcoin è un labirinto che nessuno ha mai visto.**

Turn any real Bitcoin address into a cinematic 3D journey — mathematically exact, powered by live blockchain data.

🎮 **Live demo:** https://GIORGIO.github.io/bitmaze256/ *(sostituisci con l'URL reale dopo il deploy)*

## How it works / Come funziona

1. **Decoding** — the address is decoded live: UTF-8 bytes → SHA-256 → 256 bits (the maze DNA)
2. **The Dichotomic Descent** — each bit halves the space (Morton coordinates): Universe → Galaxy → Star System → Planet → Surface → Metropolis → Atomic coordinates. After 256 halvings, **one point among 2²⁵⁶ remains** — injective by construction: no two addresses can ever share it
3. **The Maze** — the same bits draw the path: `0` = one step forward (cyan), `1` = turn (orange). Revisited cells become bridges
4. **The Vault** — a glass chest at the end replays the wallet's real history: golden coin rain for deposits, sky fountains for withdrawals, dates scrolling from the wallet's true first transaction

All in a synthwave world: retro striped sun, neon grid, wireframe mountains, a procedural cypherpunk metropolis.

## Features

- 🌐 Italian / English
- 📡 Live data from mempool.space + blockchain.info (public addresses only — **no keys, ever**)
- 📖 Crypto Codex: SHA-256, secp256k1, Base58Check, Bech32, UTXO — nerd-grade explanations
- ☰ Full transaction list with explorer links
- 🔗 Shareable URLs: `index.html?addr=1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa`
- Single self-contained HTML file, no build step

## Run locally / Esecuzione locale

Just open `index.html` in a browser (internet required for Three.js CDN and blockchain APIs), or:

```bash
python -m http.server 8420
# → http://localhost:8420
```

## Credits

**Giorgio Leggio** · built with **Claude Fable** · July 2026
