# Old workflows (inactive backup)

These are the workflows used up to v1.3.3. GitHub only runs files directly
inside `.github/workflows/`, so nothing here runs. Replaced by:

- `.github/workflows/ci.yml` (was test.yml + build-*.yml)
- `.github/workflows/release.yml` (was deploy-*.yml)
- `.github/workflows/android.yml` (shared APK build)

To restore one, move it back into `.github/workflows/`. Note: their
`uses: ./.github/workflows/test.yml` / `build-*.yml` references point at the
old paths, so move the files they call back too.
