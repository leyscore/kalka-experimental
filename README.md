<p align="center"><img src="images/icon.svg" width="96" alt=""></p>
<h1 align="center">Kalka Experimental</h1>
<p align="center">Kalka, written entirely in <a href="https://github.com/anomalyco/blood">Blood</a>, with its own HTML and CSS engine.</p>

![Kalka Experimental, with a design open](images/editor.png)

[Kalka](https://kalka.design) is a design app whose canvas is real HTML and CSS. The official one is written in Rust.
This is the same app written again in Blood, a very young language, to see how far it goes. It stands beside the
official Kalka and shares nothing with it: you can have both.

**It is an experiment.** Keep a copy of what matters to you, and use [the official Kalka](https://kalka.design) for your work.

## Download

Take the latest file in [Releases](https://github.com/leyscore/kalka-experimental/releases).

| | |
|---|---|
| Mac | Apple processor, macOS 15 or later. Open the archive and move the app to Applications. |
| Windows | 64 bits. The installer, or the archive if you would rather install nothing. The app is not signed for Windows, so SmartScreen warns you the first time. |

The app does not update itself yet: new versions are put here.

## What was tried, and what was not

- The editor, files, exports and prototypes are tried on Linux at each version. On a Mac, the app was opened, looked at and dictated to.
- On Windows, the app was opened on one computer in an earlier version. The installer was only run on a simulated Windows.
- The Build tab opens a site you already have. WordPress was tried on a local site; Shopify, Webflow and GitHub only
  with stand-ins, never a real account. Try it on a copy first.

[Tell us what breaks](https://github.com/leyscore/kalka-experimental/issues).

## Working with others

When you share a document, your computers find each other through public servers (EMQX, HiveMQ, Google, Cloudflare and
Open Relay). They see your internet address, and cannot read the document.

## Licences

This repository holds the files to download, not the source of the app. The engine that draws the pages is open:
[kalka-engine-blood](https://github.com/leyscore/kalka-engine-blood).

The app carries the work of others, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt). Dictation is a separate program,
blood-stt, under the GNU General Public License: its licence and its whole source come with each download.
