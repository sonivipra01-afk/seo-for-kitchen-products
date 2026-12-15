# Kitchen SEO Guide

A responsive, beginner-friendly static website for learning SEO on kitchen products. It includes keyword research, product page optimization, content ideas, an SEO checklist, and an Analytics setup overview.

## Publish using GitHub Pages

1. Sign in at https://github.com and create a **Public** repository named `kitchen-seo-guide`.
2. Extract this ZIP file on your computer.
3. In the repository, select **Add file → Upload files**.
4. Upload `index.html` and `README.md` from this folder (upload the files themselves, not an extra enclosing folder).
5. Select **Commit changes**.
6. Go to **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Choose branch `main` and folder `/ (root)`, then click **Save**.
9. Wait for the deployment. The site URL is typically:
   `https://YOUR-GITHUB-USERNAME.github.io/kitchen-seo-guide/`

## Add Google Analytics 4 (GA4) — step by step

### 1. Create a GA4 property
1. Visit https://analytics.google.com/ and sign in to your Google account.
2. Open **Admin** (gear icon), then create an Analytics account/property if needed.
3. Choose a property name, reporting time zone, and currency.

### 2. Create a Web data stream
1. In Admin, open **Data streams** (or choose the Web setup option).
2. Select **Web**.
3. Enter the published GitHub Pages URL, such as `https://YOUR-GITHUB-USERNAME.github.io/kitchen-seo-guide/`.
4. Create the stream.
5. Copy the **Measurement ID**. It looks like `G-XXXXXXXXXX`.

### 3. Add the Google tag to the website
1. In the Web stream setup, choose **View tag instructions** / **Install manually**.
2. Copy the Google tag snippet Google Analytics shows for your stream.
3. Open the repository's `index.html` on GitHub and click the pencil (Edit) button.
4. Find the `<head>` section near the top.
5. Paste the snippet inside `<head>`, preferably before `</head>`.
6. Replace the placeholder Measurement ID with your actual ID if the snippet asks you to.
7. Commit the changes.

A typical GA4 Google tag snippet looks like this (replace both IDs with your actual Measurement ID):

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

Use the exact snippet from Analytics for your stream; do not paste this example with the placeholder ID.

### 4. Verify
1. Wait for GitHub Pages to publish the latest commit.
2. Open the live website in a new browser tab.
3. In Google Analytics, go to **Reports → Realtime**.
4. Check if your visit is shown. It can take a short time.
5. If no activity appears, check the Measurement ID, snippet placement, published version, browser extensions, consent choices, and tracking restrictions.

## SEO learning suggestions
- Research search terms with Google Search suggestions and Keyword Planner.
- Write unique product descriptions based on real specifications.
- Add descriptive image alt text; avoid keyword stuffing.
- Make pages mobile-friendly and fast.
- Set up Google Search Console to review indexing and search performance.

## Privacy
Analytics use should follow applicable privacy laws and Google's policies. Provide a suitable privacy notice and consent controls where required. Analytics may not collect data when a visitor declines consent or uses tracking blockers.
