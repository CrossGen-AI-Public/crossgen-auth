# crossgen-auth

The sign-in and approve screen for the CrossGen MCP server.

Supabase Auth runs the OAuth 2.1 server (project `wvoowrkvphepprautpsi`). Supabase does not host the consent screen, so this static page does. When an app such as Claude connects to the CrossGen MCP, Supabase sends the user to `consent.html?authorization_id=...`. The user signs in by email link, sees which app is asking and where it will redirect, then approves or denies.

- Holds only the Supabase publishable key, which is public by design. No secrets.
- Served by GitHub Pages from the `main` branch root.
- Supabase settings: Site URL `https://crossgen-ai-public.github.io/crossgen-auth`, Authorization Path `/consent.html`.
- `index.html` is where an invite email lands (the Site URL). It keeps the invite's sign-in in the browser, so `consent.html` finds it and asks for no second email. Supabase's built-in mailer sends only 2 emails an hour, so a second email is often refused.
