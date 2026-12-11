TRAVIFLY WEBSITE UPDATE — INSTALLATION NOTES

Files included:
- index.html: updated public homepage and booking/service navigation.
- admin.html: expanded administrator dashboard and website settings.
- travifly-content-setup.sql: database additions and starter destinations, hotels and holiday packages.

INSTALL ORDER
1. In Supabase, open SQL Editor, create a new query, paste the complete contents of travifly-content-setup.sql, and run it ONCE. This adds the extra content fields and inserts starter content without deleting existing records.
2. In the GitHub repository root, replace only index.html and admin.html with the supplied files. Keep all other files and folders.
3. Vercel should deploy automatically after the GitHub upload. Refresh the public website and admin page after deployment.

IMPORTANT
- Do not delete your Supabase project, tables, admin user, or other repository files.
- The hotel and holiday package starter records use quote-on-request pricing. No rates or availability have been invented.
- Flight and hotel availability is not live supplier inventory. The website sends enquiries; a booking is confirmed only after supplier availability and final price are checked.
- Currency and language preferences are configurable. Live currency conversion and complete automatic translation are not included in this update.
