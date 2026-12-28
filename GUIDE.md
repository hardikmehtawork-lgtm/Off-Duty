# Off Duty: how to make an issue

Static site. `index.html` reads `editions/index.json` and renders `editions/YYYY-MM-DD.json`. Never edit or delete a past issue or any art it uses.

1. Date the issue with Friday's date in IST. Copy the shape of the newest edition file exactly.
2. Seven sections, in this order, with these ids: travel, food, films, books, wellness, lifestyle, sex. Each has one feature (4 short paragraphs), one fact box (4-5 rows), and 3 picks.
3. Use reputable, recent sources: news from the last two weeks where the section allows, otherwise something timely for the coming weekend. Open every source you cite. Every feature and pick needs a working https link. Don't repeat a subject from the last 8 issues.
4. Write in your own words: warm, dry, short sentences, for a busy professional in Mumbai. No copied sentences. Say when a survey was paid for by a brand, when a study shows only a link, and when dates are US dates.
5. "Sex & relationships" is written like a mainstream magazine: relationships, intimacy, sexual health and research. Never explicit.
6. Pictures are original flat illustrations, 1600x900 SVG, saved as `art/YYYY-MM-DD-<id>.svg` and named in the edition's `art` field with real `alt` text. Match the existing drawings: mango #ffc22e, hibiscus #e8336d, sea #0b7a8f, plum #2b1033, leaf #1f8562. No real people, characters, logos, book covers or film posters. Draw a new one for each feature and look at it before publishing.
7. Validate the JSON, preview at 390px and 1280px wide, add the date to `editions/index.json`, commit `Issue <date>` and push to `main`.
