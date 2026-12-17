# Userstyles

Chrome extension with custom CSS for some sites.

## Install

1. Open `chrome://extensions`
2. Turn on **Developer mode** (top right)
3. Click **Load unpacked** and select this folder

## Add a site

1. Create `sites/<domain>.css`
2. Add an entry to `content_scripts` in `manifest.json`:

   ```json
   {
     "matches": ["*://*.github.com/*"],
     "css": ["sites/github.com.css"],
     "run_at": "document_start"
   }
   ```

   `*.github.com` matches the domain itself and all its subdomains.

3. Click the reload icon on the extension's card in `chrome://extensions`, then refresh the page

Step 3 is needed after every change, including CSS edits.
