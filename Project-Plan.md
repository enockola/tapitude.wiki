# Project Plan

## Project Summary

Tapitude Creator Hub is a dashboard where content creators can manage posts that will eventually be viewed by consumers through NFC-connected public URLs.

The current scope is focused on:

- Creator dashboard
- Admin dashboard
- Backend API
- MongoDB database
- Media upload support
- Public consumer view
- Documentation
- Deployment/scalability planning

The NFC chip implementation is not the main focus yet. The main focus is making sure creator content can be created, stored, customized, published, and displayed through public URLs.

## Recommended Stack

- **Backend:** Node.js + Express.js
- **Database:** MongoDB
- **Frontend:** EJS views, CSS, and client-side JavaScript
- **API style:** REST-style endpoints
- **Authentication:** Session or cookie-based login for dashboard users
- **Media uploads:** Local uploads for development, cloud storage recommended for production


Since the project is using Express, the HTML pages should be handled as EJS templates inside a `views/` folder.

The CSS, JavaScript, images, and icons should stay in `public/` because those are static assets served directly to the browser.

Recommended approach:

- Use `views/` for `.ejs` templates
- Use `views/partials/` for reusable page pieces
- Use `views/errors/` for error pages
- Use `public/css/` for CSS files
- Use `public/js/` for browser JavaScript
- Use `public/assets/` for images and icons

## Main Features Needed

### Admin Features

- Admin login
- Create creator accounts
- View creator accounts
- Edit creator account status
- Possibly view creator content for support/moderation

### Creator Features

- Creator login
- View dashboard
- Create content posts
- Edit content posts
- Upload media for posts
- Schedule content for later
- Publish content right away
- Preview public post/page
- Customize page theme

### Public Consumer Features

- View a creator's public content page
- View the latest 10 published posts from that creator
- View individual public posts
- No login required
- Access content through a public URL connected to an NFC chip

Example public creator history route:

```txt
/c/:creatorSlug
```

Example individual post route:

```txt
/p/:postSlug
```

## Media Upload Direction

Tapitude now supports media uploads for creator posts.

For development, media can be stored in a local `uploads/` folder. Uploaded files should not be committed to GitHub.

For production, the team should plan for a dedicated storage service such as Cloudinary, AWS S3, Google Cloud Storage, Azure Blob Storage, or another sponsor-approved storage provider.

## MVP Scope

The MVP should stay focused:

- Admin can create creator accounts
- Creator can log in
- Creator can create/edit content posts
- Creator can upload media for posts
- Creator can schedule or publish content
- Public creator page displays the latest 10 published posts
- Individual public post pages display post details and media
- MongoDB stores users, creator profiles, content posts, media metadata, and theme settings

## Future Improvements

- Analytics
- Password reset
- Email invitations
- Team accounts
- More advanced themes
- Version history
- Archive status
- Full Swagger/OpenAPI documentation
- Draft-saving/autosave if creators request it later
- Cloud media storage integration
- Media optimization/transcoding
