# Wenxian Taekwondo — Website for a Real Client

A live Swedish–Chinese website for Wenxian Taekwondo Förening, a non-profit taekwondo school in Gothenburg, Sweden.

**Live website:** [wenxiantaekwondo.se](https://wenxiantaekwondo.se/)

**Real-world outcome:** The website has received at least **5 online trial-lesson applications**. The club handles follow-up manually; this figure counts applications, not confirmed paid memberships.

## My role

I delivered the website from the first client discussions to launch, using AI-assisted development. I was responsible for gathering and clarifying requirements, coordinating content with the school, implementing and iterating on the site with AI assistance, configuring the domain and DNS, connecting third-party services, checking the user experience and getting the website into real use.

## The client need

The school needed a public website where local families could find information about training and submit a trial-lesson application. It also needed Swedish and Chinese content, photos and videos, and a setup with low ongoing operational overhead.

The initial scope covered school information and online applications. Membership administration, payments and automated follow-up were left out of the initial release.

## Current features

- Swedish and Chinese language switching, with the language preference saved between visits
- Information about classes, training times, prices and instructors
- Photos and YouTube training videos in a shared viewer, with portrait framing for YouTube Shorts and phone Back-button support
- An online trial-lesson application form connected to Web3Forms, which sends application details to the club by email
- A custom `.se` domain with HTTPS
- A Google Business Profile with the school's website link, giving families an entry point from Google Search and Maps

## How the system works

The website uses static hosting and external services. The club does not operate its own application server or database for this release.

| Part | Responsibility |
| --- | --- |
| HTML, CSS and JavaScript | Page content, styling and browser interactions |
| Git and GitHub | Source code and version history |
| GitHub Pages | Serves the static website over HTTPS and manages its TLS certificate |
| Loopia | Domain registration |
| Cloudflare DNS | DNS records pointing the domain to GitHub Pages (DNS-only, not proxied) |
| Web3Forms | Receives form submissions and sends email notifications |
| YouTube | Hosts the training videos shown on the website |
| Google Business Profile / Maps | Helps families discover the school and reach its website |

**Website visit:** Cloudflare DNS resolves the domain, then the browser connects to GitHub Pages over HTTPS and loads the site.

**Trial application:** A visitor submits the form → Web3Forms processes it → the club receives an email → a club representative follows up manually.

**Content update:** Changes are committed to the `main` branch of the GitHub repository and published by GitHub Pages.

## Technical choices and trade-offs

| Choice | Benefit for this project | Trade-off |
| --- | --- | --- |
| Static website on GitHub Pages | Supports the initial information and application workflow without maintaining an application server | No built-in membership database or server-side business logic |
| Web3Forms for applications | Delivers applications to an inbox without a custom form backend | Depends on an external service; follow-up remains manual |
| JavaScript-based language switching | Provides Swedish and Chinese content on the same site | Translations must be kept consistent as content changes |
| YouTube for video | Keeps video hosting outside the repository and lets the school manage uploads | Playback depends on YouTube |
| Separate registrar, DNS and hosting | Each service has a clear responsibility | Domain changes require coordination across provider settings |
| DNS-only records in Cloudflare | GitHub Pages can verify the domain and issue the HTTPS certificate directly | No Cloudflare caching or proxy features in front of the site |

These choices support the current scope. A future application-management workflow may require persistent records and additional integrations.

## Delivery experience

The project involved more than building the page:

- Clarifying the school's information and application needs with the client
- Reviewing instructor information and promotional content with the school
- Connecting a Loopia domain to Cloudflare DNS and GitHub Pages hosting
- Bringing the custom domain online with HTTPS
- Integrating form delivery and externally hosted videos
- Helping the school set up its Google Business Profile and website link
- Iterating on the site based on client feedback and checking how it looks on different screen sizes
- Writing an [architecture and GDPR review](docs/architecture-review/README.md) of the delivered site to plan the next iteration (my own engineering assessment, not legal advice)

## Run locally

Requires Git and Python 3. The static site has no frontend build step.

```bash
git clone https://github.com/amanda622/wenxiantaekwondo.git
cd wenxiantaekwondo
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

Local browsing does not test production DNS, HTTPS or email delivery. The form submits to a live external service, so coordinate any test submissions with the club to avoid sending unintended applications.

Domain, DNS records, deployment and troubleshooting: [Deployment guide](docs/deployment.md)

## Current limitations

- Application details arrive by email; follow-up and applicant tracking are manual.
- Payment handling is outside the current website workflow.
- This release is not a complete membership-management system.
- The school and the developer still need to coordinate content updates and service-account maintenance.

## Roadmap — planned, not yet delivered

The long-term goal is to reduce manual work across the application-to-membership process. Each item moves to **Current features**, with its verification result, once it is delivered.

**Next: improve the current site**

1. Form quality: required fields, spam protection, a consent checkbox with a bilingual privacy notice, and a bilingual thank-you page
2. Mobile navigation menu
3. Image optimization and removal of unused media files
4. Code structure: separate CSS and JavaScript files, with one source for translated text
5. Search and accessibility basics: page description, link-preview tags, image alt text

**Later: automate the application workflow**

6. Automatic application acknowledgements
7. Applications stored in a structured system with clear statuses and duplicate handling
8. Configurable follow-up messages that stop when an applicant replies or progresses
9. Payment status and membership onboarding

The exact tools will be chosen with the club. Workflow rules, account ownership and personal-data handling need to be agreed before these integrations are introduced; open questions are tracked in the [decision log](docs/architecture-review/08-decision-log.md).

## What I learned

- A useful first release can solve a real client problem before a full administration system exists.
- Domain registration, DNS, hosting and HTTPS are separate parts of delivering a working website.
- External services can support a live application workflow without a custom backend, but they add dependencies to manage.
- Receiving an application is only the first step: follow-up, payment and membership administration form a larger business process.
- AI assistance helped with implementation; requirements, client coordination, configuration and checking the delivered result remained my responsibility.
