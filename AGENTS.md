# Repository guidance

## Project structure

- This is a Hugo site configured in `hugo.toml`.
- `layouts/index.html` contains the home page template, styles, and client-side search behavior.
- `documents/` is the source collection. Organization folders contain PDFs, `links.yaml`, and, where applicable, `members.yaml`.
- `static/images/` contains organization logos. The template looks for image files whose basename matches the organization folder name.
- `public/` is generated site output. Make source changes in `layouts/`, `documents/`, or `static/`; do not edit generated files by hand.

## Content conventions

- Add external resources to the relevant `links.yaml` as YAML list entries with `title` and `url` fields. Preserve existing entries and follow the file's ordering and quoting style.
- Store PDFs in the corresponding organization's folder and use descriptive filenames.
- Store consortium members in `members.yaml`, grouped alphabetically by initial when the existing structure supports it.
- Add logos under `static/images/` using the exact organization folder name as the filename basename. Supported formats in the template are SVG, WebP, PNG, and JPG.

## Site changes

- Keep the home page responsive and accessible, including keyboard-accessible controls, visible focus states, and reduced-motion support.
- Keep search behavior in sync with any changes to organization cards, documents, links, or member directories.
- Use `hugo` to build the site when a build is requested. Use `hugo server` only when a local preview is requested, and stop it when the preview is no longer needed.