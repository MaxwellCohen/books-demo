---
name: books-port-hosting
description: Wire a new Books port repo (MaxwellCohen/<x>-books, branches main + optimized) to Vercel, Netlify and Cloudflare Workers without asking the user for tokens. Use whenever a new port needs hosting, deploy hooks, POSTGRES_URL or CLOUDFLARE_API_TOKEN secrets.
---

# Hosting a new Books port

Never ask the user for Vercel, Netlify, Cloudflare or Postgres credentials. They
said so on 2026-11-30 ("use the same as other libraries … so you do not ask
again"). Everything below reuses access that already exists.

Deploys only ever happen through git: pushes to `main` / `optimized`, deploy
hooks and the Cloudflare GitHub Actions workflow. Never `vercel deploy`,
`netlify deploy` or `wrangler deploy` by hand.

The repo itself must already carry, copied from an existing port such as
`vinext-books` or `marko-books`: `.github/scripts/deploy-gate.mjs` (source:
`books-demo/_deploy-rollout/`), `.github/workflows/{vercel-deploy,netlify-deploy,deploy-cloudflare}.yml`,
`vercel.json` (`git.deploymentEnabled: false` + ignoreCommand), `netlify.toml`
(`ignore = "test -z \"$INCOMING_HOOK_URL\""`), `wrangler.jsonc` and a
`deploy:cloudflare` script. Cloudflare workers: `<x>-books`, `<x>-books-optimized`.

## 1. GitHub secrets: copy from next-books with a sealing workflow

GitHub secrets cannot be read, but a workflow in a repo that has them can
encrypt them to the new repo's public key.

1. `gh api repos/MaxwellCohen/<x>-books/actions/secrets/public-key` → `key` and `key_id`.
2. In a scratch clone of `MaxwellCohen/next-books` (under `~/.cache/books-scratch/`),
   add `.github/workflows/seal-secrets.yml`, commit with `[skip deploy]` and push to main:

   ```yaml
   name: seal-secrets
   on:
     push:
       branches: [main]
       paths: ['.github/workflows/seal-secrets.yml']
   jobs:
     seal:
       runs-on: ubuntu-latest
       steps:
         - run: pip install -q pynacl
         - env:
             CF: ${{ secrets.CLOUDFLARE_API_TOKEN }}
             PG: ${{ secrets.POSTGRES_URL }}
             KEY: <public key from step 1>
           run: |
             python3 - <<'PY'
             import os, base64
             from nacl import public, encoding
             box = public.SealedBox(public.PublicKey(os.environ['KEY'].encode(), encoding.Base64Encoder()))
             for name, var in [('CLOUDFLARE_API_TOKEN', 'CF'), ('POSTGRES_URL', 'PG')]:
                 print('SEALED', name, base64.b64encode(box.encrypt(os.environ[var].encode())).decode())
             PY
   ```

3. When the run finishes, set each sealed value on the new repo (only the
   holder of the new repo's private key, GitHub, can decrypt it):

   ```sh
   gh run view <run-id> -R MaxwellCohen/next-books --log | grep -o 'SEALED [A-Z_]* [A-Za-z0-9+/=]*' |
     while read _ n v; do gh api -X PUT repos/MaxwellCohen/<x>-books/actions/secrets/$n -f encrypted_value="$v" -f key_id=<key_id>; done
   gh variable set CLOUDFLARE_ACCOUNT_ID -R MaxwellCohen/<x>-books -b 5663f61196617f243adfcd6b36b24dcc
   ```

4. `git rm` the workflow, commit with `[skip deploy]`, push. Check `gh secret list -R MaxwellCohen/<x>-books`.

## 2. Vercel and Netlify: delegate to the Mac

The Vercel and Netlify CLIs are logged in on the user's Mac, not on this Linux
box. Use `delegate_task` (call `orchestrator_capabilities` first) with target
`environmentId: "9bef7d0f-d369-4b89-91d5-a5171977e9c5"`, provider `claudeAgent`.
If that environment ID no longer works, list linked environments with
`t3_environment_links` and pick the Mac.

Brief it to mirror `marko-books` exactly (inspect it first) and never print
secrets or hook URLs:

- Vercel projects `<x>-books` (production branch `main`) and `<x>-books-optimized`
  (production branch `optimized`), linked to the repo, framework preset Other,
  Node 24. Copy `POSTGRES_URL` (production + preview) from project `next-books`.
  One deploy hook per project for its branch.
- Netlify sites `<x>-books` (branch `main`) and `<x>-books-max-optimized`
  (branch `optimized`), linked to the repo like marko-books. Copy `POSTGRES_URL`
  from site `next-books`. One build hook per site.
- Repo secrets `VERCEL_DEPLOY_HOOKS` and `NETLIFY_BUILD_HOOKS`, one
  `<branch> <hook-url>` line per branch (`gh secret set` from stdin).
- POST each hook once, wait, and report deployment states and whether `/` and
  `/10145787` return 200 with real books (not the preview catalog).

If a Vercel name is taken, Vercel appends a suffix (e.g. `-eta`, `-tau`); use
the URL it gives and record that in the books-demo README.

## 3. Cloudflare

Pushing to `main` / `optimized` runs `deploy-cloudflare.yml`, which needs the
two secrets from step 1. If the worker needs `POSTGRES_URL` at runtime, the
workflow sets it with `wrangler secret put`.

## 4. Check

Open all six URLs (see the table in `framework-compare/ADDING-A-FRAMEWORK.md`
part 2). Each must show real books and a working `/10145787`.

If a host serves the preview catalog (or `/10145787` is a 404) while
`POSTGRES_URL` is set, check the built server bundle: web-worker builds
(Cloudflare, some Netlify setups) can replace a literal `process.env` with
`{}`. `grep -n POSTGRES_URL dist/server/*.js` shows `{}.POSTGRES_URL` when that
happened; read the variable through `globalThis.process?.env` instead.
