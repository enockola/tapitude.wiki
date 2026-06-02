# API Plan

This is the updated starter API plan for the Tapitude Creator Hub based on the current project scope and sponsor feedback.

## Project API Scope

The Tapitude Creator Hub API will support three main user groups:

1. **Admins**
   Admins manage creator accounts, creator posts, and basic MVP analytics.

2. **Creators**
   Creators log in to manage their profile, create posts, upload media, and schedule posts.

3. **Public Consumers**
   Public consumers do not need accounts. They scan a Tapitude NFC chip and view a creator’s public page.

Public creator signup is **out of scope** for this MVP. Creator accounts will be created manually by admins.

---

# Auth Routes

```txt
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

## Purpose

These routes handle login, logout, and checking the currently logged-in user.

## Notes

* Admins and creators both use the login route.
* The system should check the user’s role after login.
* Admin-only routes should only be available to users with the `admin` role.
* Creator-only routes should only be available to logged-in creators.

---

# Admin Routes

```txt
GET    /api/admin/users
POST   /api/admin/users
GET    /api/admin/users/:id
PATCH  /api/admin/users/:id
DELETE /api/admin/users/:id
```

## Purpose

These routes allow admins to manage creator accounts.

## Admin User Actions

Admins should be able to:

* View all creator accounts
* Create creator accounts manually
* View one creator account
* Update creator account information
* Disable creator accounts
* Delete creator accounts

## Notes

* Public creator signup is out of scope.
* Creators will not create their own accounts.
* Tapitude will work directly with creators and manually set up their accounts through the admin dashboard.

---

# Admin Creator/Post Management Routes

```txt
GET    /api/admin/creators/:creatorId/posts
DELETE /api/admin/creators/:creatorId/posts/:postId
```

## Purpose

These routes allow admins to select a creator, view that creator’s active posts, and delete posts when needed.

## Admin Post Actions

Admins should be able to:

* Select a creator
* View up to 25 active posts for that creator
* Delete any of that creator’s active posts

## Notes

* When an admin deletes a creator post, the post should be removed from the database.
* Any uploaded media connected to the deleted post should also be removed from storage.

---

# Admin Analytics Route

```txt
GET /api/admin/analytics
```

## Purpose

This route provides basic analytics for the MVP version of the admin dashboard.

## Possible MVP Analytics

Basic analytics may include:

* Total number of creator accounts
* Total number of active creators
* Total number of active posts
* Total number of scheduled posts
* Total number of uploaded media items
* Basic page/post view counts, if tracking is implemented

## Notes

Advanced analytics are out of scope for the MVP unless specifically requested later.

---

# Creator Routes

```txt
GET   /api/creator/dashboard
GET   /api/creator/profile
PATCH /api/creator/profile
```

## Purpose

These routes allow logged-in creators to view dashboard information and manage their profile/page details.

## Creator Dashboard Should Include

The creator dashboard should show:

* Creator profile/page information
* Active post count, such as `18/25 active posts`
* Scheduled post count, such as `4/25 scheduled posts`
* Recent active posts
* Queued/scheduled posts
* A support email link to `support@tapitude.com`

## Notes

* Creator routes should be protected.
* Creators should only be able to access and update their own information.
* Support will be handled through email, not through an in-app ticket system.

---

# Content Post Routes

```txt
GET    /api/content-posts
POST   /api/content-posts
GET    /api/content-posts/:id
PATCH  /api/content-posts/:id
DELETE /api/content-posts/:id
```

## Purpose

These routes allow creators to create, view, update, and delete their content posts.

## Notes

* These routes should be protected.
* Creators should only be able to manage their own posts.
* The `POST` and `PATCH` routes should support media uploads.
* When a post is deleted, its associated uploaded media should also be deleted from storage.

---

# Content Actions

```txt
PATCH /api/content-posts/:id/publish
PATCH /api/content-posts/:id/schedule
PATCH /api/content-posts/:id/unpublish
```

## Purpose

These routes allow creators to change the status of a post.

## Possible Post Statuses

```txt
active
scheduled
```

Optional statuses, if needed later:

```txt
disabled
deleted
```

## Notes

* A scheduled post should not appear on the public page until its scheduled publish date and time.
* When a scheduled post becomes active, the system should check the creator’s active post count.
* If the creator already has 25 active posts, the oldest active post and its associated media should be deleted before or when the new post becomes active.

---

# Media Routes

```txt
GET /uploads/:filename
```

## Purpose

For development, uploaded media can be served from a local uploads route.

## Notes

* For production, local uploads may be replaced by cloud storage URLs.
* Media should be connected to the post that uploaded it.
* When a post is permanently deleted, its associated uploaded media should also be deleted from storage.

---

# Public Consumer Routes

Consumers do not need accounts.

## Public Creator Page

```txt
GET /c/:creatorSlug
```

## Purpose

This route shows the creator’s public Tapitude page.

## Query Behavior

Find posts where:

```txt
creatorId = selected creator
status = active
```

Sort by:

```txt
publishedAt descending
```

Limit:

```txt
25
```

## Notes

* This route should show the latest 25 active posts from the selected creator.
* Scheduled posts should not appear publicly until their scheduled publish date and time.
* Deleted posts should not appear publicly.

---

# Individual Public Post Route

```txt
GET /p/:postSlug
```

## Purpose

This route shows one active public post by slug.

## Notes

* The post must belong to a valid creator.
* The post must have `status = active`.
* Scheduled, disabled, or deleted posts should not be publicly accessible.

---

# Health Check Route

```txt
GET /api/health
```

## Purpose

This route confirms that the API/server is running.

---

# Business Rules

The API should follow these business rules:

* Public creator signup is out of scope.
* Creator accounts are created manually by admins.
* Consumers do not need accounts.
* Each creator can have up to 25 active posts.
* Each creator can have up to 25 scheduled posts.
* The public creator page shows the latest 25 active posts.
* Scheduled posts are not public until their scheduled publish date and time.
* When a new post becomes active and the creator already has 25 active posts, the system deletes the oldest active post and its associated media.
* Admins can create, disable, and delete creator accounts.
* Admins can select a creator, view their active posts, and delete posts.
* Basic analytics should be included for the MVP.
* Support is handled through an email link to `support@tapitude.com`, not through an in-app ticket system.

---

# Out of Scope for MVP

The following items are out of scope for this MVP:

* Public creator signup
* Creator application or approval pages
* Public user accounts
* In-app ticket/support system
* In-app messaging between Tapitude and creators
* Shopping pages for followers
* Wristband design or purchase flow
* Advanced analytics
