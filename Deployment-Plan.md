# Deployment Plan (TBD)

## Purpose of This Page

This page outlines the deployment considerations for the Tapitude Creator Hub MVP.

## Deployment Goals

The deployed MVP should support:

- Admin login
- Creator login
- Creator account management
- Creator post management
- Media uploads
- Public creator pages
- Basic analytics
- Environment-based configuration
- Safe handling of secrets

## Environment Variables

Recommended environment variables:

```env
NODE_ENV=production
PORT=3000
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=replace_with_secure_secret
USE_MOCK_DATA=false
UPLOAD_STORAGE=local
PUBLIC_BASE_URL=https://your-production-domain.com
SUPPORT_EMAIL=support@tapitude.com
```

Future cloud storage variables may include:

```env
CLOUD_STORAGE_PROVIDER=cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

or another sponsor-approved provider.

## Database

MongoDB should be used for production data.

Before deployment, confirm:

- MongoDB connection string is stored as an environment variable.
- Database credentials are not committed to GitHub.
- Required indexes are created.
- Mock mode is disabled in production.

## Media Storage

For early deployment, local uploads may work for testing, but local storage is not ideal for long-term production.

Production should eventually use cloud or sponsor-approved storage so uploaded media is not lost during server restarts or redeployments.

See [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage).

## Scheduled Publishing

Scheduled posts require a process that checks for due posts and publishes them.

Possible MVP approaches:

- Run a scheduled job inside the Node app.
- Use a hosting-provider cron job to call a protected endpoint.
- Use a database query on page load as a temporary MVP fallback, if time is limited.

The scheduled publishing process must enforce the 25 active post limit and delete the oldest active post/media when needed.

## Production Checklist

Before production deployment:

- Set `NODE_ENV=production`.
- Set a secure `SESSION_SECRET`.
- Set `USE_MOCK_DATA=false`.
- Set `MONGODB_URI`.
- Confirm admin account creation process.
- Confirm file upload size limits.
- Confirm allowed file types.
- Confirm media deletion behavior.
- Confirm public creator URLs work.
- Confirm disabled creator accounts cannot log in.
- Confirm public pages only show active posts.
- Confirm scheduled posts do not appear early.
- Confirm oldest post/media deletion works when the 26th active post is published.

## Related Documentation

- [Project Plan](https://github.com/enockola/tapitude/wiki/Project-Plan)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
