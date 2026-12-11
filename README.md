# Tashkeel Membership

Responsive membership website with category filters, package details, application steps, and appointment enquiries.

## Preview

Run `python3 -m http.server 8080` from this directory, then open http://localhost:8080.

## GitHub Pages

Published from the root of the `main` branch at https://deisgne8.github.io/tashkeel-membership-wireframe/.

## Form behaviour

Applications and appointment requests are not connected to a submission service. Completion screens explain this and provide the membership contact email. Saved application drafts use browser session storage. Selected document filenames are retained; files are not uploaded.

Images are embedded in `index.html`, so no asset server or build step is required. Membership rates and eligibility should be confirmed with Tashkeel before production use.
