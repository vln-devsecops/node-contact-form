# Design notes

Why this code is shaped the way it is. Each document describes the **current** design and the
reasoning behind it, not the history of how it got there.

The [root README](../README.md) covers what the packages are, how to build them and how they are
released. These documents cover the decisions.

| Document | Covers |
| --- | --- |
| [`architecture.md`](architecture.md) | Why this is a separate repo, and how the three repos divide the work |
| [`lambda-design.md`](lambda-design.md) | Storage schema, the shared repository layer, auth, and the spam-box rule |
| [`ui-component-design.md`](ui-component-design.md) | Why the React component is deliberately dumb, and the reCAPTCHA hazards it guards |

Consumer-side decisions — what a site chooses to do with this, how it wires the pieces together —
are documented by the consumer. For vlinder.ca that is
[`doc/contact-form.md`](https://github.com/VlinderSoftware/vlinder.ca/blob/dev/doc/contact-form.md).
