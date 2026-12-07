# Countdown timer for GitHub Pages

## Publish it

1. Create a GitHub repository and add `index.html` to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Once GitHub Pages finishes publishing, your page will be at `https://USERNAME.github.io/REPOSITORY/` (replace the placeholders with your GitHub username and repository name).

## Embed in Google Sites

In Google Sites, choose **Insert → Embed → Embed code** and paste the iframe from `google-sites-github-embed.txt`. Replace `USERNAME` and `REPOSITORY` with your GitHub Pages address.

## Customize the countdown

In `index.html`, edit the countdown section near the start of `<body>`:

- `data-target="2027-01-01T00:00:00-08:00"` sets the target date and time. Keep the timezone offset, or change it to your own offset.
- `data-title="The new year"` sets the heading.

The date shown below the heading is formatted for the viewer's local timezone.
