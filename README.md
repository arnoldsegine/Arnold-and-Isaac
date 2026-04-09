# Arnold & Isaac Wedding Website
**August 3, 2026 · Select Hill Resort · Tirana, Albania**
#ArnoldAndIsaacSoInLoveForever

## IMPORTANT: Set Up Formspree for RSVP Emails

1. Go to https://formspree.io and create a FREE account
2. Create a new form — enter your email: Arnold.segine@gmail.com
3. Copy your form ID (looks like: xpzgkwqr)
4. Open index.html and find this line:
   action="https://formspree.io/f/YOUR_FORMSPREE_ID"
5. Replace YOUR_FORMSPREE_ID with your actual ID
6. Save and push to GitHub — done!

## Deploy to GitHub + Vercel

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Arnold and Isaac wedding website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/arnold-and-isaac-wedding.git
git push -u origin main
```

### Step 2: Deploy on Vercel
1. Go to vercel.com, sign in with GitHub
2. Click "Add New Project"
3. Select your repo
4. Click Deploy — live in seconds!

### Step 3: Add Custom Domain
1. Vercel dashboard → Settings → Domains
2. Add: arnoldandisaacsoinlove.com
3. Add the DNS records at your domain registrar
4. Done!

## To Update the Site
Edit index.html, then:
```bash
git add .
git commit -m "Update content"
git push
```
Vercel auto-deploys every push to main.

## Files
| File | Purpose |
|------|---------|
| index.html | Full wedding website |
| vercel.json | Vercel deployment config |
| .gitignore | Git ignore rules |
| README.md | This file |
