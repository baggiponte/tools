# tools

Small tools that run in the browser, at <https://tools.baggiponte.com>, dressed like
[baggiponte.com](https://baggiponte.com).

Formatter and preferiresti used to live in their own repositories and subdomains (`formatter.baggiponte.com`,
`preferiresti.baggiponte.com`); both are archived.

`site/blog.css` mirrors `baggiponte/blog`'s `src/styles/global.css` (palette, base styles, header and footer); copy from
there when the blog's look changes.

## Deploy

Production is the Cloudflare Worker `tools`, deployed by Workers Builds on every push to `main`. Its build settings live
in the Cloudflare dashboard:

| setting                      | value                                        |
| ---------------------------- | -------------------------------------------- |
| Git repository               | `baggiponte/tools`, production branch `main` |
| Build command                | `pnpm build`                                 |
| Deploy command               | `pnpm run deploy`                            |
| Root directory               | `/`                                          |
| Build watch paths            | all                                          |
| Non-production branch builds | off (GitHub CI checks PRs)                   |

On GitHub, secret scanning with push protection is enabled, the `main` ruleset blocks deletion and force pushes and
requires signed, linear history (squash merges) plus the `Audit workflows` and `Build and dry-run deploy` checks, and
Workers Builds checks `main`.
