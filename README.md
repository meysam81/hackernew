<p align="center">
  <img src="assets/logo.svg" alt="" width="120" height="120">
</p>

<h1 align="center">HackerNew</h1>

<p align="center">
  <strong>A clean, keyboard-driven reader for Hacker News: the same stories and comments with dark mode, search and bookmarks.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/hackernew/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/hackernew/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/hackernew?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/hackernew"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://hackernew.dev"><img alt="Live site" src="https://img.shields.io/website?url=https%3A%2F%2Fhackernew.dev&label=hackernew.dev&style=flat-square"></a>
</p>

Hacker News is a good place to read, but its page is plain and has no way to save a
story across devices. HackerNew is a client for the same content: it reads the public
[Hacker News API](https://github.com/HackerNews/API) in your browser and shows the top, new, ask,
show and job feeds with threaded comments. It is an independent project, not affiliated with
Hacker News or Y Combinator.

![The HackerNew front page in light mode, listing top stories with points, author, age and comment count](assets/screenshots/home.png)

It reads only: you cannot post, vote or comment here. Bookmarks and reading history live in your
browser, and sync to your account if you sign in.

## Try it

Open [hackernew.dev](https://hackernew.dev). Press `?` for the keyboard shortcuts and `Ctrl+K`
(`Cmd+K` on macOS) to search.

| Key         | Action              |
| ----------- | ------------------- |
| `j` / `k`   | Next / previous     |
| `o`/`Enter` | Open the story link |
| `c`         | Open the comments   |
| `b`         | Toggle the bookmark |
| `Esc`       | Go back             |

## What you get

- Top, new, ask, show and jobs feeds, story pages with threaded comments, and user profiles.
- Light, dark or system theme, and a comfortable or compact density.
- Search over stories and comments through [HN Search](https://hn.algolia.com/api) (Algolia).
- Bookmarks and read history, kept in the browser. Sign in with GitHub or Google to keep them
  in your own Supabase project and share them across devices.
- A banner when new stories have arrived since the page loaded.
- An RSS feed of the top 30 stories at `/rss.xml`, and an installable offline-capable web app.

## Run your own

You need [bun](https://bun.sh) (`.bun-version` pins the version CI uses).

```sh
git clone https://github.com/meysam81/hackernew.git
cd hackernew
bun install
bun run start
```

Open <http://localhost:3000>. Without any configuration the feeds, comments, search and local
bookmarks all work. Sign-in does not, because it needs a Supabase project.

To build static files for any web host, run `bun run build` and upload `dist/`. The build type-checks
first, so it fails on type errors.

### Turn on sign-in

1. Create a [Supabase](https://supabase.com) project and run `supabase/schema.sql` in its SQL
   editor. It creates the `profiles`, `bookmarks` and `read_stories` tables with row-level
   security, and a trigger that creates a profile on signup.
2. Under Authentication, Providers, enable GitHub and/or Google.
3. Under Authentication, URL Configuration, add your site's `/auth/callback` as a redirect URL, for
   example `http://localhost:3000/auth/callback`.
4. Copy `.env.example` to `.env` and fill in the two values. Both are public: the anon key is meant
   to be shipped to the browser, and row-level security is what protects the data.

| Variable                   | What it is                                    |
| -------------------------- | --------------------------------------------- |
| `PUBLIC_SUPABASE_URL`      | Your project URL, `https://<ref>.supabase.co` |
| `PUBLIC_SUPABASE_ANON_KEY` | Your project's anon (publishable) key         |

The values are read at build time, so rebuild after changing them. The repository's GitHub Actions
workflow reads the same two names from repository secrets when it deploys to GitHub Pages.

## Limits

- The site is static and fetches everything in the browser, so it shows nothing with JavaScript
  turned off.
- `supabase/functions/` holds two edge functions (welcome email and weekly digest). Nothing in the
  app calls them, and they need a `SENDER_API_KEY`: they are not part of the setup above.

## Contributing and security

Bug reports and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) covers the code
layout and the checks. Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md)
describes.

## License

[Apache 2.0](LICENSE).

---

If HackerNew makes your Hacker News reading nicer, a [star](https://github.com/meysam81/hackernew)
helps other people find it.
