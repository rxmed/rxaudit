# 💖 Shift Jar

A tiny, friendly app for keeping track of shift IOUs with au pairs.

- **You (admin)** sign in and see every au pair's jar: who owes shifts, who is owed, and the full history.
- **Each au pair** gets her own private link. It shows only *her* jar and history, read-only. No password needed.
- Each 💖 in the jar is one shift owed. Give a day off and a heart goes in; she makes up a shift and a heart comes out.

It's one HTML page plus Firebase (free tier is plenty). It is completely separate from the RxAudit app.

---

## One-time setup (about 15 minutes)

You'll need the Firebase CLI (`npm install -g firebase-tools`) and to be logged in (`firebase login`).

### 1. Create a new Firebase project
Go to <https://console.firebase.google.com> → **Add project** → call it something like `shift-jar`.
Use a **new project**. Don't reuse `rx-audit`, because deploying these security rules would replace RxAudit's.

In the new project:
1. **Build → Firestore Database → Create database** (production mode, any nearby location).
2. **Build → Authentication → Get started → Email/Password → Enable.**
3. **Authentication → Users → Add user**: enter *your* email and a password. This is your admin login.
4. **Project settings (⚙️) → Your apps → Web (`</>`)**: register an app (no hosting checkbox needed) and copy the `firebaseConfig` values.

### 2. Plug in your project
- In `public/index.html`, replace the `FIREBASE_CONFIG` placeholders with the values from step 1.4.
- In `.firebaserc`, replace `YOUR-SHIFT-JAR-PROJECT-ID` with your project ID.

### 3. Deploy
```bash
cd shift-jar
firebase deploy
```
You'll get a URL like `https://shift-jar-xxxx.web.app`.

### 4. Make yourself the admin
1. Open the URL and sign in with the email/password from step 1.3.
2. The app says "Almost there!" and shows your **user ID**. Tap **Copy my ID**.
3. In `firestore.rules`, replace `PASTE_YOUR_ADMIN_UID_HERE` with that ID.
4. `firebase deploy --only firestore:rules`
5. Refresh the page. You're in! 🎉

## Everyday use
- **＋ Add an au pair**: name, emoji and colour.
- On her page: **🌴 Gave her a day off** or **💪 She made up a shift**, with a date, how many shifts, and an optional note.
- **🔗 Copy her link** (on the dashboard or her page), then paste it into WhatsApp or text. On a phone, **📤 Share…** opens the share sheet.
- Made a mistake? Tap ✏️ or 🗑️ on any history entry.
- Link got shared by accident? **🔄 Make a new link**. The old link stops working and her history is kept.

## On iPhone
Ask each girl to open her link in **Safari**, tap **Share → Add to Home Screen**. She gets a little
💖 jar icon that opens straight to her own jar, like an app. You can do the same with the admin page.

## How privacy works
Each au pair's data is stored under her link's long random code (192 bits, unguessable).
The Firestore rules let anyone fetch a jar *only by its exact code*, and only the admin can list
the au pairs or change anything. So an au pair can never browse to anyone else's jar.

## Trying it locally (optional)
```bash
cd shift-jar
firebase emulators:start --project demo-shift-jar
```
Open <http://localhost:5000>. On localhost the app automatically uses the emulators.
Create a test user in the Auth emulator, and put its UID in `firestore.rules` while testing.
