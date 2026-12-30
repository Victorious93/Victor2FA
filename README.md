<p align="center">
  <img src="metadata/en-US/images/icon.png" width="140" alt="Victor2FA icon">
</p>

<h1 align="center">Victor2FA</h1>

<p align="center"><b>A private 2FA authenticator for Android. Part of the Victorious fleet.</b></p>

<p align="center">
  <a href="https://github.com/Victorious93/Victor2FA/actions/workflows/build-app-workflow.yaml"><img alt="Build" src="https://github.com/Victorious93/Victor2FA/actions/workflows/build-app-workflow.yaml/badge.svg?branch=master"></a>
  <img alt="License: GPLv3" src="https://img.shields.io/badge/license-GPLv3-00E5FF">
  <img alt="Android 6.0+" src="https://img.shields.io/badge/Android-6.0%2B-FF2BD6">
</p>

---

## What it is

Victor2FA is Victorious's own authenticator app. It makes one-time login codes (TOTP and HOTP) for your accounts, keeps them in an encrypted vault on your phone, and works with no account and no cloud.

It is a fork of **[Aegis Authenticator](https://github.com/beemdevelopment/Aegis)** by Beem Development, made into a Victorious fleet app. Aegis does all the hard security work. Victor2FA adds the Victorious look and its own app id.

## What is different from Aegis

| | Aegis | Victor2FA |
|---|---|---|
| App name | Aegis | **Victor2FA** |
| App id | `com.beemdevelopment.aegis` | **`com.victorious.victorauth`** (installs side by side with Aegis) |
| Default theme | Follows the system | **Dark neon** (`#0B0F1A` background, `#00E5FF` cyan, `#FF2BD6` magenta) |
| Icon | Aegis shield | **Victorious hood logo** |

Victor2FA was called VictorAuth until December 2026. The app id still says `victorauth` on purpose: changing it would stop copies that are already installed from updating.

Nothing else changed. The vault encryption, key store, password and biometric unlock, backups and importers are the same code as upstream Aegis. The Java package names are still `com.beemdevelopment.aegis` on purpose, so pulling in upstream updates stays easy.

Victor2FA has no light theme. You can pick Dark (default), AMOLED, System or System (AMOLED) in **Settings > Appearance**. A stored Light choice is treated as Dark, and the System themes always use Dark or AMOLED, never a white background. Only English text ships; the other translations were removed.

## Features (from Aegis)

- Free and open source
- Vault encrypted with AES-256-GCM, unlocked by password (scrypt) or biometrics (Android Keystore)
- Screen capture prevention and tap to reveal
- Works with Google Authenticator style codes: HOTP and TOTP
- Add entries by QR scan, image, or by hand
- Import from other authenticator apps (2FAS, Authy, andOTP, FreeOTP, Google Authenticator, Microsoft Authenticator and more)
- Groups, custom icons, search, custom sorting
- Plain or encrypted export and automatic vault backups

For how the vault is protected, read [docs/vault.md](docs/vault.md). Common questions are in [FAQ.md](FAQ.md).

## Back up and restore

Your codes live only on your phone, so keep an encrypted backup somewhere else. Victor2FA uses Aegis's backup format unchanged, so Victor2FA and Aegis backups open in either app.

**Before you start:** backups are encrypted only when the vault is encrypted. Turn that on in **Settings > Security > Encryption** and set a password. You can also set a separate backup password in **Settings > Security > Backup & Export**.

**Make a backup**

- **One time:** **Settings > Import & Export > Export**, pick **Victor2FA / Aegis (.JSON)**, leave **Encrypt the vault** on, and save the file (for example to a USB stick or your PC).
- **Automatic:** **Settings > Backups > Automatically back up the vault**, then pick a folder. Victor2FA writes an encrypted `aegis-backup` file there after changes (one file, or a set of dated copies, as you choose). Copy that folder off the phone now and then.

**Restore on a new phone**

1. Install Victor2FA and copy your backup file onto the phone.
2. Go to **Settings > Import & Export > Import from file** and pick **Aegis / Victor2FA**.
3. Choose the file and enter the vault or backup password.

How the encryption works: scrypt turns your password into a key, and AES-256-GCM encrypts the vault, so a wrong password or a changed file is refused rather than decrypted. Details are in [docs/vault.md](docs/vault.md). An unencrypted export is possible but stores your 2FA secrets in plain text, so avoid it.

The export file names still start with `aegis-` on purpose: the backup rotation finds old backups by that prefix, and keeping it lets Victor2FA read backups made before this fork.

**Keep a copy on your PC or home server**

Victor2FA has no internet permission, so it never sends anything over the network itself. To keep a copy off the phone, let a sync app move the already-encrypted backup file:

1. Install a folder sync app you trust, such as Syncthing, on the phone and on your PC or home server, and pair them over your home network or your own VPN.
2. Create a folder on the phone that the sync app shares with the PC.
3. In Victor2FA, set **Settings > Backups > Backup location** to that folder.
4. To restore, copy the newest `aegis-backup` file to the new phone and use **Import from file** as above.

The file is encrypted on the phone before the sync app sees it, and your password and keys never leave the phone, so the PC or server only holds a file it cannot read. Keep the vault password strong, because anyone who gets the file can try to guess it.

## Standalone

Victor2FA runs on its own. It does not need any other Victorious app.

## Build

You need JDK 17 or newer and the Android SDK (compileSdk 36).

```bash
git clone https://github.com/Victorious93/Victor2FA.git
cd Victor2FA
./gradlew assembleDebug
```

The debug APK is at `app/build/outputs/apk/debug/app-debug.apk`. The debug build installs as `com.victorious.victorauth.debug` and shows as "Victor2FA Dev".

Run the unit tests with `./gradlew test`. GitHub Actions builds the debug APK on every push and pull request (see `.github/workflows/build-app-workflow.yaml`).

Release builds need your own signing key. This repo does not contain one and does not publish releases.

## Keep up with Aegis (sync from upstream)

```bash
git remote add upstream https://github.com/beemdevelopment/Aegis.git   # once
git fetch upstream
git checkout -b sync/upstream-$(date +%Y%m%d) master
git merge upstream/master
# fix any conflicts (most likely app/build.gradle, strings.xml, colors.xml, themes.xml, icons)
./gradlew assembleDebug
```

Then open a pull request. The files Victor2FA changed are: `app/build.gradle`, `app/src/main/res/values/{colors,strings,themes}.xml`, the launcher icons under `app/src/main/res/mipmap-*`, `app/src/main/res/drawable/{app_icon,ic_aegis_iconx}.png`, `Preferences.java` (default theme), and this README.

## Credit and license

- **Aegis Authenticator** is made by [Beem Development](https://github.com/beemdevelopment/Aegis) and its contributors. All the upstream copyright notices are kept.
- Victor2FA is licensed under the **GNU General Public License v3.0**, the same as Aegis. See [LICENSE](LICENSE).
- The Aegis name and icon belong to their authors. Victor2FA is not made by or endorsed by Beem Development.
- Victorious changes by Victorious (Team Victorious).

## Safety note

An authenticator guards your logins. Keep encrypted backups of your vault somewhere safe, and test restoring one. If you lose the vault and the backup, the codes are gone.

## Security checks

`.github/workflows/security-scan.yml` scans for committed secrets (gitleaks, full git history) and known-vulnerable dependencies (osv-scanner, plus direct Gradle dependencies) on every pull request, on pushes to `master` and weekly. It is report-only: findings show as warnings and in the run summary, with secret values redacted, and never block a merge.

The first scan flagged a high-severity BouncyCastle advisory (fixed in 1.85), so `org.bouncycastle:bcprov-jdk18on` was raised from 1.80 to 1.87.
