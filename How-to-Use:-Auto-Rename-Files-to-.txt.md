Welcome! This guide will help you get started with automatically renaming file extensions to .txt before uploading them to specific websites.

1. First-Time Setup (Configuring Options)

Before the extension can rename anything, you need to tell it which files to rename.

Access Options:

Find the extension's icon in your Chrome toolbar (it might be under the puzzle piece icon 🧩).

Click the icon for the extension then click "configure Options" under the "Enable On This Site" button. You can also right-click the icon and select "Options".

(Alternatively, go to chrome://extensions, find the extension, click "Details", then "Extension options").

Set Extensions:

In the "Extensions to Rename" box, type the file extensions you want changed to .txt.

Enter them without the dot (.).

You can separate them with commas (e.g., ts, js, css, log) or put each one on a new line.

"Rename ALL" Toggle (Optional):

Check the "Rename ALL selected files to .txt" box if you want the extension to rename any file you upload (that has an extension) to .txt, regardless of what you listed above. Leave it unchecked to only rename extensions from your list.

Save: Click the "Save Settings" button.

2. Enabling on a Website (Important Step!)

Because this extension respects your privacy and doesn't ask for access to all websites upfront, you need to enable it specifically for each site where you want it to work.

Go to the Website: Navigate to the website where you need to upload files (e.g., https://aistudio.google.com).

Click the Extension Icon: Click the extension's icon in your Chrome toolbar. A small popup will appear.

Check Status: The popup will likely show ❌ Disabled on: [website name].

Enable: Click the green "Enable on This Site" button.

Grant Permission: Chrome will ask for permission: "Allow [Extension Name] to Read and change your data on [website name]?" Click "Allow". This grants the extension permission to work only on this specific website.

Confirm: The popup should now update to show ✅ Enabled on: [website name].

The extension is now active and ready to rename files on this specific site! Repeat this step for any other websites where you need the renaming feature.

3. Uploading Your Files

On a website where you have enabled the extension:

Use the website's normal file upload button or drag-and-drop area.

Select the file(s) you want to upload (e.g., my_code.ts).

If the file's extension matches your settings (or if "Rename ALL" is checked), the extension will automatically rename it to .txt (e.g., my_code.txt) before the upload starts.

The website should now accept the file!

(Developer Tip: If something seems wrong, you can open the browser's Developer Console (F12 -> Console) on the website page. Look for messages starting with [RenameExt] for logs about configuration and renaming actions.)

4. Managing Enabled Sites

Disable via Popup: Go back to a site where it's enabled, click the extension icon, and click the red "Disable on This Site" button. This revokes the permission.

View/Disable via Options:

Go to the extension's "Options" page.

The "Sites Enabled via Popup" section lists all websites where you have granted permission.

To revoke permission for a site from here, simply click the 'X' button next to its name.

That's it! Enjoy hassle-free uploads!