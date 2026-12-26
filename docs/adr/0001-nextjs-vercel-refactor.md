# 0001. Next.js Vercel Architecture

Status: Accepted
Date: 2026-06-14

## Context

- App analyzes public SoundCloud profiles; graph-first discovery UI on Vercel; code is public on GitHub.
- Full local cache: tens of thousands of second-degree artists, >100k edges, personal taste history → too large for browser rendering, must not be public repo data.

## Decision

- TypeScript Next.js App Router on Vercel (Node.js runtime).
- Route handler for live SoundCloud analysis; pure TS graph/ranking logic; client-only canvas graph; small fictional demo fixture.
- Full local caches and generated HTML/text outputs stay gitignored.
- Seed set = deduplicated union of artists from target liked tracks/playlists + target followings. Each seed has `seedSource: "liked" | "followed" | "both"`.

## Consequences

- Analysis response must stay bounded (Vercel Functions + browser limits).
- SoundCloud access relies on unofficial public web/API → route handlers must return clear partial-failure warnings.
- Public repo data limited to the small demo fixture.

## Alternatives (rejected/deferred)

- Commit full cache for cache-first behavior: rejected (personal data, too large).
- Database cache in v1: deferred until live capped analysis is validated.
- Render entire second-degree graph: rejected (node/edge count).
