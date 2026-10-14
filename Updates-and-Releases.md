# Updates and Releases

[Português (Brasil)](PT-Atualizacoes-e-Releases) · [Home](Home)

## Checking for updates

Updating is **optional and never automatic**. In the Privacy tab:

- **Check for updates automatically** is **off by default**. **Check now** checks once.
- A check is one HTTPS request to the GitHub Releases of this project. It carries only the app name and version. Nothing else is sent.
- Nothing is downloaded until you click **Download update**, and nothing is installed until you click **Install and restart**.

## What the app verifies

Before an installer can be run, the app checks:

1. its **SHA-256** against the published value, and
2. a **digital signature** that is tied to the version, so an older installer cannot be presented as a newer one.

An installer that does not verify is discarded. Only the installer being installed is kept on disk. The download uses Windows' own HTTPS
stack (no third-party network library), and a test fails if any other code opens a connection.

## Installing a Release by hand

1. Go to the [Releases page](https://github.com/GabrielVianaNunes/Developer-Black-Box/releases) and download
   `Developer-Black-Box_<version>_x64-setup.exe` and `SHA256SUMS.txt`.
2. Compare the hash:

```powershell
(Get-FileHash ".\Developer-Black-Box_<version>_x64-setup.exe" -Algorithm SHA256).Hash.ToLower()
```

3. Run the installer. SmartScreen may warn because the installer is not signed with a Windows code-signing certificate (see
   [Getting Started](Getting-Started)).

The installer keeps using the folder you installed into. After an update, a **What's new** window appears once.

## Versions

The project follows [Semantic Versioning](https://semver.org/). Each version is described in the
[CHANGELOG](https://github.com/GabrielVianaNunes/Developer-Black-Box/blob/main/CHANGELOG.md), and each Release page carries the same notes.

Releases are built by the project's CI from a tagged commit on `main`, and then signed by the maintainer. Publishing a version always
needs the maintainer's explicit decision.

## Old icon after updating?

See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
