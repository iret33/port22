# port22 support

port22 is an SSH and SFTP app for iPhone and iPad, made by Sayed Abdulla Alalawi.

## Get help

[Open an issue](https://github.com/iret33/port22/issues/new/choose) to ask a question, report a problem or suggest a feature. You need a free GitHub account.

Issues are public. Leave out passwords, private keys, server addresses and usernames, in text and in screenshots.

To report a security problem, follow [SECURITY.md](SECURITY.md) instead.

## Common questions

**I have no server. Can I try the app?**
Yes. Open **Hosts**, then **Terminal playground**. It is a small practice shell that works offline. Type `help` to see its commands.

**What does "Verify server identity" mean?**
Every SSH server has its own key. The first time you connect, port22 shows that key's SHA-256 fingerprint. Compare it with the one from your server's administrator or console, then choose **Trust and connect**.

**port22 says the server key changed.**
The server sent a different key from the one you trusted, so port22 blocked the connection. If you know the key was replaced, edit the host, open **View trusted host key**, choose **Forget key** and connect again. If you don't know why it changed, don't connect.

**My session ended when I switched apps.**
iOS pauses network connections for apps in the background. For long jobs, run `tmux` or `screen` on the server so your work carries on without you.

**I can't reach a server on my own network.**
Open iOS **Settings**, then **Privacy & Security**, then **Local Network**, and turn on port22.

**Which logins work?**
Passwords and private keys in OpenSSH or PEM format. One-time codes and other keyboard-interactive logins are not supported yet.

**How do I remove my data?**
Delete your saved hosts and keys in port22 before you delete the app. The [privacy policy](PRIVACY.md) explains why.
