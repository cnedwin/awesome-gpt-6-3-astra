# Contributing

Thanks for helping grow this curated list of public GPT-6.3 Astra use cases.

## What belongs here

We welcome **use cases** — games, 3D / Blender scenes, animation and code-rendered video, video & audio understanding, web design / UI, music, and research — that were built with or prominently feature **OpenAI GPT-6.3 Astra**.

We generally **do not** list:

- Posts that only say GPT-6 Astra / GPT-6.2 Astra / GPT-6 without naming **6.3**
- Pre-release demos (before 2026-12-11 19:00 UTC) attributed to rumored, leaked or “routed” GPT-6.3 builds
- Release rumors, benchmark tables, pricing summaries and launch-news reposts with no original work
- Pure product launch announcements with no original demo
- Prompt-leak dumps or unverifiable “made with AI” posts

## How to add an entry

Open a pull request that updates both:

1. `README.md` — add a bullet under the right section
2. `data/usecases.json` — append a matching object (keeps the list machine-readable)

### Required fields

| Field | Description |
| --- | --- |
| **title** | Short, descriptive name of the use case |
| **url** | Primary link (GitHub repo, article, or original X post) |
| **description** | One sentence: what it is and why it is interesting |
| **source** | One of: `github`, `x`, `web`, `official` |

### Optional fields

| Field | Description |
| --- | --- |
| **demo_url** | Live / playable URL when one exists |
| **stars** | GitHub star count at time of addition (integer, or omit) |
| **notes** | Extra context (X handle, companion blog, etc.) |
| **category** | One of: `official`, `games`, `3d-blender`, `animation-video`, `video-audio-understanding`, `web-ui`, `music`, `research`, `comparisons`, `videos` |
| **author** | Creator handle or name (e.g. `@handle`). Required for every entry |
| **video_type** | For `videos` entries: `video` (or a more specific type such as `game`, `3d`, `animation`, `analysis`, `comparison`) |

### `data/usecases.json` shape

```json
{
  "id": "kebab-case-slug",
  "title": "Demo Title",
  "url": "https://github.com/org/repo",
  "demo_url": "https://example.com/live",
  "source": "github",
  "category": "games",
  "stars": 42,
  "notes": "Optional context",
  "added": "2026-12-12"
}
```

Use `null` for `demo_url` or `stars` when unknown.

### Video entries from X

The **Videos (from X)** section lists video works made with GPT-6.3 Astra. Each entry must link the creator's original post (`https://x.com/<handle>/status/<id>`), whose text makes clear GPT-6.3 Astra was used and which carries a video (or links directly to the video work). Add `"category": "videos"`, `"author": "@handle"` and a `video_type`, credit the author in the README bullet, and list the same video only once (keep the original creator's post, not reposts or quotes).

```md
- [Title](https://x.com/handle/status/123) — @handle — One-sentence description.
```

### README bullet style

```md
- [Title](https://github.com/org/repo) — One-sentence description. [Live demo](https://example.com).
```

Keep descriptions in complete English sentences. A short Chinese subtitle on the project is fine elsewhere; list entries stay English-first.

## Evidence rules

- The linked source must **explicitly** name GPT-6.3 Astra (or an unambiguous spelling such as `GPT 6.3 Astra` / `Astra 6.3` / `gpt-6.3-astra`). A repository whose name contains `gpt-6-3-astra` counts, but say so in `notes`.
- Only works posted after the official release (2026-12-11 19:00 UTC) qualify, unless the author states they were an early tester of the released model.
- Do not infer 6.3 from “the new Astra”, product screenshots alone, or neighboring models.
- Prefer the original creator's post over quote-tweets and commentary posts that reuse their media.

## PR checklist

- [ ] Link resolves and clearly relates to GPT-6.3 Astra
- [ ] Entry is not a duplicate of an existing item
- [ ] `README.md` and `data/usecases.json` stay in sync
- [ ] Live demo URL included when publicly available
- [ ] Source (`github` / `x` / `web` / `official`) is accurate

## License

By contributing, you agree your additions are released under [CC0 1.0](LICENSE) (same as the rest of this list).
