# FUASK KekeGo

Campus ride-booking portal for the **Federal University of Applied Sciences, Kachia (FUASK)**, built as a single-file web app (`index.html`) for **GitHub Pages**. Students can request **Keke NAPEP** or **Bike** rides, riders can manage routes and Naira fares, and rides support a button-phone **SMS approval** workflow.

**Developer:** Charles Divine Musa

---

## Features
- **Single-file app (`index.html`):** Works directly on GitHub Pages with no backend or build step.
- **Role-based views:** Switch between **Student**, **Rider**, **Admin**, and **Split** views.
- **Quick PIN sign-in:** Returning students and riders sign in with Email/Phone + PIN using `localStorage` persistence.
- **Rider route & fare management:** Signed-in riders can add routes and set Keke NAPEP / Bike fares in Naira (`₦`).
- **Two-phone SMS approval fallback:** Generates pre-filled `sms:` links (**Text Rider**) and **Copy SMS** dispatch messages so riders on button phones can reply to approve or decline rides.
- **Admin portal & exports:** Login-gated admin view with stats, ticket controls, **Export CSV**, and **Backup JSON**.

---

## Live Site & GitHub Pages Setup
1. Upload `index.html` to the root of your **Public** repository (`main` branch).
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, select **`main`** and **`/ (root)`**, then click **Save**.
4. Open your live site at:
   `https://<your-username>.github.io/fuask-kekego/`

---

## Google Search Console Verification
This project uses a **URL prefix** property with **Option A (HTML File Upload)**:
1. Download the verification `.html` file from Google Search Console.
2. Upload it to the root of this repository (same level as `index.html`) and commit changes.
3. Wait for the GitHub Pages deployment to finish in the **Actions** tab, then click **Verify** in Search Console.

---

## Notes
- **Data storage:** Accounts, routes, and ride tickets are stored locally in the browser (`localStorage`). Use **Backup JSON** or **Export CSV** to save records.
- **Default Admin login:** `admin@fuask.edu.ng` | PIN: `0000` (change or manage carefully in production).

