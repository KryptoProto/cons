# cons

The site at cons.alyxyeen.com.

- `index.html`: the public page. The con, schedule and text come from the con prep server, and the prices from photos.alyxyeen.com.
- `prep.html`: the sign-in for the private page at `/prep`. It holds nothing private.
- `version.json`: the version stamp, `YYYY-MM-DD.N`. "Check for updates" in the site menu compares it with the stamp in each page.

After any change to code or design, raise the stamp in `version.json` and in the `site-version` tag of both pages, then run `./check-version.sh`. The private page has its own stamp.
