# GPT Wrapped 2026

A browser-only, interactive recap for a ChatGPT data export.

## Run it
Open `index.html` in a modern browser, choose the original ChatGPT export ZIP, and complete the guessing round before viewing the recap.

The page looks for `conversations.json` inside the ZIP and analyzes messages dated in **2026**.

## Privacy
- The ZIP is processed locally in your browser.
- No conversation content is uploaded by this site.
- No analytics service, external font, or third-party JavaScript library is used.
- Do not commit your export ZIP or generated personal summary to this repository.

## Accuracy notes
- Message and conversation totals are based on timestamps in the export.
- Topic labels, people candidates, and the playful “Dumbest message” pick use transparent heuristics. Name detection may miss nicknames or languages/styles it cannot recognize, and can occasionally flag a non-person.
- The “Dumbest message” is selected from real user messages; it is not generated or fabricated.

## GitHub Pages
The repository includes a GitHub Actions workflow for Pages. To publish, open **Settings → Pages**, choose **GitHub Actions** as the source, and make sure your GitHub plan supports Pages for a private repository. A published Pages site is publicly reachable, even when its source repository is private. The page itself does not upload the export, but anyone with the site link can open the blank app.

