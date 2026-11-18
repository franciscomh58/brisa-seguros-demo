# Contributor notes

Start with the [project README](README.md) and the [web app guide](web/README.md).
Application source and existing tests are under `web/src/`.

For case study or portfolio edits, read the
[case study guide](docs/referencias/guia-caso-de-estudio.md) first. Keep Spanish
and English in `docs/portafolio/` aligned, update `ficha.json`, and validate
chapter summaries and 1600 × 1000 WebP screenshots before committing.
The portfolio owner runs `npm run sync` after these files are published;
do not run it against unpublished local changes expecting them to be imported.

From `web/`, run `npm test -- --watch=false`, `npm run build`,
`node scripts/check-insurance.mjs`, and `node scripts/check-blog.mjs`.

Keep all people, insurers, products, and prices clearly fictional. Do not add
real personal data or imply that demo coverage is an offer. The app has no
backend or form submission.
