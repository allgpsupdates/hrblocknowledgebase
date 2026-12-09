# HR Block Knowledge Base — Mintlify repository

Repository name: `hrblocknowledgebase`

This repository is a Mintlify-ready **starter scaffold** containing:
- `docs.json` with grouped navigation for all 44 supplied page titles.
- `index.mdx` homepage.
- `introduction.mdx` independent-resource and safety statement.
- 44 individual MDX article files, preserving the supplied titles.
- Bing Webmaster verification meta tag configured under `seo.metatags`.

## Important content and brand notice

This is an independent informational resource. It is not affiliated with, authorized by, sponsored by, or endorsed by H&R Block. Do not use H&R Block logos or branding in a way that implies official status. Publish only on a domain/subdomain you are authorized to use.

The 44 MDX files are structured starter drafts with topic-specific guidance and safety notes. They are **not yet the requested 1,000–1,500-word finished articles**. Each should be researched, expanded, fact-checked against current official product documentation, and reviewed before publication. In particular, code-like activation URL paths in supplied titles are not verified as current official routes; do not direct readers to them unless confirmed on the official provider website.

## Deploy with Mintlify

1. Create a GitHub repository named `hrblocknowledgebase`.
2. Upload the contents of this folder to the repository root.
3. In Mintlify, create a project and connect the GitHub repository.
4. Select the `main` branch.
5. Mintlify should detect the root `docs.json` and build the site.
6. In the Mintlify dashboard, check the assigned default domain. The requested `hrblocknowledgebase.mintlify.app` is not guaranteed until Mintlify confirms that subdomain is available and assigns it.
7. After deployment, inspect the page source and confirm the Bing verification tag appears in the document `<head>`.
8. Complete verification in Bing Webmaster Tools.

## Bing verification

`docs.json` includes:

```json
"seo": {
  "metatags": {
    "msvalidate.01": "0C930A4ADBB0E8FA189A9C17547982BF"
  }
}
```

Mintlify's `seo.metatags` configuration is used for site metadata. After deployment, verify that the rendered HTML contains:

```html
<meta name="msvalidate.01" content="0C930A4ADBB0E8FA189A9C17547982BF" />
```

If it does not appear in the rendered `<head>`, use Mintlify's current dashboard-supported custom metadata/head setting or contact Mintlify support rather than adding an unsupported configuration key.

## Local preview

Install the Mintlify CLI according to current Mintlify instructions, then run:

```bash
mint dev
```

Validate the configuration with:

```bash
mint validate
```

## Structure

```text
hrblocknowledgebase/
├── docs.json
├── index.mdx
├── introduction.mdx
├── downloads/
├── installation/
├── activation/
├── account/
└── activation-reference/
```
