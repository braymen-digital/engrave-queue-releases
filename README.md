# Engrave Queue

Turns Spencer & Stone's school years frame orders into LightBurn files, ready for the laser. Made by Braymen Digital.

## Install on Windows

1. **[Download Engrave Queue for Windows](https://github.com/braymen-digital/engrave-queue-releases/releases/latest/download/EngraveQueue-Setup.exe)**
2. Open the downloaded file. If Windows says *"Windows protected your PC"*, click **More info**, then **Run anyway**. This only happens the first time.
3. It installs straight away. Leave **Open Engrave Queue now** ticked and click **Finish**.
4. Press **Sign in with Shopify** and approve it in the browser.

That's it. There's a shortcut on the desktop and in the Start menu. No admin password is needed.

**Updates:** Engrave Queue checks for a new version when it opens and every few hours. When there is one, it asks, downloads it with a progress bar, and opens again by itself.

## Install on Linux

```bash
curl -fsSL https://github.com/braymen-digital/engrave-queue-releases/releases/latest/download/EngraveQueue-linux-x64.tar.gz | tar xz
./EngraveQueue/install.sh
```

Then open **Engrave Queue** from the app menu (or run `engrave-queue`). Remove it with `./EngraveQueue/install.sh --uninstall`.

## Downloads

Every version is on the [Releases](https://github.com/braymen-digital/engrave-queue-releases/releases) page, with `SHA256SUMS.txt` to check the files. The source code is private.

---

*This repository holds the downloads, the update feed Engrave Queue reads, and the small sign-in page in `docs/` that passes Shopify's reply to the app on your computer.*
