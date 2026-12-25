TORRES COLLECTIVE BUSINESS SCHOOL — GREEN EDITION

A standalone static website for GitHub + Render.

FILES
- index.html: website structure and course pages
- styles.css: responsive styling and green palette
- app.js: curriculum, project studio, progress tracking, and local submissions

DESIGN PALETTE
- Background: #080B09
- Surface: #0F1411
- Forest: #113321
- Accent: #60AC72
- Primary: #B2D888
- Text: #EFF1ED

CURRICULUM
6 tracks / 24 guided lessons / 6 applied business projects.
Each lesson includes instructional detail, a guided practice task, a key principle, an AI practice prompt, a required submission, and an assessment rubric. Projects include build steps, deliverables, submission notes, evidence links, and status tracking.

SUBMISSIONS & PRIVACY
Lesson responses, project submissions, progress, and field notes are stored in the browser's localStorage on the device where the site is opened. They are not sent to an instructor, database, or server. Use “Export my work” on the Progress & Notes page to download a JSON backup. Evidence links and file names are stored as references only; actual files are not uploaded. For real multi-device sync, instructor review, or secure accounts, add a backend and authentication.

DEPLOY TO RENDER (STATIC SITE)
1. Extract this ZIP.
2. Upload the CONTENTS of the torres_business_school folder to a new GitHub repository (index.html must be at repository root).
3. In Render, create a new Static Site and connect that repository.
4. Branch: main
5. Root Directory: leave blank
6. Build Command: echo "Static site ready"
7. Publish Directory: .
8. Deploy.

No build tools or server are required. The website uses Google Fonts when internet access is available and falls back to system fonts.
