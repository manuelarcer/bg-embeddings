# bg-embeddings

> **Note (2026-11-26): this repository was made private. Check whether bg-recommender is broken.**
> The app loads embeddings from `cdn.jsdelivr.net/gh/manuelarcer/bg-embeddings@main/...`, and jsDelivr
> serves only public repositories. On 2026-11-26 that URL returned HTTP 404, so the description-similarity
> feature no longer works. To fix it, make this repository public again or move the files to a host the app can reach.

  Pre-computed semantic embeddings of BoardGameGeek `Description` text, packed
  as a single float32 blob plus an ObjectID index. Powers the description-
  similarity ("More like this" → *Blend* / *Description* modes) feature in
  [bg-recommender](https://github.com/manuelarcer/games/tree/master/apps/bg-reco
  mmender).

  Served via jsDelivr — no build step, no auth, no API key.

  ## What's in the repo
  
  | File | Description |
  |---|---|
  | `embeddings.bin` | Raw `float32` blob, shape `[N, 384]`, packed in row-major
   order. L2-normalized so cosine similarity == dot product. ~15 MB for ~10k
  games. |
  | `embeddings_index.json` | `{ "dim": 384, "count": N, "ids": [ObjectID, ...]
  }`. Row `i` of `embeddings.bin` corresponds to `ids[i]`. |
  | `README.md` | This file. |

  ## How to consume it
  
  ```js
  const base = 'https://cdn.jsdelivr.net/gh/manuelarcer/bg-embeddings@main/';
  const [idx, buf] = await Promise.all([
    fetch(`${base}embeddings_index.json`).then((r) => r.json()),
    fetch(`${base}embeddings.bin`).then((r) => r.arrayBuffer()),
  ]);
  const embs = new Float32Array(buf);   // length = idx.count * idx.dim
  // Cosine of row i against row j == dot product (vectors are normalized).

  For a complete reference implementation see
  apps/bg-recommender/src/embeddings.js
  in the consuming repo.
  
  Model

  ┌─────────────┬───────────────────────────────────────────────────────────┐
  │             │                                                           │
  ├─────────────┼───────────────────────────────────────────────────────────┤
  │ Model       │ sentence-transformers/all-MiniLM-L6-v2 (https://huggingfa │
  │             │ ce.co/sentence-transformers/all-MiniLM-L6-v2)             │
  ├─────────────┼───────────────────────────────────────────────────────────┤
  │ Dimension   │ 384                                                       │
  ├─────────────┼───────────────────────────────────────────────────────────┤
  │ Normalizati │ L2 (normalize_embeddings=True)                            │
  │ on          │                                                           │
  ├─────────────┼───────────────────────────────────────────────────────────┤
  │ Dtype       │ float32                                                   │
  ├─────────────┼───────────────────────────────────────────────────────────┤
  │ Input prepr │ BGG HTML stripped + entities decoded (BeautifulSoup);     │
  │ ocessing    │ whitespace collapsed; truncated to 2000 chars.            │
  └─────────────┴───────────────────────────────────────────────────────────┘

  Regenerating
  
  The pipeline lives in the consuming repo at
  apps/bg-recommender/scripts/ (https://github.com/manuelarcer/games/tree/master
  /apps/bg-recommender/scripts):

  cd apps/bg-recommender/scripts
  .venv/bin/python embed.py
  .venv/bin/python verify_embeddings.py

  Then copy public/embeddings.bin and public/embeddings_index.json into
  this repo, commit, push. See apps/bg-recommender/scripts/upload_embeddings.md
  in the consuming repo for the full refresh workflow.

  License

  The embeddings are derivative of BoardGameGeek game description text. See
  BGG's XML API Terms of Use
  (https://boardgamegeek.com/wiki/page/XML_API_Terms_of_Use)
  for upstream restrictions. This repo's own code (none, currently) is released
  under [pick one to match bgg-images — CC0 / MIT / unlicensed].
