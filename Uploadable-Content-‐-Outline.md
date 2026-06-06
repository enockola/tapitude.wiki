# Content Strategy
This page is the source of truth for Tapitude content rules, post limits, scheduling behavior, and public display behavior.

## Content Model Summary
Creators create content posts that can include:

- Title (string)
- Body or description text (string)
- Uploaded media (string url)
  - Can be images, videos
- Button text (string)
- Button link (string url)

**(Content properties hidden from users):**
- A publish time (Date)
  -  A scheduled post is queued to become active at a future date and time. Scheduled posts are not visible publicly until they become active.
- Public slug (string)
- draft (boolean)
  - Drafts are not visible on content hub

Media-specific details are documented in [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage).

## Post Limits
Each creator can have:
- Up to **25 active posts**
- Up to **X inactive (draft/scheduled) posts**

These limits should be enforced by the backend, not only by the UI.
The public creator page should show the latest **25 active posts** for the selected creator.

## What to do with old content
When a creator publishes a new post and already has 25 active posts, the system should permanently delete the oldest active post and its associated media.

***

## Related Documentation
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views)
