LexiVault — Academic & Economics Knowledge Workspace
====================================================

1. Hosting & Browser Three-Dot Install:
   - Upload all 6 files (`index.html`, `styles.css`, `app.js`, `manifest.json`, `sw.js`, `icon.svg`) to your hosting / GitHub Pages / server.
   - Because `manifest.json` + `sw.js` + `icon.svg` are configured with `display: standalone`, Chrome/Edge's three-dot menu (⋮) will automatically show "Install LexiVault" and use the custom favicon/app icon in tabs and shortcuts.

2. Custom ID & Password + Automatic 7-Day Inactivity Logout:
   - Users create their own Full Name, User ID, and Password directly on the login screen via the "Create Account" tab.
   - Specific login validation messages ("User not found" / "Incorrect password") guide the user on login errors.
   - Sessions remain active continuously while the user uses the workspace and automatically log out only after 7 days of inactivity.
