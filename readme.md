Files included:
- index.html: static page shell
- styles.css: styling
- app.js: survey rendering, validation, drag ranking, and Supabase submission
- supabase_schema.sql: tables, indexes, RLS, and insert policies

Before deploying:
1. Replace YOUR_PROJECT_REF in index.html and app.js.
2. Replace YOUR_PUBLISHABLE_OR_ANON_KEY in app.js.
3. Run supabase_schema.sql in the Supabase SQL editor.
4. Upload index.html, styles.css, app.js, and koachlogo.png together.
5. If hosting from Supabase Storage, ensure relative paths stay together in the same folder.

Important:
- Never put your service-role key in app.js.
- The current CSP only allows your own files plus your Supabase project domain.
