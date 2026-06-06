# Media and Storage (TBD)

## Purpose of This Page

This page defines how Tapitude handles media uploads, development storage, production storage, and media deletion.

## Current Direction

Creators can upload media for content posts. Uploaded media appears with the post on the public creator page and individual public post page.

## MVP Upload Recommendation

For the MVP, keep uploads simple:

- Allow one media file per post at first.
- Start with images if time is limited.
- Add videos or documents only if the team has time and sponsors confirm the requirement.
- Store uploaded files locally during development.
- Store media metadata in MongoDB.
- Plan for cloud storage in production.

## Development Storage

For local development, uploaded files can be stored in:

```txt
uploads/
```

The app can serve uploaded files through a route such as:

```txt
GET /uploads/:filename
```

## GitHub Rule

Uploaded user files should not be committed to GitHub.

Recommended `.gitignore` setup:

```txt
uploads/*
!uploads/.gitkeep
```

This keeps the folder in the repo while ignoring actual uploaded files.

## Production Storage

For production, local file storage should be replaced with a dedicated storage provider.

Possible options:

- Cloudinary
- AWS S3
- Google Cloud Storage
- Azure Blob Storage
- Sponsor-approved storage provider

The database should store the storage URL or storage key, not the raw media file.

## Media Metadata

MongoDB should store metadata about uploaded media.

Recommended fields:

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

## Media Deletion Rule

When a post is permanently deleted, its associated uploaded media should also be deleted from storage.

This applies when:

- A creator deletes one of their posts
- An admin deletes a creator's post
- The system deletes the oldest active post when a 26th active post is published
- A creator account is permanently deleted and its posts are removed

Recommended deletion behavior:

1. Find the media asset connected to the post.
2. Delete the physical file from local or cloud storage.
3. Delete the media metadata record from MongoDB.
4. Delete the content post record from MongoDB.
5. Optionally record the action in an audit log.

## Upload Rules to Confirm

The team should confirm these details with the sponsors before final implementation:

- Allowed file types
- Maximum file size
- Whether videos are required for MVP
- Whether PDFs/documents are required for MVP
- Whether one post can have multiple files
- Whether media should be reviewed by admins before becoming public

## Public Display

Uploaded media should appear in:

```txt
GET /c/:creatorSlug
GET /p/:postSlug
```

The creator page should show the latest 25 active posts, including media previews when available.

The individual post page should show the full post and uploaded media.

## Related Documentation

- [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [Deployment Plan](https://github.com/enockola/tapitude/wiki/Deployment-Plan)
