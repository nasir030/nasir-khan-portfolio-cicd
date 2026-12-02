# Nasir Khan Portfolio Website

A simple, responsive static portfolio website built with HTML, CSS, and JavaScript.
Deployed with **AWS Amplify Hosting** using CI/CD (every push to `main` redeploys the site).

## Project structure
```
index.html     - page content
style.css      - styling
script.js      - small JavaScript enhancement
amplify.yml    - AWS Amplify build and deploy settings
```

## Run locally
Open `index.html` in a browser (or use the VS Code Live Server extension).

## Push to GitHub
```bash
git init
git add .
git commit -m "Add portfolio with Amplify CI/CD"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## Deploy with AWS Amplify
1. AWS Console -> **AWS Amplify** -> **Create new app**.
2. Choose **GitHub**, authorize the Amplify GitHub App, and select this repo and the `main` branch.
3. Amplify detects `amplify.yml`. Keep the defaults and create a new service role if asked.
4. Click **Save and deploy**.
5. Wait for Provision -> Build -> Deploy -> Verify to turn green, then open the `amplifyapp.com` URL.

## Test CI/CD
Edit any text in `index.html`, then:
```bash
git add .
git commit -m "Test Amplify CI/CD"
git push
```
Amplify starts a new build automatically and the live site updates.

## Personalize
Update the text, LinkedIn URL, skills, and project descriptions in `index.html`.
