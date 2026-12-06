CYBERALFA CMS V2 — MEDIA HUB UPDATE

This ZIP is intended for your EXISTING dashcmsfinal repository. Do not create one repo per JS file.

Upload these five files to the ROOT of the existing CMS repository:
- index.html (replace existing CMS index.html with this integrated CMS page)
- cms-v2-admin.js (replace)
- cms-v2-data.js (replace)
- cms-v2-runtime.js (replace)
- cms-v2-mediahub-admin.js (new file)

Keep all other existing CMS assets, images, CSS, documents and folders unchanged.

GitHub Pages must publish the existing repository's main branch from /(root). The CMS ES module imports are relative to these root-level JS files; do not put them in a subfolder.

This CMS remains connected to its existing Firebase project for the original CMS. The Hub connector separately connects to mediahub-d01e8 using the fixed Hub Admin UID and verified account.

Do not publish Media Hub Firestore Rules to the original dashboard-dfc4b Firebase project.
