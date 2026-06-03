# Express Views

## Purpose of This Page

This page defines the recommended EJS view structure for the Tapitude Creator Hub MVP.

## Main Direction

Tapitude should use Express with EJS templates for server-rendered pages.

- Use `views/` for `.ejs` templates rendered by Express.
- Use `views/partials/` for reusable page pieces.
- Use `public/` for browser-loaded static files such as CSS, client-side JavaScript, images, and icons.

## Recommended Express Setup

In `src/app.js`, the app will need settings similar to this:

```js
const path = require("path");
const express = require("express");

const app = express();

app.set("view engine", "ejs");
app.set("views", path.join(__dirname, "..", "views"));

app.use(express.static(path.join(__dirname, "..", "public")));
```

## Recommended View Structure

```txt
views/
├── layouts/
│   └── main.ejs
├── partials/
│   ├── head.ejs
│   ├── nav.ejs
│   ├── sidebar.ejs
│   ├── flash-messages.ejs
│   └── footer.ejs
├── auth/
│   └── login.ejs
├── admin/
│   ├── dashboard.ejs
│   ├── analytics.ejs
│   └── creators/
│       ├── index.ejs
│       ├── show.ejs
│       ├── new.ejs
│       └── edit.ejs
├── creator/
│   ├── dashboard.ejs
│   ├── profile.ejs
│   └── posts/
│       ├── index.ejs
│       ├── active.ejs
│       ├── scheduled.ejs
│       ├── new.ejs
│       └── edit.ejs
├── public/
│   ├── creator-page.ejs
│   └── post-page.ejs
└── errors/
    ├── 404.ejs
    └── 500.ejs
```

## Page Responsibilities

### Admin Views

Admin views should support:

- Viewing creator accounts
- Creating creator accounts
- Disabling/deleting creator accounts
- Selecting a creator
- Viewing that creator's active posts
- Deleting creator posts
- Viewing basic analytics

### Creator Views

Creator views should support:

- Viewing dashboard summary
- Seeing active post count, such as `18/25`
- Seeing scheduled post count, such as `4/25`
- Creating/editing posts
- Uploading media
- Publishing or scheduling posts
- Updating profile/page information
- Finding the support email link

### Public Views

Public views should support:

- Viewing a creator page with the latest 25 active posts
- Viewing one active post by slug
- Displaying media previews when available
- Applying creator profile/theme settings

## Static Assets

Use `public/` for files the browser loads directly:

```txt
public/
├── css/
├── js/
└── assets/
```

## Related Documentation

- [Directory Structure](https://github.com/enockola/tapitude/wiki/Directory-Structure)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
