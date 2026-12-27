# The Falcon Flyers website: deployment guide

## 1. Put the site online (GitHub Pages, free, HTTPS included)
1. Create a GitHub account and a public repository named `USERNAME.github.io`.
2. Upload everything inside this folder (index.html, matches.json, favicon.png,
   apple-touch-icon.png, og-image.jpg, sitemap.xml, robots.txt, photos/, music/).
   Upload the files, not the zip.
3. Settings → Pages → Branch: main, folder: / (root) → Save.
4. Your site will be at https://USERNAME.github.io (allow a few minutes).

## 2. Set your real address in the SEO files
The files contain the placeholder `https://YOUR-SITE-ADDRESS`. Replace it with your
real address in index.html, sitemap.xml and robots.txt, for example:
  https://USERNAME.github.io   (or https://yourteam.com for a custom domain)
Use Edit on each file in GitHub and use Find & Replace, then Commit.

## 3. Connect a custom domain (optional, you buy the domain yourself)
1. Buy a domain (e.g. yourteam.com) from any registrar.
2. In the repository: Settings → Pages → Custom domain → enter yourteam.com → Save.
3. At your registrar, add DNS records:
   - A records for @ pointing to 185.199.108.153, 185.199.109.153,
     185.199.110.153, 185.199.111.153
   - CNAME record for www pointing to USERNAME.github.io
4. Wait for DNS (up to 24 hours), then tick "Enforce HTTPS" in Pages settings.
5. Update the placeholder address (step 2) to https://yourteam.com.

## 4. Google Search Console
1. Go to search.google.com/search-console and add your URL (URL prefix).
2. Choose the HTML tag method, copy the meta tag, and paste it inside <head> of index.html.
3. Commit, then click Verify.
4. Submit https://YOUR-ADDRESS/sitemap.xml under Sitemaps.

## 5. Check social sharing
Paste your link into Facebook Sharing Debugger (developers.facebook.com/tools/debug)
and WhatsApp/Telegram previews. Preview cache may need a "Scrape again" click.

## 6. Background music
- Replace music/song.mp3 with a track you own or have a licence for (royalty-free sources
  such as Pixabay Music or YouTube Audio Library are fine). Keep the name song.mp3, or change
  the src in index.html.
- Keep the file under about 4 MB for fast loading.
