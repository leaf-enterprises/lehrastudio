# Lehra Studio - Legal Documents

This directory contains the hosted legal documents for Lehra Studio.

## Files

- `privacy-policy.html` - Privacy Policy and Refund Policy (hosted version)
- `index.html` - Redirects to privacy policy

## GitHub Pages Setup

To host these documents on GitHub Pages:

1. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Navigate to Settings → Pages
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or your default branch)
   - Select folder: `/docs`
   - Click "Save"

2. **Access URLs:**
   After enabling, your privacy policy will be available at:
   - `https://[username].github.io/[repo-name]/`
   - `https://[username].github.io/[repo-name]/privacy-policy.html`

3. **Custom Domain (Optional):**
   - Purchase a domain (e.g., lehrastudio.com)
   - Add a CNAME file to this directory
   - Configure DNS settings
   - Update custom domain in GitHub Pages settings

## For Play Store Submission

Use the privacy policy URL in your Google Play Console:
- **Privacy Policy URL:** `https://[username].github.io/[repo-name]/privacy-policy.html`

Or if using custom domain:
- **Privacy Policy URL:** `https://lehrastudio.com/privacy-policy.html`

## Local Testing

To test locally:
```bash
# Using Python's built-in server (Python 3)
cd docs
python -m http.server 8000

# Using Node.js http-server (install globally first)
npm install -g http-server
cd docs
http-server

# Then open: http://localhost:8000/privacy-policy.html
```

## Updating the Policy

1. Edit the source file: `doc/general/LEGAL.md`
2. Regenerate HTML: Use the HTML file as template and update content
3. Commit and push changes to GitHub
4. GitHub Pages will automatically update (may take 1-2 minutes)

---

**Last Updated:** November 6, 2025
