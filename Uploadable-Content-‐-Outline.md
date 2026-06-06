# Content Strategy

## Purpose of This Page

This page is the source of truth for Tapitude content rules, post limits, scheduling behavior, and public display behavior.

## Content Model Summary

Creators create content posts that can include:

- Title
- Body or description text
- Uploaded media
- Button text
- External link
- Status
- Scheduled publish time
- Published date/time
- Public slug

Media-specific details are documented in [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage).

## Post Statuses

Recommended MVP post statuses:

```txt
active
scheduled
```

### Active

An active post is visible on the creator's public Tapitude page.

### Scheduled

A scheduled post is queued to become active at a future date and time. Scheduled posts are not visible publicly until they become active.

Optional future statuses, if needed later:

```txt
draft
disabled
```

## Post Limits

Each creator can have:

- Up to **25 active posts**
- Up to **25 scheduled posts**

These limits should be enforced by the backend, not only by the UI.

## Public Creator Page Rule

The public creator page should show the latest **25 active posts** for the selected creator.

Recommended route:

```txt
GET /c/:creatorSlug
```

Recommended query behavior:

```txt
creatorId = selected creator
status = active
sort by publishedAt descending
limit 25
```

Scheduled posts, disabled posts, and deleted posts should not appear publicly.

## Individual Public Post Rule

The individual public post page should show one active public post.

Recommended route:

```txt
GET /p/:postSlug
```

A post should be public only when:

- The post exists
- The post has `status = active`
- The creator account is active
- The creator public page is active

## Active Post Retention Rule

When a creator publishes a new post and already has 25 active posts, the system should permanently delete the oldest active post and its associated media.

This keeps only the latest 25 active posts available for the creator.

Recommended publish behavior:

1. Check the creator's current active post count.
2. If the creator has fewer than 25 active posts, publish the new post.
3. If the creator already has 25 active posts, find the oldest active post by `publishedAt`.
4. Delete the oldest active post from the database.
5. Delete the oldest active post's associated media from storage.
6. Publish the new post as active.

## Scheduled Post Rule

Creators can have up to 25 scheduled posts queued for future publishing.

When a creator tries to schedule a new post:

1. Check the creator's scheduled post count.
2. If the creator has fewer than 25 scheduled posts, allow the post to be scheduled.
3. If the creator already has 25 scheduled posts, reject the request and show a clear error message.

When a scheduled post reaches its scheduled date/time:

1. The system should convert it from `scheduled` to `active`.
2. The system should set `publishedAt`.
3. The system should enforce the 25 active post limit.
4. If needed, the system should permanently delete the oldest active post and its media.

## Creator Dashboard Content Counts

The creator dashboard should show clear post counts:

```txt
Active posts: 18/25
Scheduled posts: 4/25
```

This helps creators understand how much content they can still publish or queue.

## Example User Flow

1. Admin creates a creator account.
2. Creator logs into Tapitude.
3. Creator creates a post with title, body, link, and media.
4. Creator publishes the post immediately or schedules it for later.
5. Tapitude stores the post and media metadata.
6. The public creator page displays up to 25 active posts.
7. If a 26th active post is published, the oldest active post and media are deleted.

## Content Fields

Recommended MVP post fields:

```txt
_id
creatorId
title
slug
body
buttonText
externalLink
status
scheduledFor
publishedAt
createdAt
updatedAt
```

## Related Documentation

- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views)
