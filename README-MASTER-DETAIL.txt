TRAVIFLY — MASTER–DETAIL / NO-RELOAD WEBSITE UPDATE

What this update changes
- The top navigation is the master selector.
- The selected page appears in the main detail area with a smooth left/right slide transition.
- Moving between Home, Destinations, Packages, Flights, Hotels, Tours, Transfers, About and Contact uses browser history without a full page reload.
- Browser Back and Forward are supported.
- Travelpayouts widgets are loaded when their section is first opened.
- Existing Supabase forms, public content loading, admin files and database settings are left unchanged.

UPLOAD INSTRUCTIONS
1. Download and unzip this package.
2. In the same GitHub repository used by the live Travifly website, upload and replace ONLY these nine public files:
   index.html, destinations.html, packages.html, flights.html, hotels.html,
   tours.html, transfers.html, about.html, contact.html
3. Do NOT delete or replace admin.html, the other travifly-admin-*.html files,
   README files, Supabase settings, or database tables.
4. Commit the changes. Vercel should then redeploy the site.
5. Test the menu on the live website: choose Flights, then Hotels, then Destinations.
   The displayed content should slide in without a browser reload. Test browser Back too.

IMPORTANT
- This package does not change or deploy your GitHub/Vercel project by itself.
- Flight/hotel availability and prices are not invented. Existing direct enquiry and
  partner booking flows remain as they were.
- Keep your existing admin files and Supabase project intact.
