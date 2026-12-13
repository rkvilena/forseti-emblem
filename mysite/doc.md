Forsetiemblem is a Retrieval-Augmented Generation app that answers questions about Fire Emblem
chapters. It ingests chapter pages from the Fire Emblem Wiki, stores them as embedded chunks in
Postgres, and serves a chat UI that retrieves the relevant chunks and answers with OpenAI. The whole
system is a thin Next.js client over one FastAPI service that owns ingestion, retrieval, and every
write.

## The problem
The raw material is messy wiki content, and answers must stay grounded in it rather than in the
model's memory. The app is also a public demo holding an OpenAI key, so every request spends real
money unless the server caps it. Those two constraints — grounded answers from unstructured source
text, and a hard ceiling on cost — shape the design more than the UI does.

## Shape of the system
- A FastAPI service owns ingestion, retrieval, chat, and all database writes — the only stateful writer.
- Postgres 16 + pgvector holds chapters, chunks, and their embeddings in one datastore; retrieval is an in-database cosine-distance query.
- Redis backs rate limiting, session quotas, and cooldowns; chat endpoints require it.
- The Next.js client is read-mostly and reaches data only through the JSON API.
- OpenAI supplies both the embeddings and the chat completion.
- Flow: wiki page → parse → chunk → embed → Postgres; then question → embed → top-k chunks → bounded context → OpenAI → answer + sources.

## Key decisions
- Embeddings live in pgvector, in the same Postgres as the chapters, instead of a separate vector store — one datastore, no extra service, and retrieval stays transactional with the data.
- Cost and abuse controls are server-side and non-negotiable: message-length cap, `top_k` clamp, per-IP rate limits, anonymous session quotas and cooldowns, plus optional Turnstile. The client cannot raise its own limits.
- Ingestion is an explicit operator action, separate from the request path. Chapters are ingested on demand by wiki title; the chat has nothing to answer until one is.
- The external SDKs (OpenAI, Redis, MediaWiki) sit behind ports, so the core RAG pipeline is testable with fakes and the providers are swappable.

## Boundaries
- Anonymous and single-tenant: no accounts or user data — only per-IP and per-session-cookie limits.
- Chat requires a reachable Redis; without it, chat routes fail while the rest of the API still serves.
- Responses are delivered whole; the "typing" effect is a client-side reveal of already-complete text — there is no server streaming.
- Content comes from the Fire Emblem Wiki (CC BY-SA 3.0); the project is unaffiliated with Nintendo.

## Stack
Python 3.11 / FastAPI · Postgres 16 + pgvector · Redis · OpenAI (text-embedding-3-small, gpt-4o-mini) · Next.js 15 / React 19 / TypeScript / Tailwind · Docker, Google Cloud Run

## Going deeper
- Backend architecture, API, and RAG internals: https://github.com/rkvilena/forseti-emblem/blob/main/documentation/backend.md
- Frontend architecture and chat flow: https://github.com/rkvilena/forseti-emblem/blob/main/documentation/frontend.md
- Setup and commands: https://github.com/rkvilena/forseti-emblem/blob/main/README.md
