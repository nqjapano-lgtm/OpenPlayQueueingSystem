# Open Play Hub

A pickleball open play queue: check players in with their level, choose separated skills or mixed category, start each court yourself, keep score, and rank players. Players scan a QR code to watch live, and their screen flashes green when it's their turn.

Developed by Neyo Japano.

## 1. Put the website online (GitHub Pages)

1. Upload `index.html` to a GitHub repository (for example `openplay`).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute your site is live at `https://YOUR-USERNAME.github.io/openplay/`.

Without step 2 below, the site still works, but only on one device.

## 2. Turn on live updates (free Firebase)

1. Go to https://console.firebase.google.com and create a project (Google Analytics can be off).
2. **Build → Realtime Database → Create database.** Pick the region closest to you (Singapore for the Philippines) and start in **locked mode**.
3. **Build → Authentication → Get started → Email/Password → Enable.** Then open the **Users** tab and **Add user** with your own email and a password. This is your organizer sign-in.
4. **Realtime Database → Rules.** Paste the contents of `database.rules.json`, put your own email where it says `YOUR-EMAIL@example.com`, and **Publish**.
5. **Project settings (gear icon) → General → Your apps → Web (`</>`)**. Register an app (no hosting needed) and copy the `firebaseConfig` object.
6. Open `index.html`, find `window.FIREBASE_CONFIG = null;` and replace `null` with your config, for example:

   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "your-project.firebaseapp.com",
     databaseURL: "https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app",
     projectId: "your-project",
     appId: "1:123:web:abc"
   };
   ```

   Make sure `databaseURL` is included. It's shown on the Realtime Database page.
7. **Authentication → Settings → Authorized domains → Add domain:** `YOUR-USERNAME.github.io`.
8. Upload the updated `index.html` to GitHub.

## Using it

- **You (organizer):** open the site and sign in with the email and password from step 2.3. Only you can change anything.
- **Players:** tap **Share / QR** and let them scan. They see courts, the line and rankings, pick their name, and their screen flashes green when you start their game.

The Firebase web config is meant to be public. The rules file is what keeps everyone except you from making changes.
