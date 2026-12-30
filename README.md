# Eksempelby Cykler

An example website from [Devantler Tech](https://devantler.tech/websites/). The bike shop doesn't exist, but the
website is built the way we build one for a customer: Danish and English, prices, opening hours, news, contact and a
page about privacy.

It is made from the website starter in
[application-template](https://github.com/devantler-tech/application-template). Search engines are asked to leave it out.

## See it on your computer

Use the Node version in `.node-version`.

```sh
npm ci
npm run dev
```

## Change it

- The words are in `src/lib/text/da/` and `src/lib/text/en/`, with one file for each page.
- The opening hours are in `src/lib/hours.json`.
- The prices are in `src/lib/pages/Prices.svelte`.
- [The website guide](docs/WEBSITE.md) covers the rest: news, photos, languages and checks.

Run the checks before you open a pull request:

```sh
npm run lint && npm run check && npm test && npm run build && npm run test:browser
```
