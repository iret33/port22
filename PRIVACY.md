# port22 privacy policy

Effective December 28, 2026. This policy covers the port22 app for iPhone and iPad, published by Sayed Abdulla Alalawi.

## The short version

port22 does not collect your data. There is no port22 account, no port22 server, no advertising, no analytics and no tracking. What you enter stays on your device and goes only to the servers you choose to connect to.

## What stays on your device

- **Servers you save:** names, addresses, ports, usernames, groups, favorites and when you last connected.
- **Credentials:** passwords, private keys and key passphrases.
- **Trusted servers:** the fingerprint of each server key you approve.
- **Settings:** theme, text size and whether the biometric lock is on.

All of this is kept in the iOS Keychain, marked for this device only. It is not synced through iCloud Keychain. We cannot see it.

port22 does not record your keystrokes or terminal output. Terminal text is held in memory while a session is open and is gone when the session closes.

## What leaves your device

- **Your servers:** when you connect, port22 talks directly to the server you entered. It sends your username and proves your identity with your password or key. Your commands and any files you upload go to that server over an encrypted SSH connection. Nothing passes through us. The people who run that server decide what it logs.
- **Files you share:** a downloaded file goes where you send it from the iOS share sheet. port22 deletes its own temporary copy afterwards.
- **Encrypted iCloud snapshot:** this applies only to versions that include port22 Pro, and only when you press the button for it. It stores your server list and snippets in your own iCloud, encrypted on your device with a passphrase only you know. It leaves out passwords, private keys and trusted fingerprints. We have no access to it.

## Permissions

- **Face ID or Touch ID:** used only to unlock the app when you turn on the biometric lock. iOS does the check, and port22 learns only whether it passed.
- **Local network:** used only to reach servers on your own network.
- **Files:** port22 reads only the files you pick to upload or import.

## Apple and GitHub

The App Store handles downloads and any purchases under Apple's privacy policy. If you have agreed in iOS settings to share analytics with app developers, Apple may give us crash reports and usage figures that do not identify you.

The privacy, support and source code links open pages on GitHub, which has its own privacy policy. Anything you write in a GitHub issue is public, so leave out server addresses, usernames, passwords and keys.

We do not sell data or share it with anyone else.

## Keeping and deleting your data

Your data stays on your device until you delete it. In port22, delete each saved server and key. To remove a trusted fingerprint, edit the server, open **View trusted host key** and choose **Forget key** before you delete that server. iOS can keep Keychain items after an app is removed, so delete these in port22 before you remove the app.

Because we hold none of your data, there is nothing for us to look up, export or erase.

## Children

port22 is a tool for people who manage computers. It is not directed at children, and it collects no data from anyone.

## Changes and contact

If this policy changes, the new version appears on this page with a new date. The page's history shows every earlier version.

For questions, see [Support](SUPPORT.md).
