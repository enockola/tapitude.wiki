# Welcome to the tapitude wiki!
We can include siteplan stuff, frontend designs, backend systems, etc.

# Site map
```mermaid
graph TD
    Log_in --> Content_creator_dashboard
    Content_creator_dashboard --> Upload_Content
    Content_creator_dashboard --> View_Edit_existing_content_Analytics_follower_interaction
    Content_creator_dashboard --> Settings_Customization
    View_Edit_existing_content_Analytics_follower_interaction
    Content_hub
    Content_hub
    Admin_dashboard_view_all_accounts
    Admin_dashboard_view_all_accounts --> Provision_ADD_account
    Admin_dashboard_view_all_accounts --> Edit_delete_Account
	Edit_delete_Account
	Edit_delete_Account
	Provision_ADD_account
	

```

# Tapitude Creator Hub Wiki

This Wiki documents the Tapitude Creator Hub MVP. It is organized so each major topic has one source of truth and can be updated without rewriting every page.

## Code Documentation
Code documentation can be found in the code itself through docstrings.

## MVP Summary

Tapitude Creator Hub allows approved creators to manage posts that appear on a public Tapitude page connected to an NFC chip.

The current MVP focuses on:

- Admin-created creator accounts
- Creator login and dashboard pages
- Creator content posts with media uploads
- Scheduled posts
- Public creator pages
- Basic admin analytics
- MongoDB-backed data storage
- Clear documentation for future developers

## Current Sponsor Direction

- Public creator signup is out of scope.
- Admins manually create, disable, and delete creator accounts.
- Public consumers do not need accounts.
- A public creator page shows the latest **25 active posts**.
- A creator can have up to **25 scheduled posts** queued for future publishing.
- When a 26th active post is published, the oldest active post and its related media are permanently deleted.
- Support is handled through email at `support@tapitude.com`.

## Documentation Map

| Page | Use this page for |
| --- | --- |
| [Project Plan](https://github.com/enockola/tapitude/wiki/Project-Plan) | MVP scope, out-of-scope items, priorities, and current direction |
| [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles) | User roles, permissions, route protection, and account behavior |
| [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy) | Post limits, post lifecycle, scheduling, and public display rules |
| [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage) | Upload behavior, local/cloud storage, and media deletion rules |
| [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan) | API route list and route responsibilities |
| [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema) | MongoDB collections, fields, indexes, and schema rules |
| [Data Model Diagram](https://github.com/enockola/tapitude/wiki/Data-Model-Diagram) | Visual relationship diagram for the data model |
| [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views) | EJS templates, view folders, and page responsibilities |
| [Directory Structure](https://github.com/enockola/tapitude/wiki/Directory-Structure) | Recommended project file/folder structure |
| [Deployment Plan](https://github.com/enockola/tapitude/wiki/Deployment-Plan) | Environment variables, deployment checklist, and production notes |

## How to Update This Wiki

When sponsors give new direction, update the page that owns that topic first.

| New direction about... | Update this page first |
| --- | --- |
| MVP scope, priorities, or out-of-scope items | [Project Plan](https://github.com/enockola/tapitude/wiki/Project-Plan) |
| User permissions or login behavior | [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles) |
| Post limits, scheduling, or public content rules | [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy) |
| Media upload, file types, storage, or deletion | [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage) |
| API routes or request behavior | [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan) |
| Collections, fields, indexes, or relationships | [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema) |
| Page layout or EJS screens | [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views) |
| Project folders or file placement | [Directory Structure](https://github.com/enockola/tapitude/wiki/Directory-Structure) |
| Hosting, environment variables, or production setup | [Deployment Plan](https://github.com/enockola/tapitude/wiki/Deployment-Plan) |

## Documentation Rule

Avoid repeating long explanations across multiple pages. Instead, keep each page focused and link to related pages when needed.
