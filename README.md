# String Art Studio

A Persian, right-to-left web app for turning photos into string-art patterns.

## Run locally

This is a static site with no build step or package installation required. Open `index.html` in a modern browser. The Vazirmatn font is loaded from Google Fonts; a system font is used as a fallback if it is unavailable.

## Publish with GitHub Pages

1. Create a GitHub repository and push the project files to the `main` branch.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder, then save.
5. Once deployment finishes, GitHub Pages will show the site URL on the Pages settings screen.

For a repository named `username.github.io`, the site is published at the domain root. For other repositories, the URL is usually `https://username.github.io/repository-name/`.

## Privacy

Selected photos are processed in the browser and are not uploaded by this app. The browser requests the Vazirmatn font from Google Fonts; the rest of the app runs without a server.

## Features

- Crop and adjust photo brightness and contrast
- Generate string paths automatically or manually
- Compare 10 image-processing presets
- Preview and play the build step by step
- Save images and instructions, print nail maps, and use the stringing assistant
