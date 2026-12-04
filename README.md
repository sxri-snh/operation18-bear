# OPERATION: 18 (BUT ACTUALLY 19)

A GitHub Pages birthday countdown website for Agent Bear.

## Schedule (India Standard Time, Asia/Kolkata)

All times are IST (UTC+05:30).

| File | Release |
|---:|---|
| 01 | 04 Dec 2026, 12:00 PM |
| 02 | 08 Dec 2026, 12:00 PM |
| 03 | 12 Dec 2026, 12:00 PM |
| 04 | 16 Dec 2026, 12:00 PM |
| 05 | 20 Dec 2026, 12:00 PM |
| 06 | 24 Dec 2026, 12:00 PM |
| 07 | 28 Dec 2026, 12:00 PM |
| 08 | 01 Jan 2027, 12:00 PM |
| 09 | 05 Jan 2027, 12:00 PM |
| 10 | 09 Jan 2027, 12:00 PM |
| 11 | 13 Jan 2027, 12:00 PM |
| 12 | 17 Jan 2027, 12:00 PM |
| 13 | 21 Jan 2027, 12:00 PM |
| 14 | 25 Jan 2027, 12:00 PM |
| 15 | 29 Jan 2027, 12:00 PM |
| 16 | 30 Jan 2027, 12:00 PM |
| 17 | 31 Jan 2027, 12:00 PM |
| 18 | 01 Feb 2027, 12:00 AM (midnight) |

## Personalise the gifts

Open `script.js`. Each item in the `missions` array has:
- `title`: the file's heading.
- `intro`: the short mission briefing.
- `gift`: the gift/message shown inside the file.
- `puzzle` (optional): a medium-difficulty riddle with accepted answers and a bonus reveal.

Replace the `[Add ... here]` placeholders with your own messages and gift details. For links, paste the full URL into the gift text. This starter uses text content, so links appear as text; you can add clickable links in the HTML if needed.

## Publish with GitHub Pages

1. Create a new GitHub repository, e.g. `operation-bear`.
2. Upload `index.html`, `style.css`, `script.js`, and `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then Save.
6. Wait for GitHub Pages to publish, then open the URL shown in Settings → Pages.

## Important privacy note

A GitHub Pages site is public. Do not put private photos, phone numbers, addresses, passwords, or anything you would not want strangers to see in this repository. The date locks are a fun front-end countdown, not secure access control: anyone who can inspect the public source code can see the scheduled gift text. For private gifts, link to content shared only with the intended recipient, or use a private hosting/authentication solution.

## Time handling

Release timestamps include the explicit India offset `+05:30`, so they unlock at the intended India time even when visitors open the site from another country. The visible clock is displayed in India Standard Time.
