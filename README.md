# CV vs job description matcher

A single web page that compares CV text with a job advert and shows which advert keywords the CV covers and which it does not. It runs entirely in the browser: nothing is uploaded, stored or sent anywhere.

Open `docs/index.html`, or enable GitHub Pages for the `/docs` folder.

## How it scores

1. Text is lower-cased and split into sentences; stop words are dropped and simple plural endings trimmed.
2. Single words count 1 each time they appear in the advert. Two-word phrases (such as "sap wm") count 1.5, and are kept only if they repeat or contain a technical word.
3. The score is the share of that weight whose term also appears in the CV.

## Limits

- It is a keyword overlap check. It does not understand meaning, seniority or fit, and it is not what any real applicant tracking system does.
- Only add a missing keyword to a CV if it is true for you.
- Synonyms (for example "SQL Server" and "database") are not matched.
- The built-in example is fictional.

MIT licence.
