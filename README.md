# crayonknights

The public support and privacy site for **Crayon Knights: Doodle Defense**, served by
GitHub Pages from `docs/` on `main`.

```
https://ivnsjdev.github.io/crayonknights/            landing page
https://ivnsjdev.github.io/crayonknights/privacy/    privacy policy — App Store Connect, App Information
https://ivnsjdev.github.io/crayonknights/support/    support and FAQ — App Store Connect, version page
```

Every URL ends in a trailing slash, because `privacy/index.md` is served at `/privacy/`
and a request without the slash may 404. Both URLs are also compiled into the app, in
`App/ColorDefense/SupportContact.swift` in the `color-defense` repo, where Guideline
5.1.1(i) requires the policy to be reachable from inside it — so once a build ships
carrying one, it must never 404 again.

The pages are written from the app's own source, never from a template: every sentence is
a claim about the binary. Re-verify them whenever Crayon Knights gains an SDK, a
permission, a stored key, or a change in purchase terms — and before the optional
rewarded ads are switched on, because the policy currently says the ads SDK never starts.
See the `ivan-app-store-pages` skill.
