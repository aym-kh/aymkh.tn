---
title: "Reimagining SAFOZi: Building an Unofficial Astro & Headless CMS Concept for a Cloud Provider"
excerpt: "A deep dive into replacing a monolithic WordPress site with an optimized, static-first, localized Astro and Contentful architecture—focusing on performance, accessible mega-menus, and zero-JS-by-default ergonomics."
publishedDate: 2026-12-09
coverImage: /images/log/reimagining-safozi-web-experience.webp
tags:
  - building-in-public
  - typescript
  - architecture
---

When an engineering organization provides "Rock Solid Cloud Infrastructure," its digital storefront should operate with the same speed, predictability, and architectural rigor as the clusters it provisions.

While exploring [SAFOZi](https://safozi.com), an established Tunisian cloud, VPS, and Kubernetes provider, I noticed a classic juxtaposition common to many infrastructure companies: a world-class underlying technical stack, but a marketing and editorial presence still bound to a traditional monolithic WordPress setup.

A quick audit revealed immediate opportunities:

1. **Payload & Asset Optimization:** A single, unoptimized 1280x720 PNG blog cover image was tipping the scales at ~982 kB, generating visible loading friction and pushing Largest Contentful Paint (LCP) out beyond acceptable thresholds.
2. **Navigation Ergonomics:** The top mega-menu relied on fragile hover states without delay, creating the notorious "diagonal pointer drop" where trying to click a nested submenu item accidentally closes the menu.
3. **Operational Overhead:** Coupling content management, translation plugins, and styling into a single monolith instead of a decoupled, static-first architecture.

Instead of writing a critique, I spent two nights building an unofficial proof-of-concept redesign at [safozi.aymkh.tn](https://safozi.aymkh.tn). The design language takes architectural, border-framed cues from **CodeRabbit** while leveraging **Astro**, **Contentful**, **Testimonial.to**, and **Cal.com** inside a gated, type-checked CI/CD pipeline.

<!-- DIAGRAM: System architecture overview (Contentful -> Astro build -> Netlify Edge CDN & third-party embeds) -->

## 1. Architectural Blueprint & Tech Stack

Our design objective was simple: **Static-first by default, zero client-side JavaScript unless strictly required, and full content autonomy for the marketing team.**

### Core Technologies

- **Framework:** Astro (Static Site Generation / SSG mode)
- **CMS:** Contentful (Headless Delivery API with local fixture fallback)
- **Styling:** CSS Custom Properties, modern CSS grid, utility primitives
- **Localization:** Astro native `i18n` routing (`/en`, `/fr`)
- **Third-Party Composable Blocks:** Testimonial.to (social proof), Cal.com (consultation scheduling), Google Tag Manager

## 2. Solving Navigation Ergonomics: The Hover-Intent Mega-Menu

In many UI layouts, drop-down menus close the split-second the cursor leaves the trigger area. If a user moves diagonally toward an item in the third column, the cursor briefly grazes the background, killing the menu.

To solve this without pulling in heavy state machines, I implemented a lightweight **hover-intent** controller with a `150ms–250ms` debounced grace delay, combined with keyboard triggers for full accessibility (`Escape`, `Tab`, `Space`, `Enter`).

```typescript
export class MegaMenuController {
  private trigger: HTMLElement;
  private menu: HTMLElement;
  private timeoutId: number | null = null;
  private gracePeriod = 200; // ms

  constructor(trigger: HTMLElement, menu: HTMLElement) {
    this.trigger = trigger;
    this.menu = menu;
    this.init();
  }

  private init() {
    this.trigger.addEventListener('mouseenter', () => this.open());
    this.trigger.addEventListener('mouseleave', () => this.queueClose());
    this.menu.addEventListener('mouseenter', () => this.cancelClose());
    this.menu.addEventListener('mouseleave', () => this.queueClose());

    this.trigger.addEventListener('keydown', (e) => {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        this.toggle();
      }
    });

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape' && this.isOpen()) {
        this.close();
        this.trigger.focus();
      }
    });
  }

  private toggle() {
    if (this.isOpen()) {
      this.close();
    } else {
      this.open();
    }
  }

  private isOpen(): boolean {
    return this.menu.getAttribute('aria-expanded') === 'true';
  }

  private open() {
    this.cancelClose();
    this.menu.setAttribute('aria-expanded', 'true');
    this.menu.classList.remove('hidden');
    this.menu.classList.add('flex');
  }

  private queueClose() {
    this.cancelClose();
    this.timeoutId = window.setTimeout(() => this.close(), this.gracePeriod);
  }

  private cancelClose() {
    if (this.timeoutId) {
      clearTimeout(this.timeoutId);
      this.timeoutId = null;
    }
  }

  private close() {
    this.menu.setAttribute('aria-expanded', 'false');
    this.menu.classList.add('hidden');
    this.menu.classList.remove('flex');
  }
}
```

## 3. The Contentful & Astro Image Optimization Pipeline

To address the heavy blog media issue directly, our Contentful adapter uses Astro's built-in image optimization capabilities so assets are transformed and served at sensible sizes rather than shipping raw multi-hundred-kilobyte bitmaps everywhere.

```astro
---
import { Image } from 'astro:assets';

interface Props {
  post: {
    title: string;
    slug: string;
    excerpt: string;
    publishedAt: string;
    featuredImage?: {
      url: string;
      description: string;
    };
  };
}

const { post } = Astro.props;
---

<article class="group border border-slate-200 dark:border-slate-800 rounded-xl bg-white dark:bg-slate-900 overflow-hidden flex flex-col h-full hover:border-sky-500 transition-colors duration-200">
  {post.featuredImage && (
    <div class="aspect-video overflow-hidden border-b border-slate-200 dark:border-slate-800">
      <Image
        src={post.featuredImage.url}
        alt={post.featuredImage.description}
        width={640}
        height={360}
        widths={[320, 480, 640]}
        sizes="(max-width: 768px) 100vw, 33vw"
        format="webp"
        loading="lazy"
        decoding="async"
        class="object-cover w-full h-full transition-transform duration-300 group-hover:scale-[1.02]"
      />
    </div>
  )}
  <div class="p-6 flex flex-col flex-grow">
    <time class="text-xs text-slate-500 font-mono mb-2">
      {new Date(post.publishedAt).toLocaleDateString('fr-FR', {
        year: 'numeric',
        month: 'long',
        day: 'numeric',
      })}
    </time>
    <h3 class="text-lg font-bold text-slate-900 dark:text-white group-hover:text-sky-600 transition-colors">
      <a href={`/fr/blog/${post.slug}`} class="focus:outline-none">
        {post.title}
      </a>
    </h3>
    <p class="text-sm text-slate-600 dark:text-slate-400 mt-2 line-clamp-3">
      {post.excerpt}
    </p>
  </div>
</article>
```

### The Performance Impact

- **Original WordPress Image:** ~982 kB PNG payload on a 1280x720 card cover.
- **Astro Optimized Asset:** Modern WebP output with responsive `widths` and `sizes` attributes, cutting unnecessary transfer weight on list views.
- **Result:** Faster initial paint and noticeably snappier browsing on slower mobile connections.

## 4. Internationalization (i18n) Architecture

```typescript
import { defineConfig } from 'astro/config';

export default defineConfig({
  i18n: {
    defaultLocale: 'fr',
    locales: ['fr', 'en'],
    routing: {
      prefixDefaultLocale: false,
    },
  },
});
```

```typescript
export async function getBlogPosts(locale: string) {
  const contentfulLocale = locale === 'fr' ? 'fr-FR' : 'en-US';

  try {
    const response = await client.getEntries({
      content_type: 'blogPost',
      locale: contentfulLocale,
      order: ['-fields.publishedAt'],
    });

    return response.items.map(mapContentfulPost);
  } catch {
    console.warn('Falling back to local static fixture data for blog posts.');
    return getLocalFixturePosts(locale);
  }
}
```

## 5. Deployment & Release Gating: CI/CD Pipeline

To keep production deploys intentional, direct pushes to main do not automatically push to production. Instead, `.github/workflows/release.yml` gates deployments behind version tags (`v*.*.*`) or manual `workflow_dispatch`, running `astro check` and `astro build` before publishing to Netlify.

```yaml
name: Release Gate & Deploy to Netlify

on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'
  workflow_dispatch:

jobs:
  validate-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
        with:
          version: 8
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Static Analysis & Type Check
        run: pnpm astro check

      - name: Production Build
        run: pnpm run build
        env:
          CONTENTFUL_SPACE_ID: ${{ secrets.CONTENTFUL_SPACE_ID }}
          CONTENTFUL_ACCESS_TOKEN: ${{ secrets.CONTENTFUL_ACCESS_TOKEN }}

      - name: Deploy to Netlify Production
        uses: nwtgck/actions-netlify@v3
        with:
          publish-dir: './dist'
          production-deploy: true
          netli-token: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          site-id: ${{ secrets.NETLIFY_SITE_ID }}
```

## 6. Honest Architectural Trade-Offs

| Aspect | Monolithic CMS | Composable Astro + Headless |
|---|---|---|
| Publishing Speed | Changes can go live immediately upon saving/publishing. | Static builds require a rebuild/deploy cycle to update pages. |
| Page Editing | Visual drag-and-drop page builders are readily available. | Structured Contentful fields; new layout patterns require code. |
| Security Surface | Larger attack surface from runtime plugins, admin endpoints, and DBs. | Static HTML/CSS output with minimal server attack surface. |
| Delivery Speed | Dynamic rendering and plugin chains can add latency. | Fast edge delivery and minimal client-side JavaScript. |
| Service Coupling | Everything lives in one place. | Split across Contentful, Testimonial.to, Cal.com, and hosting. |

## Conclusion & Next Steps

This prototype was a two-night exercise in pairing clean UI structure, accessible navigation, optimized media, and release discipline on a dedicated subdomain.

You can check out the live concept at [safozi.aymkh.tn](https://safozi.aymkh.tn) and inspect the open-source repository on [GitHub](https://github.com/aym-kh/safozi).