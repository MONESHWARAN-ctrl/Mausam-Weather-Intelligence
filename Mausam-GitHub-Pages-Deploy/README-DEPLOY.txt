# Mausam — Web deployment

This package contains the standalone browser build supplied as `Mausam.html`, renamed to `index.html` for GitHub Pages.

## Publish on GitHub Pages

1. Open https://github.com/MONESHWARAN-ctrl/Mausam-Weather-Intelligence
2. Extract this ZIP on your computer.
3. Upload **the contents** of the extracted folder to the repository root (not the enclosing `mausam-web-deploy` folder). Keep the `.github/workflows/deploy.yml` path.
4. Commit the files to the `main` branch.
5. In the repository, open **Settings → Pages**. Set the build source to **GitHub Actions** if prompted.
6. Open the **Actions** tab and wait for “Deploy Mausam to GitHub Pages” to finish successfully.
7. Your public URL should be:
   https://moneshwaran-ctrl.github.io/Mausam-Weather-Intelligence/

## API keys and browser notes

- The app asks each visitor to enter their own OpenWeatherMap API key. It stores that key in that visitor's browser local storage.
- Mausam AI uses an optional Gemini API key, also stored in that visitor's browser local storage.
- Do not publish your personal API keys in this repository or in a public URL.
- Browser location, speech recognition, and voice features depend on browser permissions and support. HTTPS is required for many browser capabilities.
- This is the supplied single-file web build. The Windows C# WebView2 wrapper is not part of this website package.

## Important

This package prepares the site for GitHub Pages; it does not publish it automatically. The public URL becomes available after you upload these files and the GitHub Actions deployment succeeds.
