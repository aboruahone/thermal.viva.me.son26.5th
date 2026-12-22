# Sonitpur Polytechnic · Thermal Engineering-II Viva-Voce Portal

Full-screen, static web portal for conducting and recording **Thermal Engineering-II (5th Semester)** viva-voce examinations for the Department of Mechanical Engineering, Sonitpur Polytechnic, Dhekiajuli.

## Features

- **Preloaded 49-Student Roster** with search, **Pending / Done ✓** filters, and inline name editing.
- **175-Question Bank** covering Units I–V categorized by difficulty (**Easy**, **Moderate**, and **Hard**).
- **Batch-of-5 Matching Sets**: Automatically generates a balanced 10-question set (**4 Easy · 3 Moderate · 3 Hard**, 1 mark each = 10 marks) and keeps it matched for up to 5 students before rotating to a fresh set.
- **Individual Performance Review**: Click any completed student's name to inspect every question asked, its key answer, and whether it was marked Correct or Incorrect.
- **Keyboard Shortcuts**: Press `1` (Correct), `2` (Incorrect), or `N` (Next Unmarked) during live viva evaluation.
- **Export & Email**: Download marks as a CSV sheet or email the batch report via Google Apps Script.

## GitHub Pages Deployment

1. Keep `index.html` (all lowercase) and `collegelogo1.png` in the root of your repository.
2. Go to **Settings → Pages**, select the `main` branch and `/ (root)` folder, then click **Save**.
3. Open your live GitHub Pages URL in any modern browser.

## Email Delivery (Google Apps Script)

`apps-script/Code.gs` is included for reference and redeployment. Ensure `ENDPOINT`, `ACCESS_KEY`, and `DESTINATION_EMAIL` match between `index.html` and `Code.gs`, and deploy the web app with **Execute as: Me** and **Who has access: Anyone**.