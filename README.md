# Shelem Score Pad · دفترچه شلم

A free score pad for **Shelem** (شلم), the Persian trick-taking card game. Works on any phone or computer, in **English and Persian (فارسی)**, and can be installed on the home screen like an app.

دفترچهٔ امتیاز رایگان برای بازی **شلم**، به دو زبان **فارسی و انگلیسی**. روی هر گوشی یا کامپیوتری کار می‌کند و مثل یک اپ روی صفحهٔ اصلی گوشی نصب می‌شود.

---

## What is Shelem?

Shelem is a four-player partnership card game from Iran, played with a standard 52-card deck. Players bid for the right to be **Hakem** (the bidder). The bidder picks up four extra cards, chooses trumps, and must then take at least the number of points they bid.

- The name comes from the French word *chelem*, meaning "slam" (taking every trick). The same idea is called a *slam* in Bridge and Whist.
- The closest Western relative is the American game **Rook**, which has a very similar point system.
- Card points: Ace 10, Ten 10, Five 5, plus 5 for every trick won. That makes **165 points per hand**.
- Calling **Shelem** means promising to take every trick. **Double Shelem** doubles the stakes.

Sources: [Wikipedia: Shelem](https://en.wikipedia.org/wiki/Shelem) · [Pagat: Card games in Iran](https://pagat.com/national/iran.html)

## Features

- **Play against the computer** (`play.html`): you and a computer partner against two computer opponents, with bidding, Shelem / Double Shelem, picking up the widow, and scoring by your own house rules.
- Enter each hand quickly. Type the points the *other* team took (they usually have fewer cards to count), and the app works out the rest.
- Shelem and Double Shelem.
- Team names and player names on their own **Teams** tab. You can record which player was the bidder.
- **Light and dark mode** (☾ / ☀ button), plus an **English / فارسی** switch.
- Automatic end of game, with the winner highlighted.
- Edit or delete any hand. Changing a rule recalculates the whole game.
- **Game report image.** At the end of a game you get a report card picture with a **Share** button that opens your phone's share menu (WhatsApp, Telegram, etc.).
- Every scoring rule can be changed in the **Rules** tab.
- Works offline once it has been opened.
- Scores are saved on your device.

## Default house rules

| Situation | Score |
|---|---|
| Bidder makes the bid | Bidding team scores the points it took |
| Bidder goes set | Bidding team loses the amount it bid |
| Other team | Always keeps the points it took |
| All 165 points without calling Shelem | Double the bid (bid 140 → +280) |
| Shelem called | +330 if every trick is taken, −330 if even one is lost |
| Double Shelem called | +660 or −660 |
| No scoring without bidding | A team at 1000 or more scores nothing unless it is the bidder |
| End of game | Reaching 1365 wins. Reaching −1365, or falling 1365 behind, loses. |

## قوانین پیش‌فرض

| حالت | امتیاز |
|---|---|
| حاکم خونده‌اش رو آورد | امتیازی که تیم حاکم گرفته |
| حاکم کم آورد | منفیِ عددی که خونده |
| تیم حریف | همیشه امتیازی که گرفته رو می‌بره |
| همهٔ ۱۶۵ امتیاز بدون خوندن شلم | دو برابرِ عددی که خونده (۱۴۰ خوند ← ۲۸۰+) |
| شلم | اگه همهٔ دست‌ها رو بگیره ۳۳۰+، اگه حتی یه دست نگیره ۳۳۰− |
| دوبل شلم | ۶۶۰+ یا ۶۶۰− |
| مرده‌خوری نداره | تیمی که به ۱۰۰۰ یا بیشتر رسیده، فقط وقتی حاکمه امتیاز می‌گیره |
| پایان بازی | رسیدن به ۱۳۶۵ = برد؛ رسیدن به ۱۳۶۵− یا ۱۳۶۵ امتیاز عقب افتادن = باخت |

همهٔ این قوانین از تب «قوانین» داخل اپ قابل تغییرند.

## بازی با کامپیوتر

از دکمهٔ «♠ بازی» بالای صفحه، با یه یار و دو حریف کامپیوتری بازی کن: خوندن، شلم و دوبل شلم، برداشتن زمین و امتیازدهی با همون قوانین دفترچه.

## Install on Android / نصب روی اندروید

1. Open the site in **Chrome**. / سایت را در **کروم** باز کنید.
2. Tap ⋮ → **Add to Home screen** (or **Install app**). / منوی ⋮ ← **افزودن به صفحهٔ اصلی**.

## Put it on GitHub Pages

1. Create a new public repository (for example `shelem`) and upload every file in this folder, including `.nojekyll`.
2. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then save.
3. After a minute the app is live at `https://<your-username>.github.io/shelem/`.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `manifest.webmanifest`, `icon-*.png`: app name and icons for installing
- `sw.js`: offline support
