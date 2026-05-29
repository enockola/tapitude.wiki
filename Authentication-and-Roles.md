# Authentication and Roles

## User Roles

The project should start with two roles:

```txt
admin
creator
```

## Admin

Admins can manage the system.

Possible permissions:

- Create creator accounts
- View creator accounts
- Edit creator account status
- View creator content for support/moderation
- Review uploaded media if needed
- Disable inappropriate or broken content if needed

## Creator

Creators can manage their own content.

Possible permissions:

- View their dashboard
- Create content posts
- Edit their own content posts
- Upload media for their own posts
- Schedule posts
- Publish posts
- Customize content page themes

## Consumer

Consumers do not need accounts.

They can view public creator content through URLs connected to NFC chips.

Recommended public routes:

```txt
/c/:creatorSlug
/p/:postSlug
```

The creator route should show the latest 10 published posts from that creator.

## Auth Recommendation

For this dashboard project, cookie/session-based authentication is a good simple option.

The app should include:

- Password hashing
- Login route
- Logout route
- Protected dashboard routes
- Role-based middleware
- Secure environment variables
- Media upload restrictions so creators can only manage their own files/posts
