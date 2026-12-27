# Contributing to Glasgow Based

## Add an organisation

1. Copy `_templates/organisation.md` to `_organisations/` and rename it using a lowercase kebab-case organisation identifier.
2. Complete the YAML front matter and add a short, factual overview in the Markdown body.
3. Preview the site and verify the profile, directory entry and JSON output.

Only create a page for an organisation with confirmed public information. Use `null` for unknown scalar values and `[]` for unknown arrays. Do not add placeholder organisations.

## Edit an organisation

Edit the organisation's Markdown file in `_organisations/`. The filename is a stable identifier and should not change when organisation names change. Pages and directory/category lists are generated from the front matter and Markdown body.

## Metadata schema

- `org_id`: stable lowercase kebab-case identifier
- `title`: public organisation name
- `website`: public website URL or `null`
- `type`: organisation type, such as `company` or `university`
- `stage`: such as `startup` or `scaleup`
- `location`: `address`, `postcode`, `city` and `country`
- `sectors`: lowercase kebab-case sector labels
- `capabilities`: lowercase kebab-case capability labels
- `needs`: internal research metadata
- `relationships`: internal research metadata
- `sources`: public source URLs and access dates
- `last_reviewed`: review date or `null`

`needs` and `relationships` are excluded from generated public pages and `organisations.json`.

## Naming and category pages

Use lowercase kebab-case filenames and metadata values. Human-readable page labels are derived automatically, with common acronyms preserved.

The organisation directory and JSON file read `site.organisations` automatically. Startups include organisations with `stage: startup` or `stage: scaleup`. Universities include organisations with `type: university`.

## Preview locally

From the repository root, install Jekyll if needed and run:

```sh
jekyll serve
```

GitHub Pages-compatible dependency management can also use Bundler:

```sh
bundle exec jekyll serve
```

Open the local URL printed by Jekyll. Jekyll will rebuild after file changes.

## Publishing

GitHub Pages builds the repository with Jekyll. Commit changes to the development branch and merge or publish through the repository's existing GitHub Pages deployment process. Do not add a `.nojekyll` file: it disables Jekyll processing.
