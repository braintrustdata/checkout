# braintrustdata/checkout

Braintrust's fork of [WarpBuilds/checkout](https://github.com/WarpBuilds/checkout), which is a fork of `actions/checkout`.

- `main` mirrors WarpBuilds/checkout `main`. Do not commit Braintrust changes to it.
- Keep every Braintrust change on the `braintrust` branch, as commits on top of upstream `main`.
- To pick up upstream changes, rebase `braintrust` onto the latest upstream `main` instead of merging. Then rebuild `dist/` with `npm run build`, run `npm test`, and force-push.
- Before you force-push, tag the old tip (`git tag braintrust-<YYYYMMDD> origin/braintrust && git push origin braintrust-<YYYYMMDD>`) so the SHAs that consumers still pin stay reachable.
- After you push, pin consumers to the new full SHA: `braintrustdata/traced-checkout`, `braintrustdata/blobless-sparse-checkout`, and `braintrustdata/braintrust`.
- Do not add dependencies to the JavaScript action.
- The upstream workflows fail here because the org requires actions pinned to full SHAs, so run `npm run build`, `npm run format-check`, `npm run lint`, and `npm test` locally (Node 24).
