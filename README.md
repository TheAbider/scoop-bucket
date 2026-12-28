<p align="center">
  <img src=".github/assets/banner.png" alt="Scoop Bucket" width="100%">
</p>
<p align="center">
  <strong>Add it once, and Scoop does the rest.</strong>
</p>
<p align="center">
  My Windows tools for <a href="https://scoop.sh">Scoop</a>, the command-line installer for Windows.
</p>
<p align="center">
  <a href="#quick-start">Quick Start</a> &bull;
  <a href="#whats-in-it">What's in It</a> &bull;
  <a href="#check-what-you-got">Check What You Got</a>
</p>
<p align="center">
  <a href="rackstack.json"><img alt="RackStack version in this bucket" src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FTheAbider%2Fscoop-bucket%2Fmain%2Frackstack.json&query=%24.version&label=rackstack&color=6f42c1"></a>
  <img alt="Scoop" src="https://img.shields.io/badge/Scoop-bucket-0078D4">
  <img alt="License MIT" src="https://img.shields.io/badge/license-MIT-green">
</p>

---

## Quick Start

```powershell
scoop bucket add rackstack https://github.com/TheAbider/scoop-bucket
scoop install rackstack
```

To update later:

```powershell
scoop update rackstack
```

New versions land here with every release.

## What's in It

<p align="center">
  <a href="https://github.com/TheAbider/RackStack"><img src=".github/assets/rackstack.png" width="412" alt="RackStack takes a Windows server from bare metal to production, menu by menu."></a>
</p>

**[RackStack](https://github.com/TheAbider/RackStack)** turns bare metal into production-ready Windows Servers: networking, Hyper-V, storage, clusters, and security from one menu. It needs administrator rights and asks for them itself.

## Check What You Got

RackStack's releases are signed, so you can check that your copy is the one GitHub built:

```powershell
$exe = (scoop which rackstack.exe)
gh attestation verify $exe --owner TheAbider
```

## License

MIT. See [LICENSE](LICENSE). The tools have their own licenses; RackStack is MIT too.
