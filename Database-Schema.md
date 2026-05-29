# Database Schema

MongoDB collections will likely include:

- `users`
- `creator_profiles`
- `content_posts`
- `media_assets`
- `themes`
- `audit_logs`

## MongoDB Collection Relationship Diagram

```mermaid
erDiagram
    USERS ||--o| CREATOR_PROFILES : "has profile"
    USERS ||--o{ CONTENT_POSTS : "creates"
    USERS ||--o{ THEMES : "owns"
    USERS ||--o{ AUDIT_LOGS : "performs actions"
    CONTENT_POSTS ||--o{ MEDIA_ASSETS : "has media"
    THEMES ||--o{ CONTENT_POSTS : "styles"

    USERS {
        ObjectId _id
        string name
        string email
        string passwordHash
        string role
        string status
        Date createdAt
        Date updatedAt
    }

    CREATOR_PROFILES {
        ObjectId _id
        ObjectId userId
        string displayName
        string creatorSlug
        string bio
        string profileImageUrl
        string brandName
        Date createdAt
        Date updatedAt
    }

    CONTENT_POSTS {
        ObjectId _id
        ObjectId creatorId
        ObjectId themeId
        string title
        string slug
        string body
        string buttonText
        string externalLink
        string status
        Date scheduledFor
        Date publishedAt
        Date createdAt
        Date updatedAt
    }

    MEDIA_ASSETS {
        ObjectId _id
        ObjectId creatorId
        ObjectId contentPostId
        string fileName
        string originalName
        string fileType
        string mimeType
        number sizeBytes
        string fileUrl
        string storageProvider
        Date createdAt
    }

    THEMES {
        ObjectId _id
        ObjectId creatorId
        string name
        string fontFamily
        string primaryColor
        string backgroundColor
        string buttonColor
        string layout
        Date createdAt
        Date updatedAt
    }

    AUDIT_LOGS {
        ObjectId _id
        ObjectId actorUserId
        string action
        string targetType
        ObjectId targetId
        object metadata
        Date createdAt
    }
```

This is not a strict relational ERD. It is a MongoDB collection relationship diagram that shows how documents reference each other.

## `users`

Stores account/login information.

```txt
_id
name
email
passwordHash
role
status
createdAt
updatedAt
```

Recommended roles:

```txt
admin
creator
```

Recommended account statuses:

```txt
active
disabled
```

## `creator_profiles`

Stores creator-specific profile information.

```txt
_id
userId
displayName
creatorSlug
bio
profileImageUrl
brandName
createdAt
updatedAt
```

`creatorSlug` can be used for public creator pages like:

```txt
/c/demo-creator
```

## Content Storage Direction

Tapitude stores creator posts in MongoDB and supports media uploads.

The database should store:

- Post text and metadata
- Public slugs
- Publishing status
- Schedule information
- Theme settings
- Media metadata
- File URLs or storage references

The actual uploaded file may live in a local `uploads/` folder during development or in a cloud storage provider during production.

## `content_posts`

Stores the actual posts that consumers see.

```txt
_id
creatorId
themeId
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
draft
scheduled
published
```

Optional future status:

```txt
archived
```

## `media_assets`

Stores metadata about uploaded media files.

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

## `themes`

Stores personalization settings.

```txt
_id
creatorId
name
fontFamily
primaryColor
backgroundColor
buttonColor
layout
createdAt
updatedAt
```

## `audit_logs`

Tracks important admin/system actions.

```txt
_id
actorUserId
action
targetType
targetId
metadata
createdAt
```

## Helpful Indexes

These fields will probably need indexes:

```txt
users.email
creator_profiles.userId
creator_profiles.creatorSlug
content_posts.creatorId
content_posts.slug
content_posts.status
content_posts.publishedAt
content_posts.scheduledFor
media_assets.creatorId
media_assets.contentPostId
```

The latest 10 posts query should use `creatorId`, `status`, and `publishedAt`.

Example:

```txt
creatorId = selected creator
status = published
sort by publishedAt descending
limit 10
```
