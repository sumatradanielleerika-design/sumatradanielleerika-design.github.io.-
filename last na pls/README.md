# Erika's Portfolio — GitHub Pages Setup

## Files included
- index.html  ← main portfolio page
- style.css   ← all styles
- script.js   ← interactivity (nav, scroll effects)
- images/     ← put your photos here (optional)

## How to go live on GitHub Pages

1. Create a GitHub account at https://github.com
2. Create a new repository named: `yourusername.github.io`
   (example: if username is erikasumatra → erikasumatra.github.io)
3. Upload all files: index.html, style.css, script.js, and the images folder
4. Go to Settings → Pages → Deploy from branch → main → /root → Save
5. Wait ~30 seconds, then visit https://yourusername.github.io

## Personalizing

### Add your photo
- Put your photo in the images/ folder, e.g. images/erika.jpg
- In index.html, find the hero-img-placeholder div and replace with:
  <img src="images/erika.jpg" alt="Erika" style="width:100%;height:100%;object-fit:cover;border-radius:20px;" />

### Update your email
- Search for "erika@dnsc.edu.ph" in index.html and replace with your real DNSC email

### Add project screenshots
- Put screenshots in images/ folder
- Replace the emoji placeholder divs with <img> tags inside .project-img-placeholder

### Change accent color
- In style.css, find --accent: #2D6A4F and change to any color you like
