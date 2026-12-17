![Zafer Gallery](images/cover.jpg)

# Zafer Gallery

A web gallery of great moments in Turkish sport, with user accounts and comments. University project, 2026.

> The code is private. This page explains how it works, how it is tested and what went wrong.
> The photos in the image are replaced with drawings, and the comments are made up.

## What it does

- Search, filter and sort achievements. Search ignores capital letters and Turkish letters, so `suleymanoglu` finds `Süleymanoğlu`
- Register, confirm the e-mail address, log in and log out
- Comment under an achievement when logged in. Guests can read everything

## How it works

```
browser ──► Next.js server ──► Supabase Auth     accounts and sessions
                           ──► PostgreSQL        profiles and comments
                           ──► Cloudflare R2     photos
```

The browser never talks to the database and never sees the storage keys.

## Security

A comment is checked in two places, so the rules also hold if someone skips the website and calls the database API directly.

| Rule | Server | Database |
|---|---|---|
| Only logged-in users can comment | ✓ | ✓ |
| Nobody can comment in another person's name | author comes from the session, never from the form | Row Level Security |
| A comment has 1 to 1000 characters | ✓ | ✓ |
| Dates can't be faked | | the client can't send them |
| Comments can't be changed or deleted through the API | | no permission exists |

## Tests

| Type | Tool | Result |
|---|---|---|
| Unit and integration | Vitest, React Testing Library | 76 of 76 passed |
| Real browser | Selenium, pytest | 56 of 56 passed |

The browser tests cover normal use and bad input: empty text, 49, 50 and 51 characters, `<script>` tags, `' OR 1=1 --`, and page addresses that don't exist. The last browser run used test data instead of the live database. Registering and posting comments are not covered by automated tests yet.

## What broke, and how I fixed it

- **Wrong addresses opened real pages.** `/gallery/1abc` showed the first achievement, because `parseInt` reads only the digits at the start. The Selenium tests found it. Only whole numbers are accepted now.
- **A login link could send people to another site.** After login the user returns to the page they came from. The check blocked `//other-site.com` but not `/\other-site.com`, which browsers treat the same way. A code review found it and a test in a real browser confirmed it. The address now goes through the same parser the browser uses, with 15 test cases.
- **Anyone could write text on the login page.** The error message came from the address, so a link could show a fake warning. The address now carries a short code, and only known messages are shown.

## Known limits

- No limit on how many comments a user can post
- No way to report or delete a comment in the app

## Built with

Next.js, React, TypeScript, Tailwind CSS, Supabase, PostgreSQL, Cloudflare R2, Vitest, Selenium, Python
