# Contributing

This repository is a design proposal, not a codebase. Contributions that help most:

- **Corrections with sources.** If a claim about AOSP, MediaStore, or an existing app is wrong or out of date, open an issue or pull request citing the source (AOSP source link, official documentation, or the app's own listing).
- **Design critique.** Weaknesses in the expiration model, UX, privacy analysis, or alternatives are welcome — especially from people who work on SystemUI, MediaProvider, or gallery apps.
- **Prior art.** Links to existing feature requests, ROM features, or OEM implementations not covered in [research/existing-implementations.md](research/existing-implementations.md).
- **Prototype work.** If you build a proof of concept (for example in a SystemUI fork), open an issue first so the approach can be discussed against [the RFC](proposals/temporary-screenshot-storage.md).

## Ground rules

- Distinguish verified facts from inference, and cite sources for claims about existing software.
- Do not present conceptual mockups or proposed behavior as existing Android functionality.
- Keep the proposal honest about limitations: ordinary file deletion is not secure erasure, and expiration timing based on idle maintenance is approximate.
- Be respectful; this is a volunteer proposal with no maintainer mandate from the Android project.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
