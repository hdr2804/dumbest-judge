# The Dumbest Judge ⚖️

**200,000 parameters. Zero taste.**

Live: https://hdr2804.github.io/dumbest-judge/

A tiny language model that lives entirely inside Ethereum re-judges real
[poidh](https://poidh.xyz) bounties in a knockout tournament. Every match is one
real onchain `eth_call` to the ChatEVM model contract — no API key, no oracle,
no taste. Then we check whether the dumbest judge onchain agrees with the
humans who actually picked the winner.

Built for [poidh bounty #1601 — "Build the coolest thing using ChatEVM × poidh"](https://poidh.xyz/base/bounty/1601)
(0.0077 ETH, judged).

## How it works

### The judge: ChatEVM

[ChatEVM](https://chatevm.abxfs.app) is a ~200,000-parameter chat model whose
weights and inference live inside the EVM on Ethereum mainnet (CC0). Anyone can
call it for free via `eth_call`:

- Model front door: [`0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0`](https://etherscan.io/address/0x3165ad535cfde975687fcb1999a7b6f8e9b1c6d0)
- Token contract: [`0x84cfff976d10ab1aeb73af9bc41f0f6d0fe2264a`](https://etherscan.io/address/0x84cfff976d10ab1aeb73af9bc41f0f6d0fe2264a)
- `chat(bytes prompt)` — selector `0x5277e753`. Calldata is the selector, an
  offset word (32), a length word, then the UTF-8 prompt padded to 32 bytes.
  It returns `Answer { bytes read; bytes reply; bytes32 seed }`: what the model
  read, what it replied, and the seed that makes the reply reproducible.
- Prompts are capped at ~12 tokens / 160 bytes (longer reverts `"too long"`),
  and inference burns roughly 10M gas inside the call, so the app sets
  `gas: 0x1000000`. Replies are deterministic per (prompt, seed).
- The app pins each call to a specific block (it fetches `eth_blockNumber`
  first, then calls at that block) and shows the block, seed, prompt and raw
  reply verbatim for every match. Public RPCs are tried in order with fallback:
  `ethereum-rpc.publicnode.com`, `eth.drpc.org`, `rpc.mevblocker.io`,
  `eth.llamarpc.com`.

### The cases: poidh

Entrants come live from poidh's public data endpoint,
`GET https://poidh.xyz/<chain>/bounty/<id>/data` (chains: `base`, `mainnet`,
`arbitrum`; CORS-open). It returns the bounty title, pool, status, the winning
claim, and every claim's id, title and issuer. Presets are four decided Base
bounties (#1586, #1583, #1578, #1577 — each verified completed with a human
winner before being hardcoded) plus #1601 itself in live mode, and any other
bounty can be loaded by chain + id.

### The tournament

1. The field is capped at 16 claims (≤15 matches) to bound onchain calls. The
   human winner and the app maker's entry are always included when present;
   the rest are sampled with a shuffle seeded by the bounty id, so everyone
   gets the same bracket. The cap is disclosed in the UI.
2. Each claim title is squashed to a two-word "short name" (stopwords stripped,
   duplicates de-duplicated with a later distinctive word) so a match prompt
   like `"gram night or fraud desk"` fits the model's token limit. In practice
   the tiny tokenizer reverts `"too long"` on many 5-word prompts (verified
   live: `"scam detective or scam drill"` reverts, `"gram night or fraud desk"`
   works), so the app shrinks the prompt progressively — dropping words, then
   truncating — until the judge can read it, and discloses the shrink on the
   match card.
3. Each pairing is one real `eth_call`. If the reply names a distinctive word
   from one side, that side advances — *the judge spoke*. If it mumbles about
   something else entirely, the winner is decided by the parity of the onchain
   seed and labelled honestly as a *seed coin-flip*.
4. The champion is compared with the actual human winner: **AGREE** or
   **DISAGREE** stamp. For open bounties: "the judge has spoken, humans
   pending." Results on decided bounties feed a local accuracy scoreboard
   (localStorage, latest run per bounty, only real runs counted).

## Honest limitations

- The judge is genuinely dumb. It often replies with something unrelated to
  either entrant; those matches are seed coin-flips and are labelled as such.
- Two-word short names lose most of what made a claim good. This is a comedy
  court, not an evaluation framework.
- Fields over 16 claims are sampled, so the human winner can be eliminated by
  a claim that wouldn't have made a full bracket — and vice versa. The sample
  is seeded and disclosed.
- Replies depend on the block/seed, so re-running a trial can crown a
  different champion. The scoreboard keeps the latest run per bounty.
- Public RPCs can be slow or rate-limited; the app falls back across four of
  them and reports failure plainly rather than faking a verdict.

## Run it

Single static page, no build step, vanilla JS:

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Credits

- [ChatEVM](https://chatevm.abxfs.app) — the onchain model (CC0).
- [poidh](https://poidh.xyz) · [docs](https://docs.poidh.xyz) — the bounties.

## License

MIT — see [LICENSE](LICENSE).
