# TERNATRACK

Front-end for the **DILG Municipal Office – Ternate, Cavite** barangay public information portal and report-tracking system. Plain HTML, CSS and JavaScript, with an optional **Jython** static server.

## Files (all at the same level – no subfolders)

```
index.html      page shell
styles.css      all styling
store.js        data, seed data, scoring helpers
ui.js           icons, modal, toast, page shells
public.js       public portal + chatbot
auth.js         sign in / sign up / pending approval
admin.js        DILG Admin pages
secretary.js    Barangay Secretary pages
app.js          hash router
server.py       Jython static server (optional)
```

## Publish on GitHub Pages
1. Open the folder, select **all files inside it** and drag them into your repository (Add file → Upload files). Keep them side by side, exactly as listed.
2. Commit, then go to **Settings → Pages**, choose **Deploy from a branch → main → / (root)**, and Save.
3. After a minute or two open `https://<username>.github.io/<repository>/`.

Every path is relative and case-sensitive, so `index.html` must stay lowercase and next to the other files.

## Run locally
- Double-click `index.html`, or
- `jython server.py` (Jython 2.7+, Java 8+) → http://localhost:8080 (`jython server.py 9000` for another port).

## Demo accounts
| Role | Username / email | Password |
|---|---|---|
| DILG Admin | `dilg` or `dilgadmin@gmail.com` | `dilg1234` |
| Barangay Secretary (Brgy 1) | `secretary` | `secretary123` |
| Other secretaries | `secretary2` … | `secretary2123` … |

Barangays 4 and 7 are *Pending*, Barangay 5 is *Inactive*. To reset the demo data, clear the site's local storage.

## Scoring
Green 3 · Yellow 1 · Blue −1 · Red 0 · Gray N/A. High risk below 12, Watch 12–20, On track 21+. Editable in Settings → Scoring and risk.

## Notes
- Prototype only: data lives in the browser (`localStorage`); no database or email. Passwords are plain text for demo use.
- The Manrope font loads from Google Fonts; if blocked, the page falls back to Inter/system fonts.
