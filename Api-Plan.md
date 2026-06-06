A concise route map for the Tapitude Creator Hub. Detailed business rules are documented in related pages:

- [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)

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
/api/auth

```txt
GET /login
POST /login
POST /logout
```

## Admin
/admin

```txt
GET    /api/admin/users
POST   /api/admin/users
GET    /api/admin/users/:id
PATCH  /api/admin/users/:id
DELETE /api/admin/users/:id
GET    /api/admin/creators/:creatorId/posts
DELETE /api/admin/creators/:creatorId/posts/:postId
```

## Creator

```txt
GET   /api/creator/dashboard
GET   /api/creator/profile
PATCH /api/creator/profile
```

## Media (tbd)

```txt
GET /uploads/:filename
GET /c/:creatorSlug
GET /p/:postSlug
```

### Content Hub

```txt
GET /c/:creatorSlug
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

