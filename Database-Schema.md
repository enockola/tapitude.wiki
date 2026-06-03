# Database Schema

## Purpose of This Page

This page defines the recommended MongoDB collections, fields, indexes, and data rules for the Tapitude Creator Hub MVP.

## Recommended Collections

MongoDB collections should include:

```txt
users
creator_profiles
content_posts
media_assets
analytics_events
audit_logs
```

## Collection Responsibility Summary

| Collection | Responsibility |
| --- | --- |
| `users` | Admin and creator login accounts |
| `creator_profiles` | Public creator page/profile information and theme settings |
| `content_posts` | Creator posts shown or scheduled for public display |
| `media_assets` | Metadata for uploaded media connected to posts |
| `analytics_events` | Basic page/post view and click tracking, if implemented |
| `audit_logs` | Important admin/system actions |

## `users`

Stores authentication and account information.

```txt
_id
name
email
passwordHash
role
status
createdByAdminId
lastLoginAt
createdAt
updatedAt
```

Recommended roles:

```txt
admin
creator
```

Recommended statuses:

```txt
active
disabled
```

Notes:

- Public creator signup is out of scope.
- Creator accounts are created manually by admins.
- Disabled creators should not be able to log in.

## `creator_profiles`

Stores creator-specific public page information.

```txt
_id
userId
displayName
creatorSlug
brandName
bio
profileImageUrl
supportEmail
publicPageStatus
themeSettings
createdAt
updatedAt
```

Recommended `publicPageStatus` values:

```txt
active
disabled
```

Recommended `themeSettings` fields:

```txt
fontFamily
primaryColor
backgroundColor
buttonColor
layout
```

Notes:

- `userId` references the creator's record in `users`.
- `creatorSlug` is used for public creator pages like `/c/demo-creator`.
- Theme settings can be embedded in `creator_profiles` for the MVP to keep the schema simpler.

## `content_posts`

Stores posts created by creators.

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

Recommended MVP status values:

```txt
active
scheduled
```

Optional future status values:

```txt
draft
disabled
```

Notes:

- `creatorId` references the creator's user account in `users`.
- Active posts appear publicly.
- Scheduled posts do not appear publicly until their scheduled date/time.
- The public creator page should query active posts only.

## `media_assets`

Stores metadata for uploaded files.

```txt
_id
creatorId
contentPostId
fileName
originalName
fileType
mimeType
sizeBytes
fileUrl
storageProvider
storageKey
createdAt
```

Recommended `fileType` values:

```txt
image
video
document
other
```

Recommended `storageProvider` values:

```txt
local
cloudinary
s3
gcs
azure
other
```

Notes:

- For the MVP, one media asset per post is recommended.
- If a post is permanently deleted, its media asset and physical file should also be deleted.

## `analytics_events`

Stores basic analytics events if tracking is implemented.

```txt
_id
creatorId
contentPostId
eventType
route
referrer
userAgent
ipHash
createdAt
```

Recommended `eventType` values:

```txt
creator_page_view
post_view
link_click
```

Notes:

- Basic analytics are part of the MVP request.
- Avoid storing unnecessary personal data.
- If IP addresses are needed for basic counting, store a hash rather than a raw IP address.

## `audit_logs`

Tracks important admin and system actions.

```txt
_id
actorUserId
action
targetType
targetId
metadata
createdAt
```

Example actions:

```txt
creator_account_created
creator_account_disabled
creator_account_deleted
post_deleted_by_admin
oldest_post_auto_deleted
scheduled_post_published
```

## Main Data Rules

### Active Post Limit

Each creator can have up to 25 active posts.

When a creator publishes a 26th active post, the system should permanently delete the oldest active post and its associated media.

### Scheduled Post Limit

Each creator can have up to 25 scheduled posts.

If a creator already has 25 scheduled posts, the system should reject any additional scheduled post request until one of the scheduled posts is published or deleted.

### Public Query Rule

The public creator page should use this query behavior:

```txt
creatorId = selected creator
status = active
sort by publishedAt descending
limit 25
```

### Media Deletion Rule

When a post is permanently deleted, the system should also delete:

- The `content_posts` record
- The connected `media_assets` record
- The actual uploaded file from local or cloud storage

## Helpful Indexes

Recommended indexes:

```txt
users.email unique
users.role
users.status
creator_profiles.userId unique
creator_profiles.creatorSlug unique
content_posts.creatorId
content_posts.slug unique
content_posts.status
content_posts.scheduledFor
content_posts.publishedAt
content_posts.creatorId + status + publishedAt
media_assets.contentPostId
media_assets.creatorId
analytics_events.creatorId
analytics_events.contentPostId
analytics_events.eventType
analytics_events.createdAt
audit_logs.actorUserId
audit_logs.targetType + targetId
```

## Related Documentation

- [Data Model Diagram](https://github.com/enockola/tapitude/wiki/Data-Model-Diagram)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
