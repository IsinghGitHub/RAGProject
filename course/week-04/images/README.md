# Week 4 images

Three screenshots, all of the Swagger page the Day 1 "done when" asks you to check.

| File | Shows |
|---|---|
| `docs-endpoints.png` | the three endpoints, so you can tell you are on the right page |
| `docs-answer-schema.png` | `Schemas → Answer` expanded: six fields, `confidence` bounded `[0, 1]` |
| `docs-try-it-out.png` | the live response body with `schema_version: "v1"` |

`docs-try-it-out.png` was captured **without an API key**, so it shows the stand-in model's
fallback values — `confidence: 0.5`, `sources: []`, `cost_usd: 0.0001`. That is what a
participant sees before they set a key, which is why it is the honest one to publish.

## If you recapture these

Captured headless against a local server, so no hostname, profile or user path appears.

- Serve on **localhost** only, and crop so no address bar is in frame.
- Screenshot the **element**, not the window — a window capture pulls in the OS chrome,
  the bookmarks bar and whatever else is on screen.
- Never capture the browser's URL bar. Port numbers in a picture go stale and then
  contradict the commands in the guide.
- No real names, mail addresses or document content in a sample question.

> The pre-commit hook greps staged paths and added lines. **It cannot read pixels.** A
> screenshot is outside the brand guard, so this checklist is the only gate — look at the
> image before you commit it.
