# Authentication and Roles

## Purpose of This Page

This page defines user roles, permissions, and access rules for the Tapitude Creator Hub MVP.

## Roles

The MVP should start with two authenticated roles:

```txt
admin
creator
```

Public consumers are not authenticated users.

## Admin Role

Admins manage creator accounts, creator content, and basic analytics.

Admins can:

- Log in to the admin dashboard
- Create creator accounts manually
- View creator accounts
- Update creator account information
- Disable creator accounts
- Delete creator accounts
- Select a creator and view that creator's active posts
- Delete creator posts
- View basic MVP analytics

## Creator Role

Creators manage their own profile/page and content posts.

Creators can:

- Log in to the creator dashboard
- View and update their own profile/page information
- Create posts
- Upload media for their own posts
- Edit their own posts
- Publish posts
- Schedule posts
- View active and scheduled post counts
- Access the support email link

Creators should not be able to access other creators' accounts, posts, media, or analytics.

## Public Consumer Access

Public consumers do not need accounts.

Public consumers can:

- Open a creator's public page at `/c/:creatorSlug`
- View up to 25 active posts from that creator
- Open an individual active post at `/p/:postSlug`

Public consumers cannot create, edit, delete, or schedule content.

## Account Statuses

Recommended MVP account statuses:

```txt
active
disabled
```

### Active Account

An active creator can log in and manage their content.

### Disabled Account

A disabled creator should not be able to log in. For the MVP, the safest recommendation is that disabled creator public pages should also be hidden or unavailable unless the sponsors request a different behavior.

### Deleted Account

A deleted account should be permanently removed by an admin. If a creator account is deleted, the system should also remove that creator's profile, posts, and associated media unless the sponsors request a retention policy later.

## Authentication Recommendation

For this MVP, session or cookie-based authentication is a good fit because the dashboard is server-rendered with EJS.

The app should include:

- Password hashing
- Login route
- Logout route
- Current-user route
- Protected dashboard routes
- Role-based middleware
- Environment variables for secrets
- Ownership checks so creators can only manage their own content

## Related Documentation

- [Project Plan](https://github.com/enockola/tapitude/wiki/Project-Plan)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema)
