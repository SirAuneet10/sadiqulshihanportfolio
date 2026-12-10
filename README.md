# Sadiqul Tamzid Shihan: Portfolio

A static, single-page portfolio with no build step. Plain HTML, CSS and JS.

```
index.html                       the whole site
Sadiqul_Tamzid_Shihan_CV.pdf     linked from the "Download CV" buttons
images/hero-portrait.png         hero photo (4:5), add it yourself
images/about.jpg                 about photo (4:5), add it yourself
```

Until the two images exist, the site shows a neat labelled placeholder in their place.

## Deploy on Vercel
1. Push this folder to a GitHub repository, with these files at the repo root.
2. In Vercel, click **Add New → Project**, import the repo and keep the defaults:
   - Framework Preset: **Other**
   - Build Command: *(empty)*
   - Output Directory: *(empty / root)*
3. Click **Deploy**. Every later push to `main` redeploys automatically.

## Adding the photos later
Save them as `images/hero-portrait.png` and `images/about.jpg` (exact names, lowercase), then commit and push.
