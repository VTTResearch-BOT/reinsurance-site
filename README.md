# reinsurance.vtt-tech.com: product page

Static site for GitHub Pages: `index.html`, `assets/` (logo, favicon, Fira Sans fonts under the SIL Open Font License, blurred review thumbnails), `og-image.png` (link preview), `robots.txt`, `sitemap.xml`, `llms.txt`, `CNAME` (reinsurance.vtt-tech.com) and `.nojekyll`. The sample review is not published; visitors request it by e-mail.

## Publish

1. GitHub (VTTResearch-BOT): new public repository `reinsurance-site`; upload every file of this folder, including `CNAME` and `.nojekyll`.
2. Repository Settings, Pages: Source "Deploy from a branch", branch `main`, folder `/ (root)`. Custom domain: `reinsurance.vtt-tech.com`.
3. GoDaddy, DNS of vtt-tech.com: **CNAME** record, name `reinsurance`, value `vttresearch-bot.github.io`.
4. When GitHub shows the DNS check as successful, tick **Enforce HTTPS**.
5. Visitor counter: the page sends visits to stats.vtt-tech.com as site `reinsurance`; add `reinsurance` to the counter's site list on the Liquidity server so it appears in the morning report.
6. Google Search Console and Bing Webmaster Tools: add the site, verify with the hidden file, submit `sitemap.xml`.

The page links to trial.reinsurance.vtt-tech.com (sign-in, terms, privacy notice) and to info.reinsurance@vtt-tech.com, so the trial server and the e-mail alias should be live first or at the same time.
