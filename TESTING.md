# Proving the release pipeline

This repository is a throwaway Gesso desktop app, scaffolded from the
Electrobun template to prove one thing: that a tag becomes a signed,
notarized release, and that an installed copy updates itself to the
next one. Delete the repository when it has done that.

It has to be **public**: an installed app downloads its updates from
`/releases/latest/download` without signing in, which GitHub serves
only for a public repository. Public also makes the Actions minutes
free, macOS included.

## 1. Credentials (once)

The same Apple credentials Mockz uses, under the names this workflow
reads. GitHub never shows a secret again, so they come from the
original files, not from Mockz's settings.

| Here                         | Kind     | Mockz's name                 | Value                                         |
| ---------------------------- | -------- | ---------------------------- | --------------------------------------------- |
| `MACOS_CERTIFICATE_P12`      | secret   | `MAC_CERTIFICATE_P12`        | the Developer ID Application `.p12`, base64   |
| `MACOS_CERTIFICATE_PASSWORD` | secret   | `MAC_CERTIFICATE_PASSWORD`   | its export password                           |
| `APPLE_API_KEY_P8`           | secret   | `APPLE_API_KEY_P8`           | the whole `AuthKey_<id>.p8` text              |
| `APPLE_API_KEY_ID`           | variable | `ELECTROBUN_APPLEAPIKEY`     | that key's ID                                 |
| `APPLE_API_ISSUER_ID`        | variable | `ELECTROBUN_APPLEAPIISSUER`  | the Issuer ID                                 |
| `ALLOW_UNSIGNED`             | variable | (none)                       | `windows`, since there is no Windows signing  |

From a terminal, with the files at hand:

```sh
R=kevinpbaker/gesso-release-check
base64 -i DeveloperID.p12 | gh secret set MACOS_CERTIFICATE_P12 -R $R
gh secret set MACOS_CERTIFICATE_PASSWORD -R $R        # prompts for it
gh secret set APPLE_API_KEY_P8 -R $R < AuthKey_XXXXXXXXXX.p8
gh variable set APPLE_API_KEY_ID -R $R --body XXXXXXXXXX
gh variable set APPLE_API_ISSUER_ID -R $R --body <issuer-uuid>
gh variable set ALLOW_UNSIGNED -R $R --body windows
```

`ELECTROBUN_DEVELOPER_ID` and `ELECTROBUN_TEAMID` are not needed: the
workflow reads the identity out of the certificate.

## 2. Dry run, no tag

Actions, **Release**, Run workflow (or
`gh workflow run release.yml -R kevinpbaker/gesso-release-check`).
It builds on six runners and publishes nothing.

Passes when every build is green and the macOS build's **Check the
signature (macOS)** step ran (not skipped): that step is `codesign
--verify`, a Developer ID authority, `stapler validate` and `spctl
--assess`, so green there means signed, notarized and stapled.

## 3. First release, v0.0.1

```sh
git tag v0.0.1 && git push origin v0.0.1
```

Wait for **Release**, then open the draft under Releases. Expect two DMGs (Apple silicon and Intel),
two Windows setup zips, two Linux `.tar.gz`, the `stable-*-update.json`
files, `.tar.zst` archives, `SHA256SUMS`. Press **Publish**.

Install it:

- **Mac**: open `macos-arm64-gesso-release-check.dmg`, drag the app to
  Applications, open it. No "unidentified developer" or "damaged"
  dialog is the pass.
- **Linux**: unpack `linux-x64-…-Setup.tar.gz` and run the installer.
- **Windows** (if you have one to hand): SmartScreen will warn, since
  it is unsigned; the update itself should still work.

## 4. The update, v0.0.2

Change `version: '0.0.1'` to `'0.0.2'` in `electrobun.config.ts`,
commit, then:

```sh
git tag v0.0.2 && git push origin main v0.0.2
```

Publish the draft. Then quit and reopen the installed 0.0.1. About ten
seconds after launch a dialog says **gesso-release-check 0.0.2 is
ready… You have 0.0.1.** Press Restart now; the app comes back as
0.0.2. On a Mac that also proves the same-team check accepted the
update. This release is also the first with a `.patch`, so the
download should be small.

## If something fails

RELEASING.md lists the parts never run before. The run's log is what
to send back.
