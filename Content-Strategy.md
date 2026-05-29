# Content Strategy

## Main Clarification

Tapitude supports creator content posts with media uploads.

Creators can create posts that include:

- Title
- Body/description text
- Uploaded media
- Button/link text
- External link
- Theme/layout settings
- Publishing status
- Scheduled publish time

Consumers can view the latest 10 published posts from a creator.

## What Tapitude Stores

Tapitude stores structured content in MongoDB, such as:

```txt
title
body
buttonText
externalLink
theme settings
layout settings
status
scheduledFor
publishedAt
slug
creatorId
media metadata
```

Tapitude also stores media metadata, such as:

```txt
fileName
originalName
fileType
mimeType
sizeBytes
fileUrl
storageProvider
contentPostId
creatorId
```

## Uploaded Media

Creators can upload media for their posts.

Possible MVP upload types:

```txt
images
videos
documents
```

The team should confirm exact upload limits with the sponsors.

Examples of limits to decide:

```txt
maximum file size
allowed file types
number of files per post
image/video/document support
whether PDFs are allowed
whether videos are allowed in MVP
```

## Public Creator Content History

Consumers should be able to view a creator's latest 10 published posts.

Recommended public creator URL:

```txt
/c/:creatorSlug
```

The public page should show:

- Creator name/brand
- Latest 10 published posts
- Media preview when available
- Post title
- Short description/body preview
- Link to view an individual post

## Individual Public Post

Recommended individual post URL:

```txt
/p/:postSlug
```

The individual post page should show:

- Post title
- Full body text
- Uploaded media
- Button/link if provided
- Creator branding/theme

## Example Flow

1. Admin creates a creator account.
2. Creator logs into Tapitude.
3. Creator creates a post.
4. Creator enters a title, body text, and optional button/link.
5. Creator uploads media if needed.
6. Creator chooses a theme or colors.
7. Creator publishes the post or schedules it for later.
8. Tapitude stores the post in MongoDB.
9. Tapitude stores media metadata in MongoDB.
10. The uploaded media is stored in the selected storage location.
11. The NFC chip points to the creator's public page.
12. Consumer scans the NFC chip.
13. Consumer sees the creator's latest 10 published posts.

## Recommended MVP Content Fields

```txt
title
body
buttonText
externalLink
themeId
status
scheduledFor
publishedAt
slug
creatorId
```

## Recommended Media Fields

```txt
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

## Important Design Decision

Use the phrase "create content posts" instead of only "create content pages."

This better matches the updated sponsor direction because creators will create multiple posts, and consumers can see a history of the latest 10 posts.
