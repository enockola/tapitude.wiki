# Project Plan

## Purpose of This Page

This page defines the current Tapitude Creator Hub MVP scope, priorities, and boundaries. Update this page first when sponsors change the overall project direction.

## Project Summary

Tapitude Creator Hub is a dashboard where approved content creators can manage posts that appear on public Tapitude pages. Public consumers access those pages through URLs connected to Tapitude NFC chips.

The NFC chip implementation itself is not the main focus of this MVP. The current focus is building the creator/admin platform that manages content and prepares the public page experience.

## Current MVP Scope

The MVP includes:

- Admin login
- Admin-created creator accounts
- Creator login
- Creator dashboard
- Creator profile/page management
- Content post creation and editing
- Media uploads for posts
- Scheduled posts
- Public creator page showing the latest 25 active posts
- Individual public post pages
- Basic admin analytics
- MongoDB database structure
- Local development media storage
- Production storage planning
- Technical documentation for future developers

## Current Sponsor Direction

- Tapitude will work directly with creators by invitation.
- Creators will not create their own accounts through a public signup form.
- Admins will manually create creator accounts.
- Admins need to create, disable, and delete creator accounts.
- Admins need to select a creator, view the creator's active posts, and delete posts when needed.
- The public creator page should show the latest 25 active posts.
- Creators may have up to 25 scheduled posts queued for future publishing.
- When a 26th active post is published, the oldest active post and its related media should be permanently deleted.
- Support should be handled through email at `support@tapitude.com`.

## User Groups

### Admins

Admins manage creator accounts, creator posts, and basic analytics.

### Creators

Creators log in to manage their profile/page information, create posts, upload media, publish posts, and schedule future posts.

### Public Consumers

Public consumers do not need accounts. They scan an NFC chip or open a public URL to view a creator's public Tapitude page.

## Recommended Stack

- **Backend:** Node.js and Express.js
- **Frontend:** EJS views, CSS, and client-side JavaScript
- **Database:** MongoDB
- **API style:** REST-style endpoints
- **Authentication:** Session or cookie-based dashboard login
- **Media uploads:** Local uploads for development; cloud storage recommended for production

## Out of Scope for MVP

The following items are not part of the current MVP:

- Public creator signup
- Creator application or approval pages
- Public user accounts
- In-app ticket/support system
- In-app messaging between Tapitude and creators
- Shopping pages for followers
- Wristband design or purchase flow
- Full ecommerce flow
- Advanced analytics dashboards
- Full Swagger/OpenAPI documentation
- Advanced media processing/transcoding

## MVP Build Priorities

1. Finalize data model and post lifecycle rules.
2. Build authentication and role protection.
3. Build admin creator-account management.
4. Build creator dashboard and profile editing.
5. Build content post CRUD with media upload support.
6. Add publish/schedule logic and post limit enforcement.
7. Build public creator page and individual public post pages.
8. Add basic admin analytics.
9. Prepare deployment and storage plan.

## Related Documentation

- [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Database Schema](database-schema.md)
