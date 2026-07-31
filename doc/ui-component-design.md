# UI component design

`@vln-devsecops/contact-form-ui` exports a controlled `<ContactForm>` component and the
`useRecaptcha(siteKey)` hook it uses.

## Deliberately dumb

The component collects and validates fields, acquires a reCAPTCHA token, and calls
`onSubmit(values, token)`. That is all it does.

It does not know the endpoint, does not make the request, and has no opinion on what happens next.
The consumer owns the network call, its error handling, its retries and its base URL — all things
that vary per site and that a shared component guesses wrong:

```tsx
<ContactForm
  recaptchaSiteKey={RECAPTCHA_SITE_KEY}
  onSubmit={async (values, recaptchaToken) => {
    await fetch(SUBMIT_FUNCTION_URL, {
      method: 'POST',
      headers: { 'content-type': 'application/json', 'x-recaptcha-token': recaptchaToken ?? '' },
      body: JSON.stringify(values),
    });
  }}
/>
```

It ships unstyled beyond structure, taking a `className`. A component that imports a CSS framework
forces that framework on every consumer — see
[issue #3](https://github.com/vln-devsecops/node-contact-form/issues/3) for an optional default
stylesheet, which wouldn't force one either.

`ui-auth` in `node-vlinder-auth` takes the same `onSubmit`-callback-with-no-baked-in-network-code
shape, though its design is not itself approved yet — this repo's choice stands on its own reasoning
above, independent of that.

## reCAPTCHA v3, classic

The hook injects `https://www.google.com/recaptcha/api.js?render=<siteKey>` and calls
`grecaptcha.execute`.

Classic v3, **not** Enterprise. It must match the backend, which verifies through `siteverify`.
Enterprise uses a different script URL and a `grecaptcha.enterprise.*` API and verifies through a GCP
project. Mixing the two produces tokens the backend cannot verify. If referencing another codebase's
reCAPTCHA integration, check which variant it uses before copying.

## Failing reCAPTCHA never blocks the visitor

`execute()` resolves `undefined` rather than rejecting when anything goes wrong — script blocked by
an ad blocker, network failure, invalid key, Google unreachable. The component then calls `onSubmit`
with an undefined token.

The backend treats a missing token as a spam-box entry rather than a rejection (see
[`lambda-design.md`](lambda-design.md)), so a visitor whose browser cannot load a third-party script
still gets their message through, to be reviewed. The alternative — blocking submission — punishes
the visitor for something outside their control and loses the message entirely.

### ⚠️ `grecaptcha.execute` can throw synchronously

The real Google script **throws** rather than returning a rejected promise when the site key is
missing or invalid — `Invalid reCAPTCHA client id`. And `grecaptcha.ready()` invokes its callback
**asynchronously**.

Those two facts combine badly. A throw inside a `new Promise(...)` executor is automatically
converted to a rejection, but this throw happens later, inside an async callback, outside the
executor's synchronous scope. Unguarded, it becomes an uncaught exception and **the promise never
settles at all**.

The visible symptom is the worst possible one: clicking Send does nothing. No error, no network
request, no state change, nothing to see in the UI. Only an uncaught exception in the console
indicates anything happened.

So the call is wrapped:

```ts
grecaptcha.ready(() => {
  try {
    grecaptcha.execute(siteKey, { action }).then(resolve, reject);
  } catch (err) {
    reject(err instanceof Error ? err : new Error(String(err)));
  }
});
```

This is not defensive padding. It is load-bearing, it is not obvious from reading the reCAPTCHA
documentation, and removing it reintroduces a silent hang. A regression test reproduces the exact
shape — async `ready()`, synchronous throw — and fails without the guard.

Configuring a real site key makes the specific trigger go away, but any Google-side hiccup can
produce the same shape.

## No native `required` attributes

Fields use custom validation and deliberately carry no `required` attribute.

The two do not coexist in tests: jsdom intercepts form submission on a native `required` violation
before a custom `onSubmit` handler ever runs, so a test asserting "submitting an empty field shows my
error message" fails while the component works correctly in a browser. Pick one mechanism. This
codebase uses custom validation.
