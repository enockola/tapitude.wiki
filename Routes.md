A concise route map for the Tapitude Creator Hub.

In the codebase root routes are written directly in `/src/server.ts`, Sub-routes are in `src/routes` and `src/controllers`

# Routes
| Area | Purpose |
| --- | --- |
| Auth | For authentication, login and logout |
| Admin | Creator account management, creator post management, analytics |
| Creator | Dashboard, profile, post management |
| Media | Development upload serving |
| Public | Creator public page and individual public post page |
| Health | Server health check |

## Auth
/auth

```txt
GET /login
POST /login
POST /logout
```

## Admin
/admin

```txt
GET    /users
POST   /users
GET    /users/:id
PATCH  /users/:id
DELETE /users/:id
GET    /creators/:creatorId/posts
DELETE /creators/:creatorId/posts/:postId
```

## Creator
/creator

```txt
GET /dashboard
GET /content
GET /profile
```

## Content Hub
/content-pages

```txt
GET /c/:creatorSlug
```

## Media (tbd)
```txt
GET /uploads/:filename
GET /c/:creatorSlug
GET /p/:postSlug
```

## Health Check (tbd)
```txt
GET /api/health
```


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

***

## Related Documentation

- [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views)

