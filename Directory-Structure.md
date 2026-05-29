# Directory Structure

This project structure keeps the backend organized while supporting Express, EJS views, CSS, JavaScript, MongoDB, and media uploads.

```txt
tapitude-creator-hub/
│
├── README.md
├── package.json
├── .env.example
├── .gitignore
│
├── docs/
│   ├── project-plan.md
│   ├── directory-structure.md
│   ├── api-plan.md
│   ├── database-schema.md
│   ├── content-strategy.md
│   ├── media-and-storage.md
│   ├── auth-and-roles.md
│   └── deployment-plan.md
│
├── src/
│   ├── server.js
│   ├── app.js
│   │
│   ├── config/
│   │   ├── db.js
│   │   └── env.js
│   │
│   ├── routes/
│   │   ├── auth.routes.js
│   │   ├── admin.routes.js
│   │   ├── creator.routes.js
│   │   ├── content.routes.js
│   │   └── public.routes.js
│   │
│   ├── controllers/
│   │   ├── auth.controller.js
│   │   ├── admin.controller.js
│   │   ├── creator.controller.js
│   │   └── content.controller.js
│   │
│   ├── models/
│   │   ├── user.model.js
│   │   ├── creatorProfile.model.js
│   │   ├── contentPost.model.js
│   │   ├── mediaAsset.model.js
│   │   ├── theme.model.js
│   │   └── auditLog.model.js
│   │
│   ├── services/
│   │   ├── auth.service.js
│   │   ├── user.service.js
│   │   ├── content.service.js
│   │   ├── media.service.js
│   │   └── theme.service.js
│   │
│   ├── middleware/
│   │   ├── requireAuth.js
│   │   ├── requireRole.js
│   │   ├── uploadMedia.js
│   │   ├── validateRequest.js
│   │   ├── notFound.js
│   │   └── errorHandler.js
│   │
│   ├── validators/
│   │   ├── auth.validator.js
│   │   ├── user.validator.js
│   │   ├── content.validator.js
│   │   └── media.validator.js
│   │
│   └── utils/
│       ├── createSlug.js
│       ├── generatePublicUrl.js
│       └── logger.js
│
├── views/
│   ├── errors/
│   ├── forms/
│   ├── partials/
│   ├── admin/
│   ├── creator/
│   └── public/
│
├── public/
│   ├── css/
│   │   ├── base/
│   │   │   ├── elements.css
│   │   │   └── reset.css
│   │   │
│   │   ├── components/
│   │   │   ├── buttons.css
│   │   │   ├── cards.css
│   │   │   ├── nav.css
│   │   │   ├── sidebar.css
│   │   │   └── theme-toggle.css
│   │   │
│   │   ├── layout/
│   │   │   ├── dashboard.css
│   │   │   ├── forms.css
│   │   │   ├── home.css
│   │   │   └── public-page.css
│   │   │
│   │   ├── tokens/
│   │   │   ├── colors.css
│   │   │   └── variables.css
│   │   │
│   │   ├── utilities/
│   │   │   └── utilities.css
│   │   │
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

### `src/`

Holds the backend code.

### `routes/`

Defines routes and connects them to controllers.

### `controllers/`

Handles requests and responses.

### `services/`

Contains business logic, including content and media-related logic.

### `models/`

Defines MongoDB/Mongoose models.

### `middleware/`

Handles repeated request logic such as authentication, role checks, validation, media uploads, and errors.

### `views/`

Holds EJS templates rendered by Express.

### `public/`

Holds static browser-facing files like CSS, client-side JavaScript, images, and icons.

### `uploads/`

Holds uploaded media files during local development.

Uploaded files should not be committed to GitHub. The folder can be tracked with `.gitkeep`, but actual uploaded media should be ignored.

Recommended `.gitignore` section:

```txt
uploads/*
!uploads/.gitkeep
```

## CSS Layer Plan

Since the project may use advanced CSS features like cascade layers, `main.css` can control the layer order.

Example:

```css
@layer reset, tokens, base, layout, components, utilities;

@import url("./base/reset.css") layer(reset);
@import url("./tokens/colors.css") layer(tokens);
@import url("./tokens/variables.css") layer(tokens);
@import url("./base/elements.css") layer(base);
@import url("./layout/home.css") layer(layout);
@import url("./layout/dashboard.css") layer(layout);
@import url("./layout/forms.css") layer(layout);
@import url("./layout/public-page.css") layer(layout);
@import url("./components/cards.css") layer(components);
@import url("./components/nav.css") layer(components);
@import url("./components/theme-toggle.css") layer(components);
@import url("./utilities/utilities.css") layer(utilities);
```

## Why This Structure Works

This structure is simple enough for the MVP but still organized enough for the project to grow.

It separates:

- Backend logic in `src/`
- EJS templates in `views/`
- Static assets in `public/`
- Uploaded development media in `uploads/`
- Planning documentation in `docs/`
