<div align="center">

<a href="https://github.com/Sovra-AI/SovraHarness"><img src="https://raw.githubusercontent.com/Sovra-AI/SovraHarness/main/crates/sovra-ui/assets/branding/sovra-logo.svg" alt="Sovra logo" width="72"></a>

<h1>sovra-installer-ci</h1>

<p><strong>Public GitHub Actions that build and mirror the <a href="https://github.com/Sovra-AI/SovraHarness">SovraHarness</a> installers<br>for macOS, Windows and Linux.</strong></p>

<p>
  <a href="https://github.com/Sovra-AI/sovra-installer-ci/actions/workflows/mirror.yml"><img alt="Mirror latest release" src="https://github.com/Sovra-AI/sovra-installer-ci/actions/workflows/mirror.yml/badge.svg"></a>
  <a href="https://github.com/Sovra-AI/sovra-installer-ci/actions/workflows/package.yml"><img alt="Package installers" src="https://github.com/Sovra-AI/sovra-installer-ci/actions/workflows/package.yml/badge.svg"></a>
  <a href="https://github.com/Sovra-AI/sovra-installer-ci/releases/latest"><img alt="Latest installers" src="https://img.shields.io/github/v/release/Sovra-AI/sovra-installer-ci?label=installers&color=7c3aed"></a>
</p>

<p>
  <a href="https://github.com/Sovra-AI/sovra-installer-ci/releases/latest"><b>Download the latest installers</b></a> ·
  <a href="#workflows">Workflows</a> ·
  <a href="#run-a-build">Run a build</a>
</p>

<img src=".github/readme/release.png" alt="The latest release of this repository with the macOS .pkg, Windows Setup .exe and Linux AppImage installers" width="860">

</div>

## Download

<table>
  <tr><th align="left">System</th><th align="left">Installer</th></tr>
  <tr><td>macOS (Apple Silicon)</td><td><a href="https://github.com/Sovra-AI/sovra-installer-ci/releases/latest/download/SovraHarness-osx-Setup.pkg"><code>SovraHarness-osx-Setup.pkg</code></a></td></tr>
  <tr><td>Windows</td><td><a href="https://github.com/Sovra-AI/sovra-installer-ci/releases/latest/download/SovraHarness-win-Setup.exe"><code>SovraHarness-win-Setup.exe</code></a></td></tr>
  <tr><td>Linux</td><td><a href="https://github.com/Sovra-AI/sovra-installer-ci/releases/latest/download/SovraHarness.AppImage"><code>SovraHarness.AppImage</code></a></td></tr>
</table>

The download site links directly to the official
[SovraHarness release](https://github.com/Sovra-AI/SovraHarness/releases/latest). The links
above are a mirror of it and stay available.

## Workflows

<table>
  <tr><th align="left">Workflow</th><th align="left">When it runs</th><th align="left">What it does</th></tr>
  <tr>
    <td><a href=".github/workflows/mirror.yml"><b>Mirror latest release</b></a></td>
    <td>Twice an hour, or by hand</td>
    <td>Checks the public SovraHarness releases and copies the three installers here. It publishes a draft once all three are uploaded and resumes an interrupted draft on the next run. It reads releases with the workflow's own GitHub token.</td>
  </tr>
  <tr>
    <td><a href=".github/workflows/package.yml"><b>Package installers</b></a></td>
    <td>By hand, for a tag</td>
    <td>Checks out <code>Sovra-AI/SovraHarness</code> at that tag, builds it on GitHub's runners, packs Velopack installers, and uploads them to that repository's GitHub Release.</td>
  </tr>
</table>

Source never lives in this repository.

## Run a build

**Actions → Package installers → Run workflow**, then enter a SovraHarness tag such as
`v0.9.0`.

Required secret: `SOVRA_BUILD_TOKEN`, a token with `repo` access to SovraHarness.
