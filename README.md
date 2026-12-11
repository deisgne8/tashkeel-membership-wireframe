# Tashkeel Membership

Responsive membership website with category filters, package details, application steps, and appointment enquiries.

## Preview

Run `python3 -m http.server 8080` from this directory, then open http://localhost:8080.

## GitHub Pages

Published from the root of the `main` branch at https://deisgne8.github.io/tashkeel-membership-wireframe/.

## Form behaviour

Applications and appointment requests are not connected to a submission service. Completion screens explain this and provide the membership contact email. Saved application drafts use browser session storage. Selected document filenames are retained; files are not uploaded.

Images are embedded in `index.html`, so no asset server or build step is required. Membership rates and eligibility should be confirmed with Tashkeel before production use.

## Content sources and provisional terms

See [CONTENT-SOURCES.md](CONTENT-SOURCES.md) for the two supplied Word documents and the selected versions of conflicting details. The site includes all documented Clay tier rates, Social and parent membership prices, proposed benefits, and pending customer terms. Provisional rates are labelled in cards, details, applications and summaries.
