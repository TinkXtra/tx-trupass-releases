# TX TruPass — releases

Finished builds of **TX TruPass**, the authenticator app by Tink Xtra (sign-in codes, passkeys,
phishing checks). The app's **Updates** page reads the newest release here, tells you when a new
version is out, and downloads it into your Downloads folder. It never installs anything by itself.

Each release has:

- `update.json`: the release notice (version, notes, files). It is **signed with Tink Xtra's release
  key**; TX TruPass refuses a notice that is not signed with it, so a changed notice or a
  look-alike page cannot push a fake update.
- `files/<version>/TX-TruPass-Windows-Setup-<version>.exe`: the Windows setup. TX TruPass checks its
  size and SHA-256 (both in the signed notice) before it says the download is good.

Nothing here is a secret: the release key itself never leaves the owner's computer.

Support: support@tinkextra.com
