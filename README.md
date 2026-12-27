# Onur Ergüt

Computer engineering student at Yildiz Technical University. I build websites,
mobile apps and tools for the Mac.

## Published work

**[conv3rt](https://github.com/onurergut/conv3rt)** — native macOS image
converter in Swift and SwiftUI. Reads 60+ formats, writes 19 out of the box and
21 with the optional JPEG XL and AVIF encoders. Its Lossless mode blocks a
conversion with a plain-English reason when the target format cannot preserve
the image, instead of silently degrading it. MIT-licensed, signed and notarized
releases; **0.6.1** is the current version. Start with the [latest
release](https://github.com/onurergut/conv3rt/releases/latest).

**[sw33p](https://github.com/onurergut/sw33p)** — native macOS cleaner for old
developer projects and build caches. Finds `node_modules`, Rust `target/`,
Python virtualenvs and `__pycache__`, Gradle and Xcode build output, and
package-manager caches, but lists a folder only when a project marker proves
what it is; app bundles and symlinked targets are refused. Sizes are allocated
sizes, and everything goes to the Trash unless permanent deletion is confirmed
separately. MIT-licensed, signed and notarized releases; **0.1.0** is the
current version. Start with the [latest
release](https://github.com/onurergut/sw33p/releases/latest).

**[scrib3](https://github.com/onurergut/scrib3)** — native macOS app that turns
video and audio into timed SRT, VTT, or TXT subtitles. Speech recognition runs
on-device through Apple's engine or WhisperKit, so recordings stay on the Mac;
cues are reviewed and edited next to a player before export, and the first use
of a language downloads its model once. MIT-licensed, signed and notarized
releases; **0.1.0** is the current version and needs macOS 26. Start with the
[latest release](https://github.com/onurergut/scrib3/releases/latest).

**[Onur's Orchestration](https://github.com/onurergut/Onurs_Orchestration)** —
self-hosted Python service that runs a task through planning, implementation,
pytest, a bandit scan, review and a documentation update, checking a per-project
budget at every stage. Early prototype.

## Open-source contributions

**[Inquirer.js](https://github.com/SBoudrias/Inquirer.js)** — library for
interactive command-line prompts. The `password` and `number` prompts kept
showing an old validation error after the answer was accepted. Fixed and merged
in [#2619](https://github.com/SBoudrias/Inquirer.js/pull/2619).

**[MDXEditor](https://github.com/mdx-editor/editor)** — Markdown editor
component for React. Hard line breaks became plain newlines when an edited
document was saved as Markdown, so the lines ran together when rendered. Fixed
and merged in [#1040](https://github.com/mdx-editor/editor/pull/1040).

## Stack

Swift/SwiftUI, Python, TypeScript/Next.js, PostgreSQL, Redis, GitHub Actions.

## Contact

- [LinkedIn](https://www.linkedin.com/in/onur-ergut/)
- Bugs and questions: the issue tracker of the project concerned.
