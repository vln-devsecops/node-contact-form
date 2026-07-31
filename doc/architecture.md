# Architecture

A contact form is the same problem on every site: collect a message, keep out most of the spam,
store it, let the owner read it back. This repo exists so that problem is solved once.

## Three repos, three responsibilities

| Repo | Owns |
| --- | --- |
| **`node-contact-form`** (this one) | Application code — the Lambda handlers and the React component |
| **`terraform-modules`** (`modules/aws/contact_form`) | Infrastructure — table, functions, URLs, keys, secret |
| **The consuming site** | Configuration and presentation — which domain, which principals, how it looks |

A site adopting this writes a module call and a component usage. It does not write handlers, IAM
policies or a DynamoDB schema.

The split is by *lifecycle*, not by language. Application code changes when behaviour changes;
infrastructure changes when topology changes; a site's configuration changes when that site changes.
Keeping them in one repo couples three release cadences and forces every consumer to redeploy
infrastructure to pick up a bug fix in a form field.

## Packages

npm workspaces, two published packages under the `@vln-devsecops` scope on GitHub Packages:

- **`@vln-devsecops/contact-form-lambda`** — both Lambda entry points and everything they share
- **`@vln-devsecops/contact-form-ui`** — the React component and its reCAPTCHA hook

The workspace root is private and publishes nothing.

Both are consumed across organisation boundaries, which has a real consequence: **GitHub Packages
requires authentication on every request, including for packages published as public**, and a
workflow's built-in `GITHUB_TOKEN` cannot read packages from another organisation at all. Consumers
need a personal access token with `read:packages`. This is not a misconfiguration to be fixed at the
publishing end; there is no setting that grants cross-org read to an Actions token.

Why the UI package publishes at all — and its sibling `ui-auth` in `node-vlinder-auth` does not — is
covered in the [root README](../README.md#build-and-release), alongside the rest of the build and
release pipeline.

## Infrastructure consumes this at apply time

The Terraform module does not vendor a build artifact. It runs `npm install` for
`@vln-devsecops/contact-form-lambda` at apply time and zips the result, so the version deployed is
whatever the module pins.

That has a consequence worth knowing when debugging a deploy: **the Terraform apply needs npm
registry credentials**, not just the CI job that builds the frontend.

## ESM

Both packages are `"type": "module"`. Relative imports need explicit `.js` extensions:

```ts
export { ContactForm } from './ContactForm.js';   // correct
export { ContactForm } from './ContactForm';      // fails under Node's ESM resolver
```

Bundler-style resolvers — Vite, webpack — tolerate the omission, and so does `tsc`. Node's real ESM
resolver does not. The failure therefore appears only when the package is consumed by something that
loads it through Node rather than a bundler, which means a consumer's test suite is often the first
thing to see it, long after publish.

Check this against the built `dist/` with a real `node -e "import(...)"` before publishing, not
against the source.

`contact-form-ui` currently publishes ESM only, so a consumer that loads it through Node's CJS
resolver (rather than a bundler) cannot `require()` it —
[issue #2](https://github.com/vln-devsecops/node-contact-form/issues/2) tracks publishing both
formats.
