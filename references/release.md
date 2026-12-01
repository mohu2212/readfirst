# Workflow: Release readiness

Goal: an honest go / no-go with the evidence behind it. You check and report; the user decides and ships.

## Checklist
Mark each item Verified / Inferred / Not verified / N/A.

### Build and tests
- [ ] Clean build of the release target succeeds.
- [ ] Full test suite passes; no tests skipped or disabled recently without reason.
- [ ] Lint / static analysis clean, or new warnings explained.

### Version and changelog
- [ ] Version / build number bumped consistently everywhere it lives.
- [ ] Changelog or release notes describe user-visible changes and breaking changes.

### Configuration
- [ ] Release uses production config, not dev/staging endpoints or keys.
- [ ] No debug flags, verbose logging, test accounts or feature flags left on by mistake.
- [ ] No secrets committed (scan the diff since last release).

### Data and compatibility
- [ ] Migrations reviewed, reversible or with a rollback plan, tested on a copy of real data shape.
- [ ] API and stored-data changes are backwards compatible with clients still in the field.

### Platform specifics (as relevant)
- [ ] Mobile: signing, permissions and their usage strings, min/target SDK, store metadata, crash reporting with symbols.
- [ ] Web/backend: env vars set in the target environment, health checks, rate limits, CORS, monitoring and alerts.

### Rollback
- [ ] There is a way back: previous build, feature flag, or migration down path.

## Output
- **Verdict**: Ready / Ready with risks / Not ready.
- Blockers first, then risks, then what you could not verify and how to verify it.
- Never deploy, publish, tag or push as part of this workflow without explicit approval.
