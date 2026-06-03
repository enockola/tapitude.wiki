# Directory Structure

## Purpose of This Page

This page defines the recommended project structure for the Tapitude Creator Hub MVP.

The structure should stay simple enough for the current team to maintain while still separating routes, controllers, services, models, views, and static assets.

## Recommended Structure

```txt
tapitude-creator-hub/
├── README.md
├── package.json
├── package-lock.json
├── .env.example
├── .gitignore
│
├── src/
│   ├── app.js
│   ├── server.js
│   │
│   ├── config/
│   │   ├── db.js
│   │   └── env.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── admin.routes.js
│   │   ├── creator.routes.js
│   │   ├── content-post.routes.js
│   │   ├── public.routes.js
│   │   ├── media.routes.js
│   │   └── health.routes.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── admin.controller.js
│   │   ├── creator.controller.js
│   │   ├── content-post.controller.js
│   │   ├── public.controller.js
│   │   ├── media.controller.js
│   │   └── health.controller.js
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── user.service.js
│   │   ├── creator-profile.service.js
│   │   ├── content-post.service.js
│   │   ├── media.service.js
│   │   ├── analytics.service.js
│   │   └── audit-log.service.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── CreatorProfile.js
│   │   ├── ContentPost.js
│   │   ├── MediaAsset.js
│   │   ├── AnalyticsEvent.js
│   │   └── AuditLog.js
│   │
│   ├── middleware/
│   │   ├── requireAuth.js
│   │   ├── requireRole.js
│   │   ├── requireOwnership.js
│   │   ├── upload.js
│   │   ├── validateRequest.js
│   │   └── errorHandler.js
│   │
│   └── utils/
│       ├── createSlug.js
│       ├── asyncHandler.js
│       ├── deleteFile.js
│       └── logger.js
│
├── views/
│   ├── layouts/
│   ├── partials/
│   ├── auth/
│   ├── admin/
│   ├── creator/
│   ├── public/
│   └── errors/
│
├── public/
│   ├── css/
│   │   ├── base/
│   │   ├── components/
│   │   ├── layout/
│   │   ├── tokens/
│   │   ├── utilities/
│   │   └── main.css
│   │
│   ├── js/
│   │   ├── auth.js
│   │   ├── admin-dashboard.js
│   │   ├── creator-dashboard.js
│   │   └── content-editor.js
│   │
│   └── assets/
│       ├── images/
│       └── icons/
│
├── uploads/
│   └── .gitkeep
│
└── tests/
```

## Folder Responsibilities

| Folder | Responsibility |
| --- | --- |
| `docs/` | Wiki/project documentation |
| `src/` | Backend application code |
| `src/config/` | Database and environment configuration |
| `src/routes/` | Route definitions |
| `src/controllers/` | Request/response handling |
| `src/services/` | Business logic, including post limits and media deletion |
| `src/models/` | MongoDB/Mongoose models |
| `src/middleware/` | Auth, role checks, validation, uploads, and error handling |
| `src/utils/` | Small reusable helper functions |
| `views/` | EJS templates rendered by Express |
| `public/` | Static CSS, JavaScript, images, and icons |
| `uploads/` | Local development media uploads |
| `tests/` | Future automated tests |

## Important Structure Notes

- Post limit logic should live in a service, not only in the controller.
- Media deletion logic should live in a media service or utility so it can be reused by creator delete, admin delete, and automatic 26th-post cleanup.
- Creator ownership checks should be handled by middleware or service logic.
- Uploaded files should not be committed to GitHub.

## Uploads and GitHub

Recommended `.gitignore` section:

```txt
uploads/*
!uploads/.gitkeep
```

## CSS Layer Plan

If the project uses cascade layers, `public/css/main.css` can control the layer order.

```css
@layer reset, tokens, base, layout, components, utilities;

@import url("./base/reset.css") layer(reset);
@import url("./tokens/colors.css") layer(tokens);
@import url("./tokens/variables.css") layer(tokens);
@import url("./base/elements.css") layer(base);
@import url("./layout/dashboard.css") layer(layout);
@import url("./layout/forms.css") layer(layout);
@import url("./layout/public-page.css") layer(layout);
@import url("./components/buttons.css") layer(components);
@import url("./components/cards.css") layer(components);
@import url("./components/nav.css") layer(components);
@import url("./utilities/utilities.css") layer(utilities);
```

## Related Documentation

- [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views)
- [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan)
- [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage)
- [Deployment Plan](https://github.com/enockola/tapitude/wiki/Deployment-Plan)
