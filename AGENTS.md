# General directives

- Titles, both for the site and the tools, should be lowercase.
- Work on feature branches, never directly on `main`.
- Commit frequently and atomically: each commit is one logical change.

# Tools

- Style tools with the blog's tokens (`--paper`, `--ink`, `--accent`, …) and `site/tools.css`; never hard-code a palette or font.
- `site/blog.css` mirrors `baggiponte/blog`'s `src/styles/global.css`: refresh it from there, don't restyle it here.

# Code

- Write relative imports with their `.ts` extension; Node runs the build script and the unit tests without a bundler.
- Fix lint errors rather than silencing them; an `oxlint-disable` needs a reason that says why the rule doesn't apply.
- Test behaviour, not the renderer restating itself: a test must be able to fail when the code is wrong.
