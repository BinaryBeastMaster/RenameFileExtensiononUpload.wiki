**Privacy Policy for Rename File Extension on Upload Chrome Extension**

**Effective Date:** March 28, 2025

Thank you for using Rename File Extension on Upload (the "Extension"), developed by Jamison Moore. This Privacy Policy explains how the Extension handles information. We are committed to protecting your privacy.

**1. Purpose of the Extension**

The Extension is designed to help users upload files that have specific non-standard extensions (like `.log`, `.ts`, `.js`, etc.) to websites that expect a `.txt` extension. It achieves this by modifying the file's name/extension *locally within your browser* just before the upload process begins on configured websites.

**2. Information We Collect and How We Use It**

Rename File Extension on Upload is designed with user privacy as a priority.

*   **User Configuration Settings:** We collect and store the following settings, which you configure via the Extension's options page:
    *   The list of file extensions you want to be renamed to `.txt`.
    *   The list of website hostname patterns where you want the Extension to be active.
    *   The state of the toggle options ("Run on ALL websites" and "Rename ALL selected files").
    *   **How it's stored:** These settings are stored locally on your computer using the `chrome.storage.sync` API provided by Google Chrome. If you are signed into Chrome, these settings may be synchronized across your devices by Chrome, but they are **not** transmitted to the developer ([Your Name or Company Name]) or any third-party servers.
    *   **Purpose:** This information is used *solely* to control the functionality of the Extension according to your preferences – determining which files get renamed and on which websites the Extension operates.

*   **Information We DO NOT Collect:**
    *   **File Content:** The Extension **DOES NOT** read, store, or transmit the content of any files you select for upload.
    *   **Filenames (Persistently):** While the Extension reads filenames temporarily to check extensions and perform renaming, these filenames are **NOT** stored persistently by the Extension or transmitted anywhere. The renaming happens locally within the browser's file input mechanism.
    *   **Browsing History:** The Extension does not track your browsing history.
    *   **Personal Information:** The Extension does not collect any personally identifiable information (like your name, email address, IP address, location, etc.).
    *   **Website Data:** The Extension only interacts with specific `<input type="file">` elements on web pages and does not read or collect other data from the websites you visit.

**3. Information Sharing**

We **DO NOT** share, sell, rent, or trade any information, including your configuration settings, with any third parties. All processing happens locally within your browser.

**4. Data Storage and Security**

Your configuration settings are stored securely using Chrome's standard storage mechanisms (`chrome.storage.sync`). Access is limited to the Extension itself running within your browser.

**5. Permissions Justification**

The Extension requires the following permissions to function:

*   **`storage`:** Necessary to save and retrieve your configured settings (extensions list, site list, toggle states) using `chrome.storage.sync`.
*   **`scripting`:** Necessary to inject the core logic (`content.js`) into web pages. This script is responsible for detecting file selections and performing the renaming.
*   **`host_permissions` (`<all_urls>` or specific sites):**
    *   If set to specific sites (e.g., `https://aistudio.google.com/*`), this allows the content script to run *only* on those specified websites to interact with file inputs.
    *   If set to `<all_urls>`, this permission is requested to allow the content script to run on *any* website. This is necessary **if** you enable the "Run on ALL websites" toggle in the options OR if you configure `*` in the allowed sites list. Even when `<all_urls>` is granted, the script *first* checks your configured site list (unless the global toggle is on) before performing any actions. This permission does **not** allow the extension to track your browsing history or collect data across sites beyond interacting with file inputs as described.

**6. User Choices and Rights**

You have full control over the Extension's configuration. You can modify the list of extensions to rename, the websites it runs on, and the toggle settings at any time via the Extension's options page, accessible through the Chrome Extensions management page (`chrome://extensions`). You can also disable or uninstall the Extension at any time.

**7. Changes to This Privacy Policy**

We may update this Privacy Policy from time to time. If we make significant changes, we will update the "Effective Date" at the top of this policy. We encourage you to review this policy periodically.

**8. Contact Us**

If you have any questions or concerns about this Privacy Policy or the Extension's practices, please contact us at: Jamison.moore@gmail.com