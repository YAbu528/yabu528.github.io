# PyLearn Google Search Branding — Conversation and Implementation Record

**Date:** 2026-11-29  
**Repository:** https://github.com/YAbu528/yabu528.github.io  
**Production hostname:** https://yabu528.github.io/  
**Learning platform:** https://yabu528.github.io/Pylearn/  
**Separate Vercel landing page:** https://yabu528githubio.vercel.app

## Purpose

This record captures the decisions and work discussed in ChatGPT about improving PyLearn's appearance in Google Search. The goal is to make the Google result look like a professional PyLearn result, including the correct site name, page title, description, and brand favicon.

## Important distinction between the websites

- The Vercel deployment is a separate landing-page website with its own URL. It is not the learning platform and is not the hostname-level homepage used by Google for the GitHub Pages hostname.
- The actual interactive PyLearn learning platform remains at `https://yabu528.github.io/Pylearn/`.
- The hostname-level GitHub Pages homepage is `https://yabu528.github.io/`.
- The Google Search branding work must be placed on the hostname-level homepage, because Google does not support a separate site name or favicon for a subdirectory such as `/Pylearn/`.

## User's original concern

A Google search screenshot showed the result using the site label **“GitHub Pages documentation”**, a generic globe icon, and an outdated/unprofessional-looking result presentation. The user clarified that the goal was to improve the actual PyLearn website's Google Search identity, not to redirect visitors through the separate Vercel page.

The user also recalled two findings from earlier attempts:

> Google expects the favicon to be associated with the hostname-level homepage.

> Google supports one favicon per hostname, not a separate favicon for every subdirectory.

These findings were checked against Google's official documentation.

## Google Search requirements verified

Official references:

- Favicon documentation: https://developers.google.com/search/docs/appearance/favicon-in-search
- Site-name documentation: https://developers.google.com/search/docs/appearance/site-names

Relevant rules:

1. Google supports one favicon per hostname. A favicon declared on the hostname-level homepage applies to the hostname and its subdirectories.
2. Google does not support a distinct favicon for a subdirectory-level homepage such as `/Pylearn/`.
3. Google supports site names at domain and subdomain level, not at subdirectory level.
4. The `WebSite` structured data that indicates the preferred site name must be on the hostname-level homepage.
5. Google generates site names automatically. Structured data expresses the preferred name but does not guarantee Google will display it.
6. Google recommends a representative square favicon larger than 48 × 48 pixels. A favicon display is not guaranteed.
7. After updates, Google must recrawl and process the homepage. This can take days or weeks; URL Inspection in Search Console can be used to request indexing.

## Repository inspection before changes

The repository's root `index.html` was inspected.

Before this implementation it already contained:

- Page title: `PyLearn — Learn Python by Doing`
- A PyLearn meta description
- Open Graph site name/title/description
- Canonical URL pointing to `https://yabu528.github.io/`
- A favicon link pointing to the existing PyLearn logo asset:
  `https://yabu528.github.io/Pylearn/assets/pylearn-logo-dark.png`
- An Apple touch icon link pointing to the same logo
- A clear call-to-action linking to the actual learning platform at `https://yabu528.github.io/Pylearn/`

The root homepage did **not** contain `WebSite` JSON-LD structured data. The learning platform's own `/Pylearn/` page already had WebSite JSON-LD, but that markup is at a subdirectory URL and cannot independently establish a Google site name for the hostname.

## Changes made

Updated only the root `index.html` in this repository:

1. Added `application-name` metadata with the value `PyLearn`.
2. Added hostname-level `WebSite` JSON-LD with:
   - `name`: `PyLearn`
   - `alternateName`: `PyLearn Python School`
   - `url`: `https://yabu528.github.io/`
   - A concise description of the learning platform.
3. Kept the existing PyLearn favicon image URL and removed the nonstandard explicit `sizes="1254x1254"` declaration. The icon URL itself was not changed.
4. Preserved the existing page title, description, Open Graph tags, canonical URL, Apple touch icon, page design, and link to the learning platform.

No changes were made to the interactive learning platform's application code or to the separate Vercel deployment.

## Validation performed

- Confirmed the new JSON-LD block parses as valid JSON.
- Confirmed the structured-data URL is the hostname-level homepage, not the `/Pylearn/` subdirectory.
- Confirmed the favicon link still points to the existing PyLearn logo asset.
- This was a source-level validation only. A live Google crawl, Search Console inspection, and final Google Search appearance have not yet been verified.

## Implementation commit

The root homepage update was committed to the repository's default branch. Its commit SHA is recorded below.

```text
42e2b2b1b5273ed42b9f0896838cfcca7933155f
```

## Remaining follow-up

1. Confirm that the live root homepage serves the updated HTML.
2. Confirm the favicon asset is reachable by Googlebot and is square, stable, and suitable for Google's search favicon requirements.
3. In Google Search Console, inspect `https://yabu528.github.io/` and request indexing of the hostname-level homepage.
4. Allow time for Google to recrawl and process the new site-name and favicon signals.
5. Recheck the Google result later. Google may choose its own site label or icon even when the implementation follows its guidelines.

## Scope reminder

The objective is improved Google Search branding for the hostname `yabu528.github.io`, while keeping the learning platform at `/Pylearn/` and keeping the separate Vercel landing page separate. Do not move or rebuild the learning platform as part of this task.
