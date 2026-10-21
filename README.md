# Story Club Bristol

Public site for Story Club, served at [storyclubbristol.com](https://storyclubbristol.com).

Static HTML and CSS. lilyeastwood.com/story-club forwards here.

## Local preview

```bash
python3 -m http.server 8888
```

Then open http://localhost:8888

## Deploy on Netlify

1. In Netlify: **Add new site → Import an existing project**
2. Connect the `LilyEastwood/storyclubbristol.com` GitHub repo
3. Build settings: leave the build command empty, set publish directory to `.`
4. **Domain management → Add custom domain**: `storyclubbristol.com`
5. Follow Netlify’s DNS instructions for the domain:
   - Either use Netlify DNS (change nameservers at your registrar), or
   - Add the A / ALIAS / CNAME records Netlify shows for the apex and `www`

After the domain is live, lilyeastwood.com/story-club 301-redirects to this site.
