# Utter Website

[简体中文](README.md) · [Utter project](https://github.com/AIpRoBuilder/Utter) · [Documentation](https://github.com/AIpRoBuilder/Utter#readme)

This is the static introduction website for Utter. **Utter it. It runs.** Utter turns a request into a running workflow line that learns and reuses what works—reusable, executable workflows with explicit steps, automated checks, versioned artifacts, and a local interactive runtime exposed via MCP (23 tools), Python SDK, and A2A. This repository contains the website only, not the Utter engine or MCP server.

## Local preview

Serve this directory with any static file server (for example `python3 -m http.server`). English is the default, with Chinese available through the language switcher. No build step or frontend dependencies are required.

## Deployment

The site can be deployed to GitHub Pages or another static host. An Nginx container is also provided and can be started with Docker Compose:

```sh
docker compose up --build -d
```

The default host port is 8080. The site consists of English and Chinese homepages plus paired `why` (design rationale), `tools` (MCP tool surface), `showcase` (workflow prompts and example workflows), and `manual` pages, along with `index.en.html` (a compatibility redirect), `styles.css`, `assets/`, `robots.txt`, and `sitemap.xml`.

## Search and sharing

The canonical site is <https://www.myutter.com/>. Every English and Chinese page includes canonical and language-alternate links, social sharing metadata, and structured data. The homepage examples section links to the interactive demo at `assets/picture-workflow-demo.html`; the showcase lists copyable workflow prompts and every file in the examples folder; the sitemap lists the five page pairs plus that English-only example; the old English URL redirects to the homepage.

Search engines only read `robots.txt` from the domain root. When deployed at the root of the custom domain, the included file declares the sitemap URL. Submit <https://www.myutter.com/sitemap.xml> in your search engine's webmaster tools.

When deploying to a different canonical domain or path, update the absolute URLs in the HTML metadata and structured data, `sitemap.xml`, `robots.txt`, and the SEO tests. Keep the share image publicly accessible. The editable source is `assets/social-card.svg`; regenerate `assets/social-card.png` after changing it (for example, with `rsvg-convert`).

Run the SEO checks with Node.js 18 or newer: `node --test tests/seo.test.cjs`. No dependencies are required to serve the site.

## Learn about Utter

The [Utter README Quick Start](https://github.com/AIpRoBuilder/Utter#quickstart) is the canonical source for installation; this repository's [manual.html](manual.html) mirrors its install, MCP registration, and helper Skill steps (Chinese: [manual.zh-CN.html](manual.zh-CN.html) and [中文 README 快速开始](https://github.com/AIpRoBuilder/Utter/blob/main/README.zh-CN.md#quickstart)). For the Python SDK, A2A, and licensing, refer to the [Utter project documentation](https://github.com/AIpRoBuilder/Utter#readme).

Contact: <peterxcx@gmail.com>