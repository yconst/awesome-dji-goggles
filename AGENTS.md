# Directory editing rules

## README format

Keep the title and introduction first, then Contents, the software categories and Contributing. Use bullets only for navigation in Contents. Group its links by reader goal. Link every category once in Contents. Open with one or two sentences about what pilots can do. Place badge explanations in a GitHub note after Contents.

Every software category must use a level-two heading and exactly one GitHub Markdown table. Introduce the use case in a short paragraph. Wrap the table in a closed `<details>` block with an action-oriented `<summary>`. Keep headings outside so links work. Use this exact header, column order and separator in every category, even for one project.

```markdown
## Category name

Describe the use case.

<details>
<summary>Explore these tools</summary>

| Project | Goggles | Description |
| --- | --- | --- |
| [Project name](https://example.org/) | ![Goggles 3](badges/g3.svg) | Describe the feature and any limits. |

</details>
```

- **Project** starts with a link to the official project, repository or release. Optionally add a verified license family or pricing model using `<br><sub>MIT</sub>`.
- **Goggles** uses the local model badges from [the contributor guide](CONTRIBUTING.md#model-badges) with exact model names as alt text. Separate badges with spaces. Colors identify models only. Keep the guide and SVG files in sync. Include relevant firmware in backticks. Use “File-based” for offline tools and “revision unspecified” when the source omits the revision.
- **Description** explains the feature, prerequisites and limitations. For video tools, make the direction clear. Use the local status badges documented in CONTRIBUTING.md at the start of descriptions. Bold untested warnings and disclose conflicting evidence. Never assume stable status.
- Keep each row on one line. Escape literal pipes. Leave a blank line before and after the table.
- Group models only when features and support status match. Split rows when they differ. Keep each project in its primary category.
- Short introductions and source notes may appear as paragraphs outside the table. Never put software entries in prose, bullets or numbered lists.

## Compatibility and review

Verify model and feature claims against upstream documentation or release notes. Link any additional evidence. Distinguish FPV Goggles V2 from Goggles 2. Preserve firmware strings exactly. Never infer support from a related model or a different feature. Change the review date only after a compatibility review.

Before submitting, check every category against the template, verify all rows have three cells and a project link, check Contents links and run `git diff --check`. Preserve existing sources and restrictions during formatting changes.
