# BerzEpic fork of axiom/collections for Maxbot

Upstream: https://github.com/johnnymast/collections (MIT, see LICENSE). Base commit: `2dfcce097beb76a1dc9f48c6e6eaee2be93e8e7e`.
`master` mirrors upstream. Maxbot releases are tags on the `maxbot` branch, used by BerzEpic/rivescript-php (`axiom/rivescript`) and the Maxbot WhatsApp connector (CONN-02, BerzEpic/maxbot-chatbot-builder#114).

## Changes from upstream (tag v1.0.0)
PHP 8.1–8.4 compatibility, as previously re-applied after every install by `tools/release/patch-rivescript-runtime.cjs` (maxbot-whatsapp-addon PR #46):
- `#[\ReturnTypeWillChange]` on the `ArrayAccess`, `Countable` and `IteratorAggregate` methods of `Collection` (6 methods), so PHP 8.1+ emits no deprecations.
- Explicitly nullable callbacks in `Collection::sort()` and `sortByKey()` (implicit nullability is deprecated in PHP 8.4).

No behavioural change.
