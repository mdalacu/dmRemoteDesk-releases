# dmRemoteDesk - releases

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/mdalacu)

**dmRemoteDesk** is remote desktop and device management on a server of your own, by **Dalacu Marius** - [sites.google.com/site/dmsimpleapps](https://sites.google.com/site/dmsimpleapps).

- **The server** holds accounts, rights and the list of computers, and brings viewers and computers together.
- **The agent** runs on each controlled computer, Linux or Windows: desktop, terminal, files, sound, inventory, power.
- **The viewer** is dmTerm, a program of its own by the same author, which is not public yet. `dmrdctl`, a command line, is in the packages here: it manages everything, has terminals and files, and shows no desktop.

This repository holds the **released binaries** only. dmRemoteDesk is proprietary freeware: free to use, see [LICENSE.txt](LICENSE.txt). The libraries it is built with are named, with their licences, in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

**[The newest version](https://github.com/mdalacu/dmRemoteDesk-releases/releases/latest)**, with what is new and the checksums.

## What is in a release

| File | For |
|---|---|
| `dmrdserver_VERSION_amd64.deb` | the server, Debian or Ubuntu, 64 bit; it brings the agents of its version |
| `dmrdagent_VERSION_amd64.deb` | a computer with Debian or Ubuntu |
| `dmrdagent-VERSION-windows-x64.zip` | a computer with Windows 10 or 11, 64 bit |
| `dmrdctl.exe` | the command line on Windows |
| `dmrdserver.deb`, `dmrdserver.manifest` | the same server with its signed manifest: what dmTerm fetches to renew a server |
| `INSTALL.md` | how to begin |
| `SHA256SUMS` | the checksum of each file |

## Signed
Server and agents take an update only when the maker signed it, whoever handed it to them. The public key is built into them:

```
37e1b0d8b7a843c05839a292c3958da934aa68a1dd6dc41742032e417ec45ba0
```

The programs carry no Windows signature, so Windows may warn. Compare the checksum before you say yes.

## Good to know
This is young software of one author. Nobody from outside has examined its security yet. Put it where you would put any other program that can control your computers, keep backups of the server, and read `INSTALL.md` first.

## Reporting a problem
Open an [issue](https://github.com/mdalacu/dmRemoteDesk-releases/issues) with the version (`dmrdserver --version`, `dmrdagent --version`), the system, and what you did. Logs can hold names and addresses of your computers: look through them before you post them. A hole in the security: not as an issue, by "Report a vulnerability" on the page "Security".

## Support

dmRemoteDesk is free, at home and at work, with nothing kept back. If it saves you time, you can buy me a coffee. It helps me keep working on it. Thank you!

<a href="https://buymeacoffee.com/mdalacu"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black&style=for-the-badge"></a>
