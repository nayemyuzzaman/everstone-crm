# Everstone CRM — short link

**https://nayemyuzzaman.github.io/everstone-crm**

This repo holds only one page (`index.html`). It opens the Everstone Ledger web app (Google Apps Script)
inside the page, so people can use the short GitHub address above instead of the long Google link.

- No code of the app and no data are here. The app's code is in the private repo `everstone-ledger`;
  the data is in Google Drive.
- Login is still inside the app (username + password, and a login code if turned on).
- If the app's link ever changes (a new deployment), edit `APP_URL` in `index.html` and commit. Normally it never changes,
  because updates use "Manage deployments → Edit → New version", which keeps the same link.
- The page asks search engines not to list it (`noindex`). Remove that line if you want it to appear in Google search.
