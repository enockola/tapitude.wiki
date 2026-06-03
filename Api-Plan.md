# API Plan

## Purpose of This Page

This page provides a concise route map for the Tapitude Creator Hub MVP.

Detailed business rules are documented in related pages:

- [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)

## Route Summary

| Area | Routes |
| --- | --- |
| Auth | Login, logout, current user |
| Admin | Creator account management, creator post management, analytics |
| Creator | Dashboard, profile, post management |
| Media | Development upload serving |
| Public | Creator public page and individual public post page |
| Health | Server health check |

## Auth Routes

```txt
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

Used for admin and creator authentication.

## Admin Account Routes

```txt
GET    /api/admin/users
POST   /api/admin/users
GET    /api/admin/users/:id
PATCH  /api/admin/users/:id
DELETE /api/admin/users/:id
```

Used by admins to create, view, update, disable, and delete creator accounts.

Public creator signup is out of scope, so `POST /api/admin/users` is the main account creation route.

## Admin Creator/Post Management Routes

```txt
GET    /api/admin/creators/:creatorId/posts
DELETE /api/admin/creators/:creatorId/posts/:postId
```

Used by admins to select a creator, view that creator's active posts, and delete posts.

When an admin deletes a post, the associated media should also be deleted. See [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage).

## Admin Analytics Route

```txt
GET /api/admin/analytics
```

Used to return basic MVP analytics.

Possible analytics include:

- Total creator accounts
- Active creator accounts
- Active posts
- Scheduled posts
- Uploaded media items
- Basic page/post view counts, if implemented

## Creator Dashboard and Profile Routes

```txt
GET   /api/creator/dashboard
GET   /api/creator/profile
PATCH /api/creator/profile
```

Used by creators to view dashboard data and manage their own profile/page information.

The creator dashboard should include active and scheduled post counts:

```txt
Active posts: 18/25
Scheduled posts: 4/25
```

## Creator Content Post Routes

```txt
GET    /api/content-posts
POST   /api/content-posts
GET    /api/content-posts/:id
PATCH  /api/content-posts/:id
DELETE /api/content-posts/:id
```

Used by creators to create, view, update, and delete their own posts.

The `POST` and `PATCH` routes should support media uploads.

## Content Action Routes

```txt
PATCH /api/content-posts/:id/publish
PATCH /api/content-posts/:id/schedule
PATCH /api/content-posts/:id/unpublish
```

Used to change a post's status.

Notes:

- Publishing should enforce the 25 active post limit.
- Scheduling should enforce the 25 scheduled post limit.
- A scheduled post should not appear publicly until its scheduled publish date and time.
- If `unpublish` is used, the team should decide whether it changes the post to `scheduled`, `disabled`, or another future status.

## Media Route

```txt
GET /uploads/:filename
```

Used during development to serve uploaded media locally.

For production, media should be served from a cloud storage URL or sponsor-approved storage provider.

## Public Consumer Routes

Public consumers do not need accounts.

```txt
GET /c/:creatorSlug
GET /p/:postSlug
```

### Public Creator Page

```txt
GET /c/:creatorSlug
```

Shows the creator's public Tapitude page with the latest 25 active posts.

Recommended query behavior:

```txt
creatorId = selected creator
status = active
sort by publishedAt descending
limit 25
```

### Individual Public Post

```txt
GET /p/:postSlug
```

Shows one active public post by slug.

Scheduled, disabled, or deleted posts should not be publicly accessible.

## Health Check Route

```txt
GET /api/health
```

Used to verify that the server/API is running.

## API Business Rules

The API should enforce these rules:

- Admin-only routes require the `admin` role.
- Creator-only routes require the `creator` role.
- Creators can only manage their own profile, posts, and media.
- Public consumers do not need accounts.
- Each creator can have up to 25 active posts.
- Each creator can have up to 25 scheduled posts.
- The public creator page returns the latest 25 active posts.
- When a 26th active post is published, the oldest active post and its media are permanently deleted.

## Related Documentation

- [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views)

