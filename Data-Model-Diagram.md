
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