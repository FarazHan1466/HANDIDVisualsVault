# HAN DĪD Visuals — GitHub Pages Vault Bundle

## 3-Step Publishing Instructions

1. **Publish the Vault (Private Control Center)**
   - Create a new GitHub repository (e.g., `handid-vault`).
   - Upload `index.html` from this ZIP into the root and enable **Settings → Pages → Deploy from branch (main / root)**.
   - Bookmark your live Vault URL to manage projects in your browser's IndexedDB.

2. **Upload Public Catalog to Your Portfolio Repo**
   - Upload `projects.json` from this ZIP into the root of your public portfolio repository (next to its `index.html`).
   - Raw source files (`.blend`, `.skp`, `.psd`, `.dwg`) are automatically excluded.

3. **Connect Your Portfolio Website**
   - Paste the contents of `portfolio-loader-snippet.html` into your portfolio's `index.html`.
   - Every time you add new public projects in the Vault, click **Export Public projects.json** and replace `projects.json` in your portfolio repo.
