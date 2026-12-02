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
> Updating from an earlier version? Run `firebase deploy` again. The security rules changed to add holiday leave and private notes.

- **＋ Add an au pair**: name, emoji and colour.
- On her page: **🌴 Gave her a day off** or **💪 She made up a shift**, with a date, how many shifts, and an optional note.
- **🔗 Copy her link** (on the dashboard or her page), then paste it into WhatsApp or text. On a phone, **📤 Share…** opens the share sheet.
- Made a mistake? Tap ✏️ or 🗑️ on any history entry.
- **📦 Archive** an au pair when she leaves (⚙️ Settings on her page). She moves to the folded "Archived" list at the bottom of your dashboard and drops out of your total. Her link shows a friendly goodbye instead of her jar, but all her history is kept. **Unarchive** any time and the same link works again.
- **🗑️ Delete** removes an au pair and all her history for good (with a few seconds to Undo).
- Link got shared by accident? **🔄 Make a new link**. The old link stops working and her history is kept.

## On iPhone
Ask each girl to open her link in **Safari**, tap **Share → Add to Home Screen**. She gets a little
💖 jar icon that opens straight to her own jar, like an app. You can do the same with the admin page.

## The fun bits
- **The jar has a face** that changes with the balance: happy when empty, a little flustered as it fills up, starry-eyed when she's ahead. Tap the jar and it wobbles and says something cute.
- **Seasons**: snow and a Santa hat in December, a bow in February, pumpkins at Halloween, plus spring, summer and autumn touches. The southern hemisphere is detected from the phone's time zone, so Australia gets a sunny Christmas.
- **Greetings** change with the time of day: "Good morning, Anna! ☀️"
- **Birthdays**: add her birthday under 🎨 Edit details. On the day she gets confetti and a cake on her jar.
- **Arrival date**: a countdown before she arrives, "Here since… · 9 months" after, and a 🎉 on each anniversary.
- **Calendar**: a month view with 🌴 days off, 💪 make-up shifts, 🏖️ holiday leave and ✈️ arrival. Tap a day to see what happened.
- **Holiday leave**: record time away separately. It never changes the shift count.
- **Shift preferences** 🔒: a notes box only you can see. These notes are stored where her link can't read them.
- **Undo** after adding, editing or deleting anything.
- **Double-entry check**: it asks before you log the same thing twice on one date.

In your admin view, every section is labelled **👀 Visible to Au Pair** or **🔒 Not visible to Au Pair**.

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
