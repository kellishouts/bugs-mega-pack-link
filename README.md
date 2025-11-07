# GitHub Pages Redirect Structure

This folder structure provides ready-to-use redirects to `https://kellishouts.github.io/firefly-hollow-ink7b4f`.

## How to Use

1. **Copy a folder**: Copy any folder from `redirects/` (or the `_template` folder) and rename it to your desired redirect path
2. **Deploy**: Push to your GitHub repository and the redirect will be live at `https://yourusername.github.io/repo-name/folder-name/`

## Example

To create a redirect from `/old-page` to `https://kellishouts.github.io/firefly-hollow-ink7b4f`:

1. Copy `_template` folder to `old-page`
2. The redirect will work at: `https://yourusername.github.io/repo-name/old-page/`

## How It Works

The redirect uses three methods for maximum compatibility:
- **Meta refresh**: Works even if JavaScript is disabled
- **JavaScript redirect**: Modern and clean
- **Fallback link**: Manual link if both methods fail

## Notes

- GitHub Pages serves files from the root of your repository or from the `/docs` folder
- Make sure your repository has GitHub Pages enabled in Settings > Pages
- The redirect is immediate (0 seconds delay)
- Works with both `username.github.io` repositories and project pages

## Folder Structure

```
redirects/
├── _template/
│   └── index.html          (Template file - copy this for new redirects)
├── example/
│   └── index.html          (Example redirect)
└── README.md               (This file)
```
