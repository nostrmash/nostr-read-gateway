# Contributing

Issues and pull requests are welcome. This repository does not require NostrMash Core or SmartFlowSocial.

1. Use Node.js 22 or newer and pnpm 12.21.0.
2. Run `pnpm install`.
3. Run `pnpm validate` before opening a pull request.
4. Do not commit `.dev.vars`, tokens, or Cloudflare credentials.
5. Use a GitHub noreply address for commits.

The Unlicense applies to contributions. There is no contributor license agreement.

Report vulnerabilities the way [SECURITY.md](SECURITY.md) describes.

## Releases

Open PRs against `main`. GitHub requires the format, lint, typecheck, unit
tests and isolated Wrangler dry-run check to pass. Merging a PR does not
publish a release or deploy a Worker.

For a qualified change, update `package.json` and `CHANGELOG.md` in the
release PR. After the merged commit passes CI on `main`, publish a GitHub
release with a matching `vMAJOR.MINOR.PATCH` tag and an explicit commit
(`gh release create vMAJOR.MINOR.PATCH --target <qualified-sha> --notes-file <notes>`).
Mark experimental versions as prereleases. This repository distributes source
for standalone installations. Each operator controls deployment and rollback
in their own Cloudflare account. See the README for install and recovery.
