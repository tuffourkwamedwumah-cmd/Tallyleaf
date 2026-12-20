# Tallyleaf: how to put it online

This folder is a complete website. There is nothing to build. Every file goes in the top level of the site.

| File | What it does |
|---|---|
| index.html | The app, with the name, description, preview tags and search data |
| favicon.svg, favicon-32.png | Icon in the browser tab |
| apple-touch-icon.png, icon-192.png, icon-512.png | Icon when someone adds it to their iPhone Home Screen |
| manifest.webmanifest | Lets it install like an app |
| og-image.png | Picture shown when the link is shared on LinkedIn, WhatsApp and Facebook |
| robots.txt, sitemap.xml | Tell Google it may read the site |

The address `https://tallyleaf.onrender.com` is written into index.html, robots.txt and sitemap.xml. If you later buy your own domain, ask Claude to swap it in.

## 1. Host it free on Render (from your iPhone)

1. Put these files in a GitHub repository (ask Claude to do it once GitHub is connected in claude.ai settings).
2. In Render, tap New, then Static Site, and pick the repository.
3. Leave Build Command empty. Set Publish Directory to a single dot: `.`
4. Tap Create Static Site. After a minute you get an address ending in onrender.com.

## 2. Connect your own domain

1. Buy a domain such as tallyleaf.com from Cloudflare, Namecheap or Porkbun (about $10 to $15 a year). Check first that the name is free.
2. In Render, open the site, then Settings, then Custom Domains, and add it. Render shows the DNS records to add at your domain seller.
3. Wait up to an hour. Render adds the padlock (HTTPS) by itself.

## 3. Get on Google and Bing

1. Open search.google.com/search-console, add your address as a URL prefix property and verify it (the HTML tag or DNS method).
2. Under Sitemaps, submit `sitemap.xml`. Then use URL Inspection on your home page and tap Request Indexing.
3. Do the same at bing.com/webmasters. Bing feeds several other search tools.
4. Indexing takes days to a few weeks. Searching your exact name finds it first. Ranking for general words like "money planner" takes much longer.

## 4. Check the link previews

Paste your address into the LinkedIn Post Inspector (linkedin.com/post-inspector) and the Facebook Sharing Debugger (developers.facebook.com/tools/debug). If you change the preview picture later, tap Scrape Again there, because those sites keep the old one.

## 5. Install on iPhone

Open the site in Safari, tap Share, then Add to Home Screen. The gold coin appears as the app icon.

## 6. Get known

Search engines and AI tools such as ChatGPT learn about sites that other places link to. So:

- Create a LinkedIn page called Tallyleaf and put your website address on it.
- Post the launch message from launch-posts.md on LinkedIn, WhatsApp status and Facebook, with the link.
- Ask friends to share it, and reply to people who try it.
- Use the same name, logo and one-line description everywhere.
