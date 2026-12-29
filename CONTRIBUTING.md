# Contributing to Awesome DJI Goggles

We welcome new software, compatibility corrections and broken-link reports. Free and paid projects qualify if they have a documented DJI goggles feature. Disclose any affiliation when you submit.

## Suggest a change without editing Markdown

[Open an issue](https://github.com/yconst/awesome-dji-goggles/issues/new) and paste this template. For a correction, include the existing row and what needs to change.

```text
Project and official URL:
Feature and category:
Exact goggles model and firmware:
Aircraft, air unit, operating system or other requirements:
Support status and evidence link:
What you personally tested, if anything:
```

## Submit a pull request

1. Fork the repository and create a branch, or [edit the README on GitHub](https://github.com/yconst/awesome-dji-goggles/edit/main/README.md).
2. Choose the category that best matches the primary use. Simulator video travels into the goggles. A spectator feed travels out of them.
3. Find the category’s `<details>` block and add a row inside its table using the example below. Keep the header **Project | Goggles | Description**. For a new category, follow the expandable template in [AGENTS.md](AGENTS.md) and link it under the relevant goal in Contents.
4. Preview the rendered README. Check that the row has three cells, all badges load and the links open. If working locally, run `git diff --check`.
5. Open a pull request against `main`. Link the release notes, manual or maintainer documentation supporting each model and feature. Explain any conflicting evidence.

## Copy a row

Replace the example name, URL, badge and description with the documented details.

```markdown
| [Example Viewer](https://example.org/) | ![Goggles 3](badges/g3.svg) | Sends live video from the goggles to a Windows PC over USB. |
```

Keep each row on one line. Escape any literal pipe as `\|`. Use the official project page or repository. Avoid affiliate links and unofficial mirrors.

## Model badges

Copy the Markdown from the right column. Use a space between badges when multiple models share the same features and status.

| Model | Markdown |
| --- | --- |
| ![FPV Goggles V1](badges/v1.svg) | `![FPV Goggles V1](badges/v1.svg)` |
| ![FPV Goggles V2](badges/v2.svg) | `![FPV Goggles V2](badges/v2.svg)` |
| ![Goggles 2](badges/g2.svg) | `![Goggles 2](badges/g2.svg)` |
| ![Goggles Integra](badges/integra.svg) | `![Goggles Integra](badges/integra.svg)` |
| ![Goggles 3](badges/g3.svg) | `![Goggles 3](badges/g3.svg)` |
| ![Goggles N3](badges/n3.svg) | `![Goggles N3](badges/n3.svg)` |

## Release status and licensing

Place one badge at the start of the description when the project documents its status. Leave it out if the stage is unknown. A successful build alone does not establish hardware support.

| Stage | Markdown |
| --- | --- |
| ![Stable](badges/stable.svg) | `![Stable](badges/stable.svg)` |
| ![Beta](badges/beta.svg) | `![Beta](badges/beta.svg)` |
| ![Alpha](badges/alpha.svg) | `![Alpha](badges/alpha.svg)` |
| ![Experimental](badges/experimental.svg) | `![Experimental](badges/experimental.svg)` |
| ![Proof of concept](badges/proof-of-concept.svg) | `![Proof of concept](badges/proof-of-concept.svg)` |
| ![Archived](badges/archived.svg) | `![Archived](badges/archived.svg)` |

Add a verified license family or pricing note after the project link, for example `<br><sub>MIT</sub>` or `<br><sub>Commercial</sub>`. Public source alone does not establish an open-source license.

## Compatibility checklist

- Keep FPV Goggles V2 distinct from Goggles 2. Never infer compatibility from a similar name.
- Preserve the exact firmware string in backticks beside the badge. Distinguish a tested version from a required version.
- Split rows when features or support levels differ. Add the relevant stage badge and explicitly mark **Untested** hardware. Color identifies the model only.
- Mention paid features, required hardware and relevant limitations. Distinguish a maintainer report from your own test.
- Use plain text for `File-based` tools or an unspecified revision. For a new model, include a local SVG with a distinct color, readable label and matching alt text. Add it to this guide.

See [AGENTS.md](AGENTS.md) for the full formatting rules. By contributing, you agree to dedicate your contribution under [CC0](LICENSE).
