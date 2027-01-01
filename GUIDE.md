# Off Duty: how to make an issue

Static site. `index.html` reads `editions/index.json` and renders `editions/YYYY-MM-DD.json`. Never edit or delete a past issue or any art it uses.

**The reader** wants to read everything here, without going to other websites. Source links are for checking, never the only way to get the point. Every story must be complete and useful on its own.

## Shape
1. Issues come out every Tuesday, Thursday and Saturday, ready by 5 a.m. IST. Date each one with that day's date in IST. Copy the JSON shape of the newest edition exactly.
2. Eight sections, in this order, with these ids: travel, food, films, books, wellness, lifestyle, fashion, sex.
3. Each section has 4 `stories`, except travel and fashion, which have 6 each. The first is the lead: 450-700 words, with 3-6 subheadings (body lines starting `## `) and a `box` of 4-5 facts. The others: 200-300 words each. Practical detail beats general comment: steps, recipes, routes, prices, what to order, what to skip.

## Content
4. Reputable, recent sources: news from the last two weeks where the section allows, otherwise something timely for the days ahead. Open every source you cite. Don't repeat a subject from the last 12 issues.
5. Own words: warm, dry, short sentences, for a busy professional in Mumbai. No copied sentences. Say when a survey was paid for by a brand, when a study shows only a link, and when dates are US dates.
6. **Travel has six stories: four international, two Indian** (the reader asked for this on 1 Jan 2027, starting with the 2 Jan issue). Give each one a `tag` of `International` or `India`. Keep the choice of places random: anywhere in the world, famous hotspots and little-known places mixed, with the four international stories spread over different regions. The two Indian stories draw on all of India, from different parts of the country, not only Maharashtra and its neighbours. Check the last 12 issues so the same regions don't keep coming back.
   **Inform, don't just paint a picture.** Each travel story says what the place is and why it matters: some history, how people live there, what to see and do, what to eat, when to go, how to get there from India, rough costs, and for places abroad the visa position for Indian passport holders, checked on an official source where possible.
   **Travel is about places, not stays.** Keep stays to one short paragraph, mid-range: comfortable and well located, roughly Rs 2,500-6,500 a night in India. Never feature luxury hotels, and don't go bare-bones either. Restaurants and shopping follow the same middle path.
7. **Sex & relationships is about kink, for adults.** The reader asked for this on 28 Dec 2026: kinky, not ordinary relationship advice. All four stories are kink-led. Rotate through dominance and submission, bondage and rope, impact play, sensory play, orgasm control, role play, fetishes, voyeurism and exhibitionism between consenting people, toys and gear, dirty talk, aftercare, the Indian scene, kink in books and film, and new research. Bold, frank, sensual and specific about how to do it. No cute or childish jokes or pictures. Not pornographic: no explicit sex scenes, no nude or explicit images. Always consenting adults, with safewords and the real safety facts; never a how-to for choking or breath play. Include when to see a doctor where it matters. Go back to an old theme only with a new angle.
8. Health pieces are general reading, with a line on when to get help.
   **Fashion has six stories: three for men, then three for women** (the reader asked for this on 1 Jan 2027). Give each one a `tag` of `For men` or `For women`. The first men's story and the first women's story take turns as the longer lead: when a women's story leads, put the three women's stories first. Mix Indian wear, work, weekend and evening. **Nothing about weddings** (the reader asked for this on 1 Jan 2027): no bridal or groom wear, guest outfits, wedding-season angles, photos or drawings. Practical: fit, fabric, what to wear it with, what to skip, for Mumbai weather. Mid-range, or things already in the cupboard; no luxury shopping lists. Say when a source sells the clothes it is writing about.

## Pictures: both kinds, every issue
9. Drawings: one original flat illustration per section, 1600x900 SVG, at `art/YYYY-MM-DD-<id>.svg`, with real `alt` text. Palette: mango #ffc22e, hibiscus #e8336d, sea #0b7a8f, plum #2b1033, leaf #1f8562. The sex section uses a dark, moody palette instead (wine, burgundy, lamplight). No real people, characters, logos, book covers or posters. Look at each one before publishing.
10. Photos: one real photo per story, from Unsplash search pages (`https://unsplash.com/s/photos/<topic>`). Free photos only: the image address must start with `https://images.unsplash.com/photo-`; never use `plus.unsplash.com`. Copy the address, photographer and photo page exactly from the page; never guess one. Don't reuse a photo from the last 12 issues. No public figures, no children, nothing nude. Describe only what the photo's own description says; don't claim it shows a particular place unless the photo page says so.

## Publish
11. Validate the JSON. Open the page at 390px and 1280px wide, open several stories, and check nothing overflows.
12. Add the date to `editions/index.json`, commit `Issue <date>` and push to `main`.
