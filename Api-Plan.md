# API Plan

This is a starter API plan for the Tapitude Creator Hub.

## Auth Routes

```txt
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

## Admin Routes

```txt
GET    /api/admin/users
POST   /api/admin/users
GET    /api/admin/users/:id
PATCH  /api/admin/users/:id
DELETE /api/admin/users/:id
```

Admin routes should be protected so only users with the `admin` role can access them.

## Creator Routes

```txt
GET   /api/creator/dashboard
GET   /api/creator/profile
PATCH /api/creator/profile
```

Creator routes should be protected so only logged-in creators can access their own information.

## Content Post Routes

```txt
GET    /api/content-posts
POST   /api/content-posts
GET    /api/content-posts/:id
PATCH  /api/content-posts/:id
DELETE /api/content-posts/:id
```

The `POST` and `PATCH` routes should support media uploads.

Possible content actions:

```txt
PATCH /api/content-posts/:id/publish
PATCH /api/content-posts/:id/schedule
PATCH /api/content-posts/:id/unpublish
```

## Media Routes

For development, uploaded media can be served from a local uploads route:

```txt
GET /uploads/:filename
```

For production, this may be replaced by a cloud storage URL.

## Public Consumer Routes

Consumers do not need accounts.

### Public creator history

```txt
GET /c/:creatorSlug
```

This route should show the latest 10 published posts from that creator.

Example query behavior:

```txt
Find posts where:
creatorId = selected creator
status = published

Sort by:
publishedAt descending

Limit:
10
```

### Individual public post

```txt
GET /p/:postSlug
```

This route should show one published post by slug.

## Health Check Route

```txt
GET /api/health
```

This route can be used to confirm that the server is running.
