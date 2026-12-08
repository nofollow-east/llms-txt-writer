# llms.txt writer

A small free tool from the Nofollow East Lab. Fill in a form, get a clean `llms.txt` file for your website.

**Status:** shipped (v1)

## What it does
`llms.txt` is a plain-text file at the root of a site that gives AI assistants a short map of your most useful pages. This tool builds one in the standard format:

- `# Name` heading
- `> one-line summary`
- optional details
- `## Sections` with `- [Title](url): description` links

Everything runs in your browser. No data is sent anywhere.

## Use it
Open `index.html` (or the GitHub Pages demo), fill in the form, then copy or download the file. Upload it to `/llms.txt` on your site.

## Run locally
No build step. Open `index.html` in a browser.

## License
MIT
