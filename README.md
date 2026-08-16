# Gene Editing — public site

The privacy policy for the Gene Editing app, and a one-page landing page.

This repository is **public on purpose**, and deliberately contains nothing but
these two pages. Apple and Google both require a privacy policy at a publicly
reachable URL, and GitHub Pages only serves public repositories on the free
plan — so the policy lives here rather than in the app repository, which stays
private.

## Publishing

One time only:

```bash
git push -u origin main
```

Then on github.com, in this repository:

**Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**

A minute later the pages are live at:

```
https://rebornpharm.github.io/gene-editing-site/privacy.html
```

Note the lowercase: GitHub Pages serves from the lowercased account name, even
though the account is written `Rebornpharm`. Both spellings resolve, but use the
lowercase one in the store listings.

The remote points at the **Rebornpharm** account, which is the one git is
already authenticated as on this machine, and the one that matches the support
address in the policy. To publish under `John2025-1` instead, clear the stored
credential first:

Note: macOS uses zsh, which does **not** treat `#` as a comment on the command
line. Never paste a command with a trailing comment — git will read the comment
words as branch names and fail with "src refspec ... does not match any".

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential-osxkeychain erase
git remote set-url origin https://github.com/John2025-1/gene-editing-site.git
git push -u origin main
```

The push then prompts for a login. If no prompt appears, GitHub no longer
accepts account passwords over HTTPS: create a token at
Settings → Developer settings → Personal access tokens → Fine-grained, give it
Contents: Read and write on this repository, and paste it as the password.

That URL goes in three places:

1. `PRIVACY_POLICY_URL` in the app's `constants/about.ts` — until it is set, the
   About screen hides its "view on the web" button rather than shipping a link
   that 404s
2. App Store Connect → App Privacy → Privacy Policy URL
3. Play Console → Policy → App content → Privacy policy

## Updating the policy

Do not edit `privacy.html` here. It is generated from `constants/policy.ts` in
the app repository, which is also the source for the copy shown inside the app —
editing one and not the other is how a policy ends up contradicting itself.

From the app project:

```bash
npm run privacy -- ../../gene-editing-site
```

then commit and push from this folder. A test in the app repository
(`__tests__/policy.test.ts`) fails if the generated page and the in-app screen
drift apart.

## Why `.nojekyll`

GitHub Pages runs files through Jekyll by default, which ignores paths beginning
with an underscore and can rewrite HTML unexpectedly. The empty `.nojekyll` file
turns that off and serves the files exactly as they are.
