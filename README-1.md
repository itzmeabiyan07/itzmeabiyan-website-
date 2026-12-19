# itzmeabiyan website

One file, `index.html`. No build step.

## Edit the site
1. Open the site and tap **Admin** in the footer.
2. Create a password, then edit the Site, Banners, Apps and Products tabs.
3. Open **Publish**, tap **Download updated website**, and replace `index.html` in this repo with the new file.

## Put it online with Cloudflare Pages (free)
1. Cloudflare dashboard, then Workers & Pages, then Create, then Pages, then Connect to Git.
2. Pick this repo. Leave the build command empty and set the output folder to `/`.
3. After the first deploy, open the project's Custom domains tab and add `itzmeabiyan.com`.

## Notes
- Cloudflare Pages allows 25 MiB per file. Keep big APKs on Google Drive or GitHub Releases and paste the link in Admin.
- The admin password locks the screen in the browser only. It is not server security.
