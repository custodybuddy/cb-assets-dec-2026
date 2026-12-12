# Blog assets

Single source of truth for CustodyBuddy blog imagery. Other repos copy this folder; edit here first.

| Folder | Holds | Used by |
| --- | --- | --- |
| `covers/` | One image per topic, used as a post's card and header image. Several posts may share a cover. | `app/blog/posts.ts` (`image`) |
| `heroes/` | Wide page-level artwork for the blog archive and landing sections. | `app/blog/blog-archive.tsx` |
| `library/` | Reusable graphics not yet assigned to a post. Pick from here before making something new. | — |

## Adding a graphic

- Name files by **topic**, not by post: `parenting-schedule.jpg`, not `post-7-final-v2.jpg`. Lowercase kebab-case only.
- Put it in `library/` until a post uses it, then move it to `covers/` or `heroes/` and update the reference.
- Prefer `.webp` (or `.jpg`) and keep covers at 3:2 and at least 1200px wide.
- Keep readable text out of the artwork; titles and claims belong in HTML.
- Give every used image real alt text in `posts.ts`, unless it is decorative.
