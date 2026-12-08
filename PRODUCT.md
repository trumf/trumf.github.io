# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Eleventy (11ty) v3.1.2, Nunjucks templating, GitHub Pages via `publish` branch CI, rosenqvist.xyz. No backend, no auth, no database.

## Users

Senior hiring managers, CPOs, VPs of Product or Design at scale-ups and enterprise companies building out their design org. They visit to assess design thinking, communication quality, and aesthetic sensibility before deciding to reach out. Secondary: inbound blog readers who discover the site through RSS, HN, or social sharing and may become future collaborators or employers.

## Product Purpose

A personal portfolio and blog that attracts senior design leadership work. The blog is the primary discovery and trust-building vehicle; /work provides portfolio highlights; /about anchors the professional narrative. Success means a qualified recruiter or hiring manager reaching out for a Head of Product Design, Customer Experience, or Brand role.

## Positioning

Simon spans product design, customer experience, and brand in a single role. Most design leaders own exactly one of these domains. That breadth — and the evidence of it in published writing, case studies, and tools — is the claim no neighbouring candidate can truthfully copy.

## Operating Context

Potential employers find the site through LinkedIn, referrals, or blog discovery (RSS / aggregator). They arrive skeptical of portfolio sites and read fast. The blog post earns credibility first; /work and /about convert. The PDF portfolio carries depth for late-stage evaluation and is shared on request, not linked publicly. Simon writes about systems, craft, and process from an insider practitioner perspective, not an educational one.

## Capabilities and Constraints

- Blog-first IA: homepage = latest post featured + post list; /blog = full archive; /work = portfolio highlights; /about = bio + experience timeline.
- RSS feed at /feed.xml (autodiscovery via absolute `<link rel="alternate">`).
- Static site: no server-side logic, no forms, no CMS. All content is Markdown + Nunjucks.
- Assets co-located with posts (images, videos). WebM and MP4 handled via Eleventy templateFormats passthrough.
- Case studies for Volvo Cars, VinFast, and SIIC exist as highlights on /work. Full depth available via PDF.
- Tags are per-post frontmatter; no tag archive pages exist yet.

## Brand Commitments

Name: Simon Rosenqvist. Domain and canonical URL: rosenqvist.xyz. Voice: direct, intellectually curious, honest about process including its failures — not corporate, not generic, never AI-sounding. The site should feel like it was made by someone with taste and a point of view, not by a committee.

## Evidence on Hand

- 14 published blog posts spanning color systems, automotive UX, jigs and craft tools, AI hardware, design career, RSS/11ty setup.
- OKLCH color ramp visualizer built as a side project (vibecoded, documented in the color ramps post).
- Case study highlights: Volvo Cars (automotive sales UX), VinFast (new market entry), SIIC (enterprise product design).
- PDF portfolio available on request; not linked publicly.
- No testimonials, press, or third-party benchmarks on file.

## Product Principles

1. **Writing is the product.** The quality of thinking and communication is what prompts someone to reach out. Every post should earn its place.
2. **Breadth is the differentiator.** Leading product, CX, and brand is a rare combination; the site should reinforce this without over-explaining it.
3. **Show, don't credential.** Specific work and specific thinking beats titles and bullet points.
4. **Precision over decoration.** Craft lives in the detail. Prefer restraint over style that ages.
5. **Earn depth.** The homepage and blog earn attention; /work and /about convert it.

## Accessibility & Inclusion

No confirmed project-specific requirement beyond standard web accessibility best practice.
