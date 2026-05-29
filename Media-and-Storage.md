# Media and Storage

## Updated Direction

Tapitude now supports media uploads.

Creators can upload media for their content posts, and consumers can view uploaded media when they see the creator's public content.

## Development Storage

For local development, uploaded files can be stored in:

```txt
uploads/
```

The app can serve these files through a route like:

```txt
/uploads/:filename
```

This is simple and works well for early development.

## GitHub Rule

Do not commit uploaded user files to GitHub.

Recommended `.gitignore` setup:

```txt
uploads/*
!uploads/.gitkeep
```

This keeps the folder in the repo while ignoring actual uploaded files.

## Production Storage

For production, local server uploads may not be the best long-term choice.

The team should consider a dedicated media storage provider such as:

- Cloudinary
- AWS S3
- Google Cloud Storage
- Azure Blob Storage
- Sponsor-approved storage provider

## What MongoDB Should Store

MongoDB should store metadata about the uploaded file, not just the raw file itself.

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
createdAt
```

## Upload Rules to Confirm

The team should confirm these with the sponsors:

```txt
What file types are allowed?
What is the maximum file size?
Can creators upload videos?
Can creators upload PDFs/documents?
How many files can one post have?
Should media be reviewed by admins?
Should old media be deleted when a post is deleted?
```

## MVP Recommendation

For the MVP, keep uploads simple:

- Allow one media file per post
- Start with images first if time is limited
- Add videos/documents only if needed
- Store locally during development
- Store metadata in MongoDB
- Plan cloud storage for production

## Public Display

Uploaded media should appear in:

```txt
/c/:creatorSlug
/p/:postSlug
```

The creator page should show the latest 10 published posts, including media previews when available.

The individual post page should show the full post and uploaded media.
