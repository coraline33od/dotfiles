# Rebuild this Mac from scratch

Use this page before and after a factory reset. The dotfiles rebuild the tools and their
settings. They do not hold your files, photos, project work or app sign-ins: section 1 covers those.

## 1. Before the reset: save what the dotfiles do not hold

Do every step, then tick it. A reset erases the internal disk.

- [ ] **Projects in `~/.local/projects`**: every repo is pushed. Run this, and the output must be empty:
      `for r in ~/.local/projects/*/; do git -C "$r" status --porcelain 2>/dev/null | head -1; git -C "$r" log --branches --not --remotes --oneline 2>/dev/null | head -1; done`
      Repos with no remote need one, or a copy in iCloud Drive.
- [ ] **Photos**: Photos › Settings › iCloud › iCloud Photos is on, and the upload is finished.
- [ ] **Desktop, Documents, Downloads**: move what you keep to iCloud Drive. Downloads is not synced.
- [ ] **Google Takeout files** of the USP account: in iCloud Drive › `USP-Takeout`, not in Downloads.
- [ ] **1Password**: you know your account password and have your Emergency Kit (you need it to sign in again).
- [ ] **Credentials**: every key, kubeconfig, Talos config and `.env` file is in the 1Password vault
      **Infrastructure**. A script that copies them (paths only, it prints no secrets) was written to
      `~/credentials-to-1password.sh`; run it, and it must end with `Failed: 0`.
- [ ] **This repo**: `chezmoi git status` is clean and `chezmoi git push` is done.
- [ ] **Local changes to tracked files**: `chezmoi status` shows nothing you want to keep. For a file you changed in its app, run `chezmoi re-add <file>` and push.

## 2. After the reset: rebuild

1. Sign in with your Apple Account (iCloud Drive and Photos start to sync).
2. Install the Apple command line tools. In Terminal:
   ```sh
   xcode-select --install
   ```
3. Install chezmoi and apply this repo. The bootstrap script installs Homebrew and every
   package in the Brewfile. It asks for your Mac password once.
   ```sh
   sh -c "$(curl -fsLS get.chezmoi.io)" -- init --apply coraline33od
   ```
4. Open **1Password**, sign in, then turn on Settings › Developer › **Integrate with 1Password CLI**.
5. Apply again, so templates that read 1Password (the WakaTime key, at
   `op://Infrastructure/WakaTime/credential`) are written:
   ```sh
   chezmoi apply
   ```
6. Give the apps their macOS permissions (System Settings › Privacy & Security):
   - **Accessibility**: AeroSpace, Alfred
   - **Screen & System Audio Recording**: Ice
   - **Network extension**: LuLu (only on machines with `~/.private`)
7. Sign in to the App Store, then run `brew bundle --file ~/Brewfile` once in Terminal for the App Store apps (Fantastical, Irvue).
8. Clone the projects you need into `~/.local/projects`. Put each credential file back from the
   1Password vault **Infrastructure** (`op document get "<title>" --vault Infrastructure --out-file <path>`;
   folders come back as `.tar.gz`, so unpack them with `tar -xzf`).

## 3. Settings that are not in the dotfiles yet

Set these by hand after a rebuild, or add them to the repo:

- Keyboard: input source **Brazilian - Pro**.
- Desktop & Dock › Mission Control: turn off "Automatically rearrange Spaces based on most recent use". AeroSpace works best with one macOS Space.
- Hot corners, trackpad gestures, Dock size and position.
- Wallpaper: System Settings › Wallpaper › **Shuffle Aerials** (moving aerial videos that change on a timer).
  Screen Saver: the same Shuffle Aerials, and turn on "Show as wallpaper".

## Self-improvement

When a rebuild step fails or is missing here, fix this page in the same change that fixes the
problem: what broke, why, and the new step.
