# Contributing

Thanks for looking. Bugs are welcome as issues, with the page you were on and what you expected.
For a feature, open an issue first: not every idea fits, and it is better to find out before you
write the code.

## Build it

You need [bun](https://bun.sh).

```sh
bun install
bun run start      # dev server on http://localhost:3000
bun run build      # astro check (type check), then the static build in dist/
bun run preview    # serve dist/
```

There is no test suite yet. Before you open a pull request, run `bun run build` and make sure it
passes. The pre-commit hooks (oxlint and prettier, among others) run through
[pre-commit](https://pre-commit.com); the commit-msg hook expects Conventional Commits.

Sign-in needs a Supabase project: see "Turn on sign-in" in the [README](README.md).

## How the code is laid out

[Astro](https://astro.build) renders static pages and [Vue 3](https://vuejs.org) components do
the interactive parts. All data is fetched in the browser. Styling is
[Tailwind CSS v4](https://tailwindcss.com) with design tokens in `src/styles/global.css`.

```text
src/
  pages/        Astro routes: feeds, item/[id], user/[username], auth/, bookmarks, rss.xml.ts
  components/   Vue components (story, comment, search, auth, bookmarks, ui) and Astro layout
  composables/  Shared Vue state: useAuth, useBookmarks, useKeyboard, useSearch, useTheme, ...
  lib/          hn-client.ts (Hacker News API, cached), algolia-client.ts (search), supabase.ts
  layouts/      BaseLayout.astro
supabase/
  schema.sql    Tables and row-level security
  functions/    Edge functions: welcome email, weekly digest (not wired to the app)
```

Without Supabase variables the client is created with placeholder values and
`isSupabaseConfigured()` returns false: keep features that need an account behind that check.

## Pull requests

- Keep a pull request to one change.
- Run `bun run build` before you push.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`).

## License

By contributing you agree that your contribution is licensed under the
[Apache 2.0 license](LICENSE), the license of this project.
