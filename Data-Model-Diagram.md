# Data Model Diagram

## Purpose of This Page

This page provides a visual overview of the recommended MongoDB collection relationships for the Tapitude Creator Hub MVP.

This is not a strict relational ERD. It is a MongoDB collection relationship diagram that shows how documents reference each other.

```mermaid
erDiagram
    USERS ||--o| CREATOR_PROFILES : "has profile"
    USERS ||--o{ CONTENT_POSTS : "creator owns"
    CONTENT_POSTS ||--o| MEDIA_ASSETS : "has media"
    USERS ||--o{ ANALYTICS_EVENTS : "receives events"
    CONTENT_POSTS ||--o{ ANALYTICS_EVENTS : "receives events"
    USERS ||--o{ AUDIT_LOGS : "performs actions"

    USERS {
        ObjectId _id
        string name
        string email
        string passwordHash
        string role
        string status
        ObjectId createdByAdminId
        Date lastLoginAt
        Date createdAt
        Date updatedAt
    }

    CREATOR_PROFILES {
        ObjectId _id
        ObjectId userId
        string displayName
        string creatorSlug
        string brandName
        string bio
        string profileImageUrl
        string supportEmail
        string publicPageStatus
        object themeSettings
        Date createdAt
        Date updatedAt
    }

    CONTENT_POSTS {
        ObjectId _id
        ObjectId creatorId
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
        string storageKey
        Date createdAt
    }

    ANALYTICS_EVENTS {
        ObjectId _id
        ObjectId creatorId
        ObjectId contentPostId
        string eventType
        string route
        string referrer
        string userAgent
        string ipHash
        Date createdAt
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

## Notes

- `users` stores both admin and creator accounts.
- `creator_profiles` stores public creator page information.
- `content_posts` stores active and scheduled posts.
- `media_assets` stores metadata for uploaded files.
- `analytics_events` supports basic MVP analytics if implemented.
- `audit_logs` records important admin and system actions.

## Related Documentation

- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
