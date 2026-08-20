<div align="center">

# Institute for Skills Development

### Youth Empowered. Futures Transformed.

A modern digital platform connecting Sri Lankan youth with practical skills, educational opportunities, mentorship, scholarships, and pathways to personal and professional growth.

[**Visit the Live Website**](https://isd.lk) · [Explore Programmes](https://isd.lk/programmes) · [View Scholarships](https://isd.lk/scholarships)

</div>

![Institute for Skills Development homepage](docs/isd-homepage.svg)

## About the platform

The Institute for Skills Development website is the public digital home of ISD. It brings programmes, courses, scholarships, success stories, institutional information, and support services together in one accessible experience.

The platform is designed for students, young professionals, programme participants, partners, and administrators. Its public experience is backed by a private content-management system so the ISD team can keep information current without changing the website manually.

**Designed and developed by [Ahnaf Salaahi](https://github.com/ahnaf-salaahi).**

> This is a public presentation repository. The production application, source code, credentials, database structures, administrative operations, and deployment configuration remain private.

## Key features

- **Programmes and courses** — Structured discovery of skills-development programmes, professional courses, workshops, mentoring, and training opportunities.
- **Scholarship guidance** — Searchable scholarship information with eligibility, deadlines, required documents, and application guidance.
- **Success stories and highlights** — Participant achievements, programme outcomes, institutional news, and community impact.
- **ISDai assistant** — An AI-powered conversational assistant that helps visitors find grounded information about ISD, programmes, courses, scholarships, and contact details.
- **Dynamic content management** — Authorized staff can manage public pages, navigation, featured content, statistics, testimonials, team profiles, partners, FAQs, office information, and media.
- **Applications and engagement** — Support for programme and scholarship application journeys, contact requests, consultations, and community participation.
- **Responsive experience** — A polished interface designed for desktop, tablet, and mobile visitors.
- **Accessible interactions** — Semantic navigation, labelled controls, keyboard-friendly components, readable content structures, and accessible dialogs.
- **Search-engine readiness** — Page metadata, canonical URLs, social previews, structured organization data, robots directives, and a dynamic sitemap.
- **Secure media delivery** — Controlled access to managed images and institutional media through time-limited delivery where appropriate.
- **Resilient public pages** — Graceful fallback content keeps important public information available when individual content services are temporarily unavailable.

## ISDai and Retrieval-Augmented Generation

ISDai uses **Retrieval-Augmented Generation (RAG)** to answer questions using information grounded in ISD’s own content instead of relying only on a general-purpose AI model.

At a high level, the assistant:

1. Understands the visitor’s question and converts its meaning into a semantic representation.
2. Searches the indexed ISD knowledge base for the most relevant content.
3. Combines retrieved information with current website and CMS content.
4. Provides the selected context and recent conversation history to Google Gemini.
5. Generates an organization-specific response grounded in the retrieved information.
6. Returns a safe fallback when sufficient supporting information is unavailable.

This approach improves relevance and helps reduce unsupported answers. Only the product-level workflow is described here; indexing rules, prompts, credentials, database procedures, and security-sensitive implementation details remain private.

## Technology overview

| Area | Technology |
| --- | --- |
| Application framework | Next.js 16 |
| User interface | React 19 and TypeScript |
| Styling | Tailwind CSS |
| Motion and interaction | Framer Motion |
| Interface icons | Lucide |
| Data, authentication, storage, and vector retrieval | Supabase |
| Generative AI and embeddings | Google Gemini |
| Rendering | Server and client components |
| Content delivery | Dynamic CMS-driven pages and protected media |
| SEO | Metadata API, Open Graph, structured data, robots, and dynamic sitemap |

## Platform capabilities

The public website supports:

- Home, About, Courses, Programmes, Scholarships, Success Stories, Blog, Join Us, and Contact experiences
- Six learning areas covering leadership, professional skills, digital skills, entrepreneurship, communication, and civic engagement
- Featured content, statistics, testimonials, team profiles, partners, FAQs, office locations, and contact information
- Programme journeys from discovery to skills development, mentorship, opportunity matching, and real-world impact
- Dynamic navigation and reusable content sections managed by authorized staff
- Secure administrative workflows and role-aware content operations
- Optimized fonts, responsive images, animated presentation, and mobile-friendly navigation

## Privacy and security

This public showcase intentionally excludes:

- Source-code excerpts and application files
- Environment variables and credentials
- Internal database schemas and procedures
- Administrative routes and operational processes
- Private infrastructure identifiers
- Security-sensitive configuration
- Deployment and hosting integration details

The private production repository remains separate and is not linked, copied, renamed, or modified by this showcase.

## Live website

Visit **[https://isd.lk](https://isd.lk)** to explore the production platform.

---

<div align="center">

Built for the **Institute for Skills Development** — equipping youth with skills for life, leadership, employment, entrepreneurship, and sustainable success.

</div>
