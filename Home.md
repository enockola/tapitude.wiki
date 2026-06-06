# Welcome to the tapitude wiki!
This Wiki documents the Tapitude Creator Hub MVP. It is organized so each major topic has one source of truth.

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

# Terms and Definitions
We use definitions to help reduce ambiguity and prevent misunderstanding.
* Admin
  * An admins manage creator accounts, creator posts, and basic analytics.
* Creator
  * Creators log in to manage their profile/page information, create posts, upload media, publish posts, and schedule future posts.
* Viewer (Public Consumers)
  * Viewers do not need accounts. They scan an NFC chip or open a public URL to view a creator's public Tapitude page.
* Content Hub
  * The creators public content page. Viewers with NFC chips from a content creator can view the creator's content hub.

# Tech Stack
- **Backend:** Node.js and Express.js with Typescript
- **Frontend:** EJS views, CSS,JS,HTML
- **Database:** MongoDB
- **Authentication:** Session or cookie-based dashboard login
- **Media uploads:** Media is stored on the server's own filesystem.

# Code Documentation
Code documentation can be found in the code itself through docstrings.

# Documentation Map
| Page | Use this page for |
| --- | --- |
| [Project Plan](https://github.com/enockola/tapitude/wiki/Project-Plan) | **MVP scope, out-of-scope items, priorities, and current direction** |
| [Authentication and Roles](https://github.com/enockola/tapitude/wiki/Authentication-and-Roles) | User roles, permissions, route protection, and account behavior |
| [Content Strategy](https://github.com/enockola/tapitude/wiki/Content-Strategy) | Post limits, post lifecycle, scheduling, and public display rules |
| [Media and Storage](https://github.com/enockola/tapitude/wiki/Media-and-Storage) | Upload behavior, local/cloud storage, and media deletion rules |
| [API Plan](https://github.com/enockola/tapitude/wiki/Api-Plan) | API route list and route responsibilities |
| [Database Schema](https://github.com/enockola/tapitude/wiki/Database-Schema) | MongoDB collections, fields, indexes, and schema rules |
| [Data Model Diagram](https://github.com/enockola/tapitude/wiki/Data-Model-Diagram) | Visual relationship diagram for the data model |
| [Express Views](https://github.com/enockola/tapitude/wiki/Express-Views) | EJS templates, view folders, and page responsibilities |
| [Directory Structure](https://github.com/enockola/tapitude/wiki/Directory-Structure) | Recommended project file/folder structure |
| [Deployment Plan](https://github.com/enockola/tapitude/wiki/Deployment-Plan) | Environment variables, deployment checklist, and production notes |

***

# Documentation Rules
* Avoid repeating long explanations across multiple pages. Instead, keep each page focused and link to related pages when needed.
* Keep explanations concise if possible. Do not include any AI generated documentation unless it has been thouroughly reviewed. Please ensure AI generated documentation that is added isn't wordy or redundant.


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
